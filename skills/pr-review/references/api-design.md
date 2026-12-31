# 公开 API 的讨论与命名

先从 diff、公开类型和文档中列出新增或改名的组件、属性、配置项、事件、方法和导出。记录所属对象、旧名、新名及实际语义。对每个不同的设计决策分别核实，同一决定覆盖多个组件时可合并报告。内部变量改名无需执行本节。

## 找到原始讨论

从 PR 正文、提交、审查线程和关联 Issue 出发，追到 RFC、Discussion、设计文档及其后续评论。再分别用组件名、具体名称、旧名、备选名和用户场景交叉检索。RFC 可能只在 Discussions 中，也可能在仓库单独维护的提案目录里。

下面的 `repo` 为目标仓库，`query` 为一组检索词，`n` 为候选编号。

```bash
gh search issues "$query" -R "$repo" --include-prs --match title,body,comments --limit 50 --json number,title,url
gh api --paginate "repos/$repo/issues/$n/comments?per_page=100" --jq '.[] | [.html_url,.user.login,.body]'
gh api graphql -f q="repo:$repo $query" -f query='query($q:String!){search(type:DISCUSSION,query:$q,first:20){nodes{... on Discussion{number title url}}}}' --jq '.data.search.nodes'
```

命中 Discussion 后，读正文和每条评论下的回复。若最终选名在 `replies.nodes`，引用该回复自己的链接。评论和回复分别检查分页，截断时继续按游标取证或明确检索边界。PR 行内评论另按[取证与检索](pr-investigation.md)读取。

```bash
gh api graphql -f owner="${repo%/*}" -f name="${repo#*/}" -F n="$n" -f query='
  query($owner:String!, $name:String!, $n:Int!) {
    repository(owner:$owner, name:$name) {
      discussion(number:$n) {
        url body
        comments(first:30) {
          pageInfo { hasNextPage endCursor }
          nodes {
            url author { login } body
            replies(first:15) { pageInfo { hasNextPage endCursor } nodes { url author { login } body } }
          }
        }
      }
    }
  }'
```

## 分清讨论的范围

- 分别核对用户场景是否被认可、是否同意以该公开 API 实现、是否选定了这个具体名称。记录是仅有提议、讨论中、明确采纳还是已被否决或替代。核对发言者、涉及的组件和版本，以及后续是否改变决定。
- 直接引用能支持判断的原文链接。决定在评论中就用返回的评论 `url` 或 `html_url`，决定在 RFC 正文中就定位到对应提案或段落。区分提交前已有共识与本 PR 中才提出的名字。认领任务、点赞、机器人回复、泛泛的批准均不能证明名称已敲定。
- 未找到接口方案或命名讨论时注明检索范围。仅在仓库明确要求事先讨论或已有决定被违反时据此判定违规。[功能请求的需求关联](pr-investigation.md#功能请求的两项核验)单独核验，已关联对应 Issue 即可满足关联要求，无需另有 RFC 或命名结论。

## 对照命名惯例

优先查目标分支的贡献指南、命名规范和明确例外，再找改动前语义最相近的公开接口。比较职责、使用层级、值类型、默认值、事件触发时机和参数。优先提供一到两个固定版本的文档或类型链接。排除废弃别名、内部实现和本次新增名称本身。找不到可比接口时如实说明。

审查 antd 时，查 [API Naming Rules](https://github.com/ant-design/ant-design/wiki/API-Naming-rules) 和目标版本的 `docs/react/contributing.*`、`components/*/index.*.md`、公开 Props 类型。若无法读取 Wiki，只引用已核实的项目资料。按语义检查受控值、默认值和回调是否成组，例如浮层开关可比对 `open`、`defaultOpen`、`onOpenChange`。区分旧别名与推荐名称、显隐状态变化与动画结束。其他项目按自身约定判断。

同类命名可证明符合惯例，不能代替该提案的讨论记录。反过来，某个名字被提出也不代表它符合仓库规范。只有明确规则冲突或具体误用风险才写入问题清单。

## 证据示例

- [TreeSelect 的需求 #51490](https://github.com/ant-design/ant-design/issues/51490) 提出了 `maxCount`。[这条认领评论](https://github.com/ant-design/ant-design/issues/51490#issuecomment-2459766118) 只能说明有人接手，不能单独证明命名已确认。
- [RFC #53727 的备选名讨论](https://github.com/ant-design/ant-design/discussions/53727#discussioncomment-13045805) 和[命名结论](https://github.com/ant-design/ant-design/discussions/53727#discussioncomment-13045836) 支持使用 `destroyOnHidden`。后续 Splitter 的[行内讨论](https://github.com/ant-design/ant-design/pull/56772#discussion_r3004943801) 说明面板如何覆盖父级设置。[Collapse](https://github.com/ant-design/ant-design/blob/5c8706b1550faf309ed52cf977a7e6b69c957543/components/collapse/index.zh-CN.md#L47) 和 [Tabs](https://github.com/ant-design/ant-design/blob/5c8706b1550faf309ed52cf977a7e6b69c957543/components/tabs/index.zh-CN.md#L73) 是该 PR 基线上的同类命名依据。
