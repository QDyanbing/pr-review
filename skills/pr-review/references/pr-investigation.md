# 取证与检索

命令中的 `repo` 是目标仓库的 `owner/repo`，`number` 是 PR 编号。对 fork 提交的 PR，讨论、历史和查重都从目标仓库开始。沿用 `gh` 的现有登录，只读取相关数据。

## 1. 确定审查版本

```bash
gh pr view "$number" -R "$repo" --json url,title,body,state,isDraft,createdAt,baseRefName,baseRefOid,headRefName,headRefOid,headRepositoryOwner,headRepository,changedFiles,closingIssuesReferences,reviewDecision
gh pr diff "$number" -R "$repo" --color never
gh pr view "$number" -R "$repo" --json commits,files,comments,reviews
gh api --paginate "repos/$repo/pulls/$number/comments?per_page=100"
```

- 将 `baseRefOid` 与 `headRefOid` 分别保存为 `base` 和 `head`。核对文件数量及重命名、删除、二进制和截断部分。行内评论可能指向旧代码，重新对照当前行。需要确认讨论是否解决时查询审查线程的 `isResolved` 和 `isOutdated`。
- 本地具备相应对象时用 `git diff "$base...$head"`、`git show "$head:$path"`，不要混入工作区改动。否则用 `gh api "repos/$repo/compare/$base...$head" --jq .merge_base_commit.sha` 确认共同祖先，按 SHA 读取相关源码、规范与测试。例子如下。

```bash
gh api -H 'Accept: application/vnd.github.raw+json' "repos/$repo/contents/$path?ref=$head"
```

若目标仓库无法读取 fork 的 head，尝试 PR 返回的源仓库和相同 SHA。大型 PR 按需分页读取 `repos/$repo/pulls/$number/files`，补读缺失的文件内容。确认不了完整性时注明漏审范围。

## 2. 核对同题 PR 和创建先后

先查开放的 PR，再查所有状态补充历史。沿关联 Issue 的反向引用找线索，分别按 Issue 编号、API、错误文本和症状检索，考虑仓库常用语言和同义词。

```bash
gh pr list -R "$repo" --state open --search "$query" --limit 50 --json number,url,title,state,createdAt
gh pr list -R "$repo" --state all --search "$query" --limit 50 --json number,url,title,state,createdAt,mergedAt
gh pr view "$candidate" -R "$repo" --json url,title,body,state,createdAt,isDraft,baseRefName,commits,comments,reviews
gh pr diff "$candidate" -R "$repo" --color never
```

1. **时间先后**。`query` 可用 `"#123" in:body,comments` 或 `"apiName" in:title,body`。排除当前 PR，按仓库和编号去重。用完整的 `createdAt` 升序排列，以当前 PR 为基准计算早或晚多久。同日按小时或分钟表示，时间戳相同写“同时创建”。不能用编号、提交日期或最近更新时间代替。
2. **同一任务**。对照验收目标、触发条件和实际 diff，判断是否在解决同一个问题。实现方式可以不同。只改了相同文件、引用同一 Issue、分别处理不同子任务或独立的版本回移，都不足以判为重复。
3. **仍在处理**。确认候选目前为 `OPEN`，结合最新提交、审查或讨论核实进展。等待审查、修改中或仍在推进的草稿都算。若已关闭、已合并，或维护者明确说明已放弃、已交接给当前 PR，则不触发优先规则。不自行设定超时天数，证据有歧义时标明未核实。

仅当仍在处理的同题 PR 早于当前开放的 PR 时，优先推进最早的 PR，给出 **不建议合并**。同时或更晚创建的同题 PR 只列入清单，不影响合并判断。报告前复核候选状态，若已变化则重新判断。搜索达到上限时缩小关键词或分时段检索，未穷尽时限定结论范围。

## 3. 还原历史和兼容性

从关键改动向前追溯。以共同祖先 `before` 的旧文件为起点，必要时另查目标分支在分叉后的变化。

```bash
git blame -L "$start,$end" "$before" -- "$path"
git log --follow --oneline "$before" -- "$path"
git log -S"$symbol" --oneline "$before" -- "$path"
gh api "repos/$repo/commits/$sha/pulls" --jq '.[].html_url'
```

本地历史不全时用 `gh api --method GET "repos/$repo/commits" -f path="$path" -f sha="$before"` 按页查找引入提交。结合引入时的测试、PR 讨论、回退记录和版本说明，说明旧逻辑保护了哪个场景。找不到设计原因就保留为未知。

对比同一旧用法在改动前后的输入、输出与副作用。按需核对默认值、事件时序、类型推断、导出、配置、持久化数据、样式和扩展点。关注已有用户依赖的路径，检查支持版本与迁移策略。

- 有支持依据且旧用法失效，列为代码问题并给出回归用例。
- 明确批准的破坏性调整，说明影响范围、迁移或版本要求。仅在违反发布约定或遗漏必要迁移时列为缺陷。
- 只有行为差异时说明还缺什么证据，不推断破坏兼容。区分进入目标分支、实际发布和回移到旧版本。

## 4. 找关联与额外可关闭的 Issue

从 `closingIssuesReferences`、正文、提交、评论和早期 PR 提取候选。保留仓库标识，跨仓库引用按目标仓库核实。再按症状、报错、旧名称和受影响 API 独立搜索，覆盖未在 PR 中提及的 Issue。

```bash
gh issue list -R "$repo" --state all --search "$query" --limit 50 --json number,url,title,state
gh issue view "$issue" -R "$repo" --json url,title,body,state,comments
```

若结果被截断，单独用 `--state open` 搜索额外候选。只保留有具体关联的条目。逐项读复现步骤、期望、版本、平台和后续反馈，对照同一输入在旧版与 head 的表现。

| 归类 | 证据要求 |
| --- | --- |
| 已有关闭关联 | 以 GitHub 返回的关闭关联为准，普通提及单独判断。仍需核实是否完整覆盖，标出错误关联、剩余条件或已关闭状态。 |
| 额外可关闭 | 仍开放、没有现有关闭关联，且复现、回归测试或完整调用链证明本次改动解决全部验收点。说明对应代码或测试。 |
| 部分覆盖或仅相关 | 缺少关键验证、仅同一组件或症状、根因不同、仅修复部分版本或仍有未满足的要求。明确差异，不能建议关闭。 |

按仓库与编号去重。已关闭的条目不再建议关闭。核对目标分支、仓库和实际合并状态，不能仅凭正文的关键词承诺自动关闭。不要执行关闭操作。

## 5. 检查与复核

```bash
gh pr checks "$number" -R "$repo" --required --json name,bucket,link
gh pr view "$number" -R "$repo" --json baseRefOid,headRefOid,state,isDraft,mergeable,mergeStateStatus,reviewDecision,statusCheckRollup
```

区分通过、失败、等待、跳过、取消和待审批。没有返回必需检查时核实是否确实未配置，权限不足或查询失败写明原因。仅引用属于本次版本的结果。CI 异常可影响合并判断，只有定位到改动根因后才列入代码问题。
