# 实践 07｜使用 GitHub Projects 协作开发 Pi Agent

以实践 06 的需求 Issue 为入口，在同一个小组仓库完成分工、实现和交叉评审。

## 任务一：创建看板并指派任务

1. 在小组 Organization 的 **Projects** 中创建一个 Board。若小组 fork 没有显示 Issues，请由仓库管理员在仓库设置中启用 Issues。
2. 把需求 Issue 加入看板。在小组仓库创建任务 Issue，将需求拆成可检查的工作，例如功能实现、验证用例和运行说明。每条写明交付物与验收办法，链接需求 Issue，在 **Assignees** 中指派负责人，并加入同一看板。
3. 每位组员至少负责一项可追溯的工作。开始做时移到 **In progress**，提交 PR 或验证结果后移到 **In review**，经另一位组员复核且相关改动已合并后移到 **Done**。尚未开始的任务留在 **Todo**。

### 任务 Issue 的标题与正文

每项工作在**小组 Pi 仓库**新建一条 Issue。标题用 `实践课7：[任务] 具体工作`，例如 `实践课7：[任务] 实现会话消息统计命令`。下例中的 `#12` 是本组在实践 06 创建的需求 Issue 编号，填写时换成本组实际编号。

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

由组长在**实践 06 已创建的需求 Issue** 正文末尾补充以下内容，课程以小组为单位验收。

```markdown
## 实践课7：小组协作开发记录

- Project 看板：[看板名称](看板链接)
- 任务 Issue：#13、#14、#15
- 关键 PR：#16、#17
```

将示例编号换成本组的实际编号。教师通过原始记录检查任务分派、状态变化、运行证据和交叉评审。个人仓库可同步本人的工作说明、关键提交或 PR 链接，便于日后展示。

- [GitHub Projects 快速入门](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects)
- [关联 Pull Request 与 Issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)

