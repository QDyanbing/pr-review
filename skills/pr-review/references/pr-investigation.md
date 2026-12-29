# 取证与检索

命令中的 `repo` 是目标仓库的 `owner/repo`，`number` 是 PR 编号。对 fork 提交的 PR，讨论、历史和查重都从目标仓库开始。沿用 `gh` 的现有登录，只读取相关数据。

## 1. 确定审查版本

```bash
gh pr view "$number" -R "$repo" --json url,title,body,state,isDraft,createdAt,baseRefName,baseRefOid,headRefName,headRefOid,headRepositoryOwner,headRepository,changedFiles,closingIssuesReferences
gh pr diff "$number" -R "$repo" --color never
gh pr view "$number" -R "$repo" --json commits,files,comments
gh api --paginate "repos/$repo/pulls/$number/reviews?per_page=100" --jq '.[] | select((.body // "") != "") | {author: .user.login, body, url: .html_url, submitted_at}'
gh api --paginate "repos/$repo/pulls/$number/comments?per_page=100"
```

- 将 `baseRefOid` 与 `headRefOid` 分别保存为 `base` 和 `head`。核对文件数量及重命名、删除、二进制和截断部分。行内评论可能指向旧代码，重新对照当前行。需要确认讨论是否解决时查询审查线程的 `isResolved` 和 `isOutdated`。
- 本地具备相应对象时用 `git diff "$base...$head"`、`git show "$head:$path"`，不要混入工作区改动。否则用 `gh api "repos/$repo/compare/$base...$head" --jq .merge_base_commit.sha` 确认共同祖先，按 SHA 读取相关源码、规范与测试。例子如下。

```bash
gh api -H 'Accept: application/vnd.github.raw+json' "repos/$repo/contents/$path?ref=$head"
```

若目标仓库无法读取 fork 的 head，尝试 PR 返回的源仓库和相同 SHA。大型 PR 按需分页读取 `repos/$repo/pulls/$number/files`，补读缺失的文件内容。确认不了完整性时注明漏审范围。

## 2. 核对同题 PR 和创建先后

先查开放的 PR，再查所有状态补充历史。沿关联 Issue 的反向引用找线索，分别用编号、API 名和仓库常用术语检索。修复再查报错和症状，新功能再查用户场景和备选名称，避免漏掉命名不同的同题方案。

```bash
gh pr list -R "$repo" --state open --search "$query" --limit 50 --json number,url,title,state,createdAt
gh pr list -R "$repo" --state all --search "$query" --limit 50 --json number,url,title,state,createdAt,mergedAt
gh pr view "$candidate" -R "$repo" --json url,title,body,state,createdAt,isDraft,baseRefName,commits,comments
gh pr diff "$candidate" -R "$repo" --color never
```

1. **时间先后**。`query` 可用 `"#123" in:body,comments` 或 `"apiName" in:title,body`。排除当前 PR，按仓库和编号去重。用完整的 `createdAt` 升序排列，以当前 PR 为基准计算早或晚多久。同日按小时或分钟表示，时间戳相同写“同时创建”。不能用编号、提交日期或最近更新时间代替。
2. **同一任务**。对照验收目标、触发条件和实际 diff，判断是否在解决同一个问题。实现方式可以不同。只改了相同文件、引用同一 Issue、分别处理不同子任务或独立的版本回移，都不足以判为重复。
3. **仍在处理**。确认候选目前为 `OPEN`，结合最新提交和讨论核实进展。需要核实审查意见时，按第一节读取候选 PR 的评论正文。等待审查、修改中或仍在推进的草稿都算。若已关闭、已合并，或维护者明确说明已放弃、已交接给当前 PR，则不触发优先规则。不自行设定超时天数，证据有歧义时标明未核实。

仅当仍在处理的同题 PR 早于当前开放的 PR 时，优先推进最早的 PR，给出 **不建议合并**。同时或更晚创建的同题 PR 只列入清单，不影响合并判断。报告前复核候选状态，若已变化则重新判断。搜索达到上限时缩小关键词或分时段检索，未穷尽时限定结论范围。

## 3. 按改动目的核对设计与兼容性

先对照改动前的公开契约和本次验收目标。恢复已经承诺的行为属于修复，即使新增了内部实现。让调用方能完成之前不支持的操作属于新功能，即使没有新增 API。两者兼有时分别核实。对新增或改名的公开入口，按 [API 讨论与命名](api-design.md) 查找原始讨论并比对同类接口。

### 新功能或能力扩展

