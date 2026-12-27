# pr-review

面向开源项目维护者的 GitHub Pull Request 审查技能。除了检查代码和仓库规范，还会追溯旧行为的来历、比较更早的方案，并核实本次改动还能解决哪些 Issue。

可独立安装。默认只读，审查结果返回当前对话，不会发布评论、批准 PR 或关闭 Issue。

## 安装

```bash
npx skills add QDyanbing/pr-review
```

也可以用 `pnpm dlx skills add QDyanbing/pr-review`。在本仓库试用当前版本时运行 `npx skills add .`。

远程审查使用已能访问目标仓库的 GitHub CLI（`gh`）。本地有仓库时可用 `git` 追溯历史，无需切换分支。

## 使用

> 用 `$pr-review` 审查 https://github.com/ant-design/ant-design/pull/60269

> 用 `$pr-review` 看当前仓库的 PR #123，重点检查旧版配置是否仍然有效。

> 用 `$pr-review` 只查这个 PR 有没有更早的实现，以及还有哪些 Issue 可以一起关闭。

只需检查本地改动时，可使用独立的 [code-review](https://github.com/QDyanbing/code-review)。

## 报告示例

发现更早提交、仍在处理同一任务的 PR 时，优先推进先提交的工作，直接对当前开放的 PR 给出 **不建议合并**。下面是虚构示例，省略了证据链接。

> ## 这个 PR 在做什么
>
> sample/clock#52 · `main` · `2222222`
>
> 修复传入 `interval: 0` 时仍需等待 250 毫秒的问题。现在仅在参数为 `undefined` 时使用默认值，并新增了零延迟测试。
>
> ## 结论：🔴 不建议合并
>
> 建议优先推进更早提交的 #48。当前单测通过，但未覆盖配置重置场景。
>
> ## 🔍 同题 PR
>
> - **#48**　早 10 分钟，等待复审。
> - **#53**　晚 15 分钟，修改中。
>
> ## 🕰️ 历史与兼容性
>
> #4 为重置配置的用户保留了 `null` 回退到 `250` 的行为。本次改动会直接返回 `null`。
>
> ## 🔗 相关 Issue
>
> - #42 已关联，新增测试完整覆盖零延迟场景。
> - #43 的复现步骤与新增测试一致，合入修复后也可关闭。
> - #44 还要求兼容 `null`，暂不能关闭。
>
> ## 📋 问题清单
>
> ### 🟡 【建议修复】中优先级
>
> - **重置配置后延迟值不再是数字** — `src/schedule.js:12`
>
>   客户端重置配置时会传入 `null`。建议用 `interval ?? 250` 保留零值和默认值回退，并补充重置场景的回归测试。

已关闭或已合并的早期 PR 只作为历史依据。例如 [Ant Design #30475](https://github.com/ant-design/ant-design/pull/30475#issuecomment-1375038832) 已因冲突关闭，因此不会阻止后续处理同一问题的 [#60269](https://github.com/ant-design/ant-design/pull/60269)。

完整规则见[审查流程](skills/pr-review/SKILL.md)和[输出格式](skills/pr-review/references/output-contract.md)。

## License

[MIT](LICENSE)
