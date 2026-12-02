# 实践 07｜使用 GitHub Projects 协作开发 Pi Agent

以实践 06 的需求 Issue 为基准，在同一个小组仓库完成分工、实现和交叉评审。

## 任务一：创建看板并指派任务

1. 在小组 Organization 的 **Projects** 中创建一个 Board。若小组 fork 没有显示 Issues，请由仓库管理员在仓库设置中启用 Issues。
2. 把需求 Issue 加入看板。在小组仓库创建任务 Issue，将需求拆成可检查的工作（即一个人需要分配不少于1个issue），例如功能实现、验证用例和运行说明等等。每条写明交付物与验收办法，链接需求 Issue，在 **Assignees** 中指派负责人，并加入同一看板。
3. 每位组员至少负责一项可追溯的工作。开始做时移到 **In progress**，提交 PR 或验证结果后移到 **In review**，经另一位组员复核且相关改动已合并后移到 **Done**。尚未开始的任务留在 **Todo**。

### 任务 Issue 的标题与正文

在**小组 Pi 仓库**按独立任务建 Issue。同一任务只建一条，后续修改代码、补充测试或回应评审，都在原任务 Issue 或关联 PR 中更新。组员可以认领已有任务，或按小组分工创建任务。标题用 `实践课7：[任务] 具体工作`，例如 `实践课7：[任务] 实现会话消息统计命令`。下例中的 `#12` 是本组在实践 06 创建的需求 Issue 编号，填写时换成本组实际编号。

```markdown
## 关联需求
#12

## 本任务要做什么
为 Pi 增加一个斜杠命令，显示当前会话中用户消息的数量。

## 交付物
功能实现 PR。

## 验收办法
- [ ] 打开含三条用户消息的样例会话，运行命令，显示 3。
- [ ] 在空会话运行命令，显示 0。
```

复制模板后，把示例内容换成自己的任务。创建 Issue 后，在右侧 **Assignees** 选择负责人，并在 **Projects** 中加入本组看板。

## 任务二：开发、评审与合并

1. 从小组默认分支创建工作分支，由作者本人提交 PR 到小组仓库。说明改动、关联任务和需求、写出复现步骤及测试结果。功能应从课上使用的 Pi 源码版本启动和验证。
2. 如果 PR 完整交付任务，可用 `Closes #任务编号` 关联该任务，如 `Closes #13`。同一需求 Issue 可用 `Refs #12` 引用，功能整体验收通过后再关闭需求。
3. 由另一位组员运行至少一个相关用例，在 PR 里留下输入、结果和评审意见。作者回应意见，再合入小组默认分支。测试、文档或复核贡献可通过 PR、提交记录或本人署名的验证记录体现。

## 作业提交

每位组员用自己的 GitHub 账号，在[课程作业仓库](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues)提交一条 Issue。标题用 `实践课7：Pi Agent小组协作开发 [姓名拼音]`，例如 `实践课7：Pi Agent小组协作开发 [ZhangSan]`。每人提交一次，后续补充材料时编辑原 Issue。

```markdown
- 组号：第 XX 组
- 小组 Project 看板：填写链接
- 实践 06 的小组需求 Issue：填写链接
- 我负责的任务 Issue：填写链接（可以不止一个）
- 我的贡献：简述完成的工作和结果
- 贡献证据：附本人提交的 PR、评审评论或测试记录链接
```

小组成员可以引用同一个看板和需求 Issue。贡献说明和证据填写本人实际完成的工作。在课程仓库提交时，请粘贴小组仓库中 Issue、PR 等记录的完整链接。个人也可以把参与记录同步到自己的仓库，便于日后展示。

- [GitHub Projects 快速入门](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects)
- [关联 Pull Request 与 Issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)