- **需求依据**。从用户场景出发，查关联需求、RFC、维护者讨论、同类能力和曾被搁置的方案。用一个具体用例判断现有 API 或组合方式能否满足需求，先前的设计顾虑是否仍成立。区分提议与已接受的约定。没有历史讨论时依据当前文档、代码和测试分析，不推断维护者的意图。
- **设计取舍**。对照最相近的现有入口，核对新增能力应由谁负责、能否复用已有扩展点，以及命名、类型、默认值和组合规则是否一致。用真实调用解释两种方案的差异。仅有另一种可行写法，不足以认定设计有问题。
- **行为验证**。先让原调用保持不变，对比改动前后的结果。再启用新能力，核对主要场景、边界输入及与已有选项组合时的优先级。新接口若默认生效，指出现有用户的可见变化和迁移需求。全新模块可从公共导出、共享配置或初始化副作用检查对旧入口的影响。

### 缺陷修复与既有行为调整

从关键改动向前追溯。以共同祖先 `before` 的旧文件为起点，必要时另查目标分支在分叉后的变化。

```bash
git blame -L "$start,$end" "$before" -- "$path"
git log --follow --oneline "$before" -- "$path"
git log -S"$symbol" --oneline "$before" -- "$path"
gh api "repos/$repo/commits/$sha/pulls" --jq '.[].html_url'
```

本地历史不全时用 `gh api --method GET "repos/$repo/commits" -f path="$path" -f sha="$before"` 按页查找引入提交。结合引入时的测试、PR 讨论、回退记录和版本说明，说明旧逻辑保护了哪个场景。找不到设计原因就保留为未知。

用原始复现验证问题是否解决，再复查旧逻辑保护的场景。只保留会影响本次判断的历史依据。

### 兼容性判断

两类改动都要对照实际支持的用法，按需核对默认值、事件时序、类型推断、导出、配置、持久化数据、样式和扩展点。

- 有支持依据且旧用法失效，列为代码问题，说明同一用法在改动前后的行为差异。
- 明确批准的破坏性调整，说明影响范围、迁移或版本要求。仅在违反发布约定或遗漏必要迁移时列为缺陷。
- 只有行为差异时说明还缺什么证据，不推断破坏兼容。区分进入目标分支、实际发布和回移到旧版本。

## 4. 找关联与额外可关闭的 Issue

从 `closingIssuesReferences`、正文、提交、评论和早期 PR 提取候选。保留仓库标识，跨仓库引用按目标仓库核实。再按用户想完成的操作、能力别名、症状或受影响 API 独立搜索，覆盖未在 PR 中提及的 Issue。

```bash
gh issue list -R "$repo" --state all --search "$query" --limit 50 --json number,url,title,state
gh issue view "$issue" -R "$repo" --json url,title,body,state,comments
```

若结果被截断，单独用 `--state open` 搜索额外候选。只保留有具体关联的条目。缺陷按复现步骤对比旧版与 head。功能请求按使用场景和验收条件逐项核实，不能仅凭新增了同名参数建议关闭。

| 归类 | 证据要求 |
| --- | --- |
| 已有关闭关联 | 以 GitHub 返回的关闭关联为准，普通提及单独判断。仍需核实是否完整覆盖，标出错误关联、剩余条件或已关闭状态。 |
| 额外可关闭 | 仍开放、没有现有关闭关联，且复现、回归测试或完整调用链证明本次改动解决全部验收点。说明对应代码或测试。 |
| 部分覆盖或仅相关 | 缺少关键验证、仅同一组件或症状、根因不同、仅修复部分版本或仍有未满足的要求。明确差异，不能建议关闭。 |

按仓库与编号去重。已关闭的条目不再建议关闭。核对目标分支、仓库和实际合并状态，不能仅凭正文的关键词承诺自动关闭。不要执行关闭操作。

## 5. 检查与复核

```bash
gh pr view "$number" -R "$repo" --json baseRefOid,headRefOid,state,isDraft,mergeable
gh pr checks "$number" -R "$repo" --json name,state,bucket,link --jq 'map(select(.bucket != "pending"))'
```

- 仅用 `mergeable=CONFLICTING` 判断 GitHub 已确认的代码冲突。不查审批状态，不从汇总的合并状态推断阻碍。
- 只看当前 head 已完成的检查。运行中、排队或等待触发的检查直接忽略，不等待、不轮询。`gh pr checks` 退出码 8 仅表示有检查未完成，仍读取已返回的结果。不要把筛选后的通过项写成“CI 全部通过”。查询失败时如实说明限制。
- 发现失败项时，在同一条检查命令中加 `--required` 核实哪些失败项是必需检查。区分失败、跳过与取消。只有追溯到本次改动的具体缺陷时才列入问题清单。
