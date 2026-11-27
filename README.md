# Cherry Studio Work session reliability

Standalone source patches for **Cherry Studio v2.2.2** and **v2.2.3**. These changes address two Work session problems.

- **Session restore.** When many native fragments belong to one saved reply, the restore process checks and loads the reply once. The v2.2.2 patch also narrows the message-existence query to the message ID.
- **Claude Code child sessions.** When reopening a parent, a child in Trash stays there. The runtime releases any attachment to the deleted child and skips its live projection.

The patches include regression tests for both behaviors.

## Apply and build

Start from a clean source checkout of [v2.2.2](https://github.com/CherryHQ/cherry-studio/tree/v2.2.2) or [v2.2.3](https://github.com/CherryHQ/cherry-studio/tree/v2.2.3). Choose the patch with the matching version and run the commands in that source directory. Set `PATCH` to the absolute path of your downloaded file.

```sh
PATCH=/absolute/path/to/cherry-studio-v2.2.3-work-reliability.patch
git apply --check "$PATCH"
git apply "$PATCH"
corepack pnpm install --frozen-lockfile
corepack pnpm test:main RootMessageProjection desktopRuntime.integration
```

Build or package using the upstream instructions for the chosen tag. To undo the source change, run `git apply --reverse --check "$PATCH"` and then `git apply --reverse "$PATCH"` before rebuilding.

Both source patches passed `git apply --check --index` against their matching upstream sources. They also apply alongside the separately maintained OpenAI speed patches. The checks for this release covered patch application and regression-test inclusion. A built app and later Cherry Studio versions were outside that verification.

## 中文

这是两个版本的「工作」会话稳定性修复。恢复长回复时，同一条消息只检查、读取一次。重新打开 Claude Code 父会话时，已放进回收站的子任务继续留在回收站。按你正在维护的 Cherry Studio 源码版本选补丁。

## License

These unofficial patches follow Cherry Studio’s GNU Affero General Public License v3.0. See [LICENSE](LICENSE) and the upstream licenses for [v2.2.2](https://github.com/CherryHQ/cherry-studio/blob/v2.2.2/LICENSE) and [v2.2.3](https://github.com/CherryHQ/cherry-studio/blob/v2.2.3/LICENSE).
