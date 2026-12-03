# 系统分析与设计课程作业

湖南师范大学 · 2026 年 · 24 级软件工程 01、02 班

本课程参考教材：《开源软件构建技术：理论与实践》教材(电子工业出版社: ISBN 978-7-121-52361-8)，并做了相应调整


## 最大调整与亮点

（1）参考了课堂调研结果，**基于[Pi Agent](https://github.com/earendil-works/pi)这一最新、影响力大的开源项目进行“系统分析与设计”学习**

（2）**设计了全新的适合小组协作的作业模式，全部作业线上留痕，不限制Git的线上平台**

（3）Git重新设计实践作业，并基于vscode的Git与GitLens插件的演示学习，增加求职竞争力

（4）讲解Git如何结合AI的session分支与代码回退概念

（5）参考课堂调研结果，包管理将主要基于npm和python的包管理，少量学习maven

## 平时作业

| 作业 | 主要任务 |
| --- | --- |
| [第一次｜小组组建与仓库登记](00-group.md) | 建立小组 Organization，登记公开仓库并核对成员权限。 |
| [第二次｜Git 个人分支与 PR](01-git-simple.md) | 在小组仓库创建个人分支，由本人发起 PR，经组员审核合并。 |
| [第三次｜GitHub Actions 与 GitHub Pages](02-github-pages.md) | 搭建个人 MkDocs 文档站，配置自动部署。 |

## Pi Agent 实践课

从安装和使用 Pi Agent 开始，逐步完成本地构建、运行流程跟踪和源码阅读。实践 06–08 沿用实践 02 建立的小组仓库，依次完成需求分析、协作开发和集成验收。

| 实践 | 主要任务 |
| --- | --- |
| [01｜安装与基础使用](practice/01-Pi-Agent-start.md) | 安装 Pi、配置模型，练习文件引用、图片输入和插件使用。 |
| [02｜小组 Fork 与源码初读](practice/02-Pi-Agent-fork.md) | 将课程版 Pi Fork 到小组 Organization，下载源码并初步了解模块。 |
| [03｜依赖安装与本地编译](practice/03-Pi-Agent-source-build.md) | 安装依赖，构建 Pi 并验证本地构建产物能运行。 |
| [04｜模型调用与运行流程](practice/04-Pi-Agent-run.md) | 加日志，对比直接问答与读取文件时的模型请求和工具调用。 |
| [05｜源码泛读与功能定位](practice/05-Pi-Agent-source-reading.md) | 沿实际交互追踪工具调用和会话恢复，定位可修改的功能入口。 |
| [06｜功能分析与小组需求](practice/06-Pi-Agent-feature-proposal.md) | 运行原版 Pi，分析一个使用场景，在小组仓库提出可验收的需求。 |
| [07｜使用 GitHub Projects 协作开发](practice/07-Pi-Agent-team-development.md) | 用看板和 Issue 分工，通过 PR 实现并交叉评审。 |
| [08｜集成验收与演示](practice/08-Pi-Agent-feature-acceptance.md) | 固定交付版本，由组员独立复验并演示小组功能。 |

提交人、交付物、标题格式和截止时间见各次作业说明。要求向课程仓库提交 Issue 时，请使用[课程作业提交入口](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues)。

## 宗旨 ##

以培养学生为核心宗旨，基于基础理论，结合最新技术与进展，让各位同学能够最大程度在课堂学习到有用内容，为后续的求学、求职之路奠定基石。愿与各位同学共同努力成长！


## 致谢 ##
感谢《开源软件构建技术：理论与实践》的编者和参与者提供的详实课件与优秀教程；

感谢Pi Agent开源项目的各位贡献者；

感谢各平台的技术分享与知识贡献者。
