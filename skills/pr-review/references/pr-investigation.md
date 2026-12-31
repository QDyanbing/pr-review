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

## 3. 核验改动类型、设计与兼容性

先用同一调用对比改动前后的结果，再查基线文档、既有测试、发布记录或历史决策，确认此前承诺支持的范围。标题中的 `fix`、模板勾选、标签和作者描述仅作线索。新增测试在基线失败只能证明行为有差异。

- **Bug 修复**恢复原有契约。指出原本应当成立的行为及其依据，或找出引入回归的版本。
- **功能请求**新增或扩展支持范围，即使没有新增 API。尤其要区分“可以显式配置”和“默认就支持”。将原先需要手动配置的行为纳入默认范围也属于功能扩展，除非已有证据表明它本应默认生效。
- 混合改动分开判断，功能部分仍须通过下列两项核验。纯文档、重构等无功能变化的改动按实际类型说明。关键证据不足时写明类型待核实及缺口。

### 功能请求的两项核验

以下是本技能对功能请求的审查要求。每违反一项就单列一条阻塞合并的高优先级问题。纯 Bug 修复不适用这两项要求。

1. **目标分支**。读取目标仓库的 `baseRefName`，必须精确等于 `feature`。作者的 `headRefName`、分支名前缀或提交 SHA 都不能代替目标分支。
2. **需求关联**。从 PR 正文、GitHub 关联、提交和讨论中查找明确关联的 Issue 或 RFC，打开原文核实对象类型和需求范围。任一项覆盖本次需求即可，无需关闭关键词或已采纳结论。按 [API 讨论与命名](api-design.md) 追溯 Discussion、提案文档等形式的 RFC。仅引用普通 PR、泛泛讨论、无关 Issue，或仅在独立搜索中发现相似需求，均不算已关联。

核对 `#编号` 时可用 `gh api "repos/$repo/issues/$n" --jq '{url: .html_url, isPR: has("pull_request"), title}'` 区分 Issue 与 PR。必要时用 `gh api --paginate "repos/$repo/issues/$number/timeline?per_page=100"` 补查关联事件。`closingIssuesReferences` 为空仍须核对普通引用和 RFC。材料不可读或被截断时标明受影响的项“未核实”，继续判断另一项。

以 [antd #60497](https://github.com/ant-design/ant-design/pull/60497) 为例。`Mentions.getMentions` 的[原实现](https://github.com/ant-design/ant-design/blob/1120290027e5348541005bba9441149c2ea2995c/components/mentions/index.tsx#L325-L330) 可通过 `split` 指定分隔符，默认只识别空格和换行。[2ab676b](https://github.com/ant-design/ant-design/blob/2ab676b77d60a19375c64df548a14d6f1290ef18/components/mentions/index.tsx#L325-L330) 新增了对制表符的默认支持，即使勾选了 Bug fix，仍按功能请求审查。按[当时的 PR 记录](https://github.com/ant-design/ant-design/pull/60497#issuecomment-8239886837)，以下两项分别列为高优先级。

- 目标分支为 `master`，与[新功能应提交到 `feature` 的约定](https://github.com/ant-design/ant-design/blob/1120290027e5348541005bba9441149c2ea2995c/docs/react/contributing.zh-CN.md#L18-L20)不符。
- 未关联默认支持制表符的 Issue 或 RFC。正文引用的 [#59948](https://github.com/ant-design/ant-design/pull/59948) 是处理换行的旧 PR。

该版本的结论为 **🔴 不建议合并**。即使后来改投 `feature`，只要仍缺少对应的 Issue 或 RFC，结论就保持不变。

### 新功能或能力扩展

- **需求依据**。从用户场景出发，查关联需求、RFC、维护者讨论、同类能力和曾被搁置的方案。用一个具体用例判断现有 API 或组合方式能否满足需求，先前的设计顾虑是否仍成立。区分提议与已接受的约定。没有历史讨论时依据当前文档、代码和测试分析，不推断维护者的意图。
- **设计取舍**。对照最相近的现有入口，核对新增能力应由谁负责、能否复用已有扩展点，以及命名、类型、默认值和组合规则是否一致。用真实调用解释两种方案的差异。仅有另一种可行写法，不足以认定设计有问题。
- **公开入口**。对新增或改名的公开 API，按 [API 讨论与命名](api-design.md) 查找原始讨论并比对同类接口。修复中涉及此类变更时同样适用。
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
gh pr view "$number" -R "$repo" --json baseRefName,baseRefOid,headRefOid,body,closingIssuesReferences,comments,state,isDraft,mergeable
gh pr checks "$number" -R "$repo" --json name,state,bucket,link --jq 'map(select(.bucket != "pending"))'
```

- 即使 SHA 未变也要复核目标分支和需求关联。若有改投分支、补充或撤销关联，按最新证据更新问题清单和结论。
- 仅用 `mergeable=CONFLICTING` 判断 GitHub 已确认的代码冲突。不查审批状态，不从汇总的合并状态推断阻碍。
- 只看当前 head 已完成的检查。运行中、排队或等待触发的检查直接忽略，不等待、不轮询。`gh pr checks` 退出码 8 仅表示有检查未完成，仍读取已返回的结果。不要把筛选后的通过项写成“CI 全部通过”。查询失败时如实说明限制。
- 发现失败项时，在同一条检查命令中加 `--required` 核实哪些失败项是必需检查。区分失败、跳过与取消。只有追溯到本次改动的具体缺陷时才列入问题清单。
