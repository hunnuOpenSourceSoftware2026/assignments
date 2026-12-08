# 01-git-simple｜第一次 Git 实验：个人分支与 PR

本页供同学完成第一次 Git 实验，并核对个人 PR、作业提交链接及评分记录。

**本次作业要求**：每组在自己的 Organization 下建立一个公开的本章节仓库（建议命名 `git-simple`）；组内每人亲自完成本地实验，在同一个小组仓库的个人分支提交自己的 `members/<平台登录名>/README.md`，本人发起 PR，由另一位同学(组长或指定审核人)审核并合并；最后本人向教师统一入口提交已合并的 PR 链接。**不得由组长代交**。

**评分核查日期**：2026-10-7。

**✓**＝已有证据满足该项；**×**＝已有证据不满足。

**作业仓库示意** [git-simple](https://github.com/hunnuOpenSourceSoftware2026/git-simple)

**更正方法：** 到[教师统一入口的 Issue 页面](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/new/choose)提交更正。携带01-git-simple label

## 零、课堂内前置实验

每位同学自己在终端完成以下步骤。`alice` 和邮箱只是示例，请换成自己使用的别名和平台已验证邮箱；`git config` 在当前仓库中设置，不要求全局配置。已经完成的同学检查 `~/git-course-simple/local-practice/notes.md` 与 `plan.md` 是否存在，向教师展示操作记录即可，无须重复覆盖原笔记。

```bash
mkdir -p ~/git-course-simple/local-practice
cd ~/git-course-simple/local-practice
pwd
git init -b main
git status

git config user.name "alice"
git config --get user.name
git config user.email "换成自己的已验证邮箱"
git config --get user.email

echo "# 我的 Git 学习笔记" > notes.md
cat notes.md
git status
echo "# 我的学习计划" > plan.md
cat plan.md
git status

git add notes.md plan.md
git status
git diff --staged
git commit -m "建立笔记和学习计划"
git status
git log --oneline

echo "这是一句准备放弃的练习文字。" >> notes.md
cat notes.md
git status
git diff
git restore notes.md
cat notes.md
git status
git diff
git log --oneline

rm plan.md
ls
git status
git diff
git restore plan.md
ls
cat plan.md
git status
```

**课堂验收：** 能解释两次 `git restore` 各恢复了什么；执行后 `notes.md` 不含临时追加的那句话，`plan.md` 存在，`git status` 显示工作区干净，`git log --oneline` 包含首次提交。本地放弃的临时修改不会出现在远程 PR 中，教师可在课堂抽查或要求终端操作记录。若原目录已经执行过 `git init` 和首次提交，不要重复初始化、覆盖或提交。

## 一、准备本组章节仓库

**每组共用一个仓库，不是每人建一个同名仓库。** 组长在本组 Organization 下创建公开仓库 `git-simple`，将组长和所有组员加入组织并授予必要的仓库访问权限；创建包含 README 的 `main`或`master` 分支，提供仓库主页 URL（形如 `https://github.com/example-org/git-simple`）。组员分别用自己的账号创建分支、推送和发 PR。

当前使用 Gitee 的小组也按同样的个人分支与 PR 流程完成，在教师入口的更正 Issue 说明仓库地址；教师人工核验 Gitee PR。

## 二、在本组仓库完成个人文件

以下用 GitHub 登录名 `alice` 和小组仓库 `example-org/git-simple` 演示；使用 Gitee 的同学将 `alice` 改为本人 Gitee 登录名，仓库 URL 换成实际 Gitee 地址。已 clone 的同学进入现有仓库，无须再次 clone；如果本地已有 `group-work` 目录，不要用 clone 覆盖。

```bash
cd ~/git-course-simple
git clone https://github.com/example-org/git-simple.git group-work
cd group-work
git switch main
git pull --ff-only origin main
git switch -c homework/alice
mkdir -p members/alice
cp ../local-practice/notes.md members/alice/README.md
```

用编辑器打开 `members/alice/README.md`，保留原笔记标题，在末尾**用自己的话**补充：

```markdown
## 第一次 Git 实验总结

1. `git add` 的作用是：
2. `git commit` 的作用是：
3. 本次实验中 `git restore notes.md` 的作用是：
4. `commit` 与 `push` 的区别是：
```

提交前检查暂存内容是否只含自己的一个文件：

```bash
git status
git add members/alice/README.md
git diff --staged
git commit -m "提交 alice 的第一次Git实验总结"
git log --oneline -n 3
git push -u origin homework/alice
```

分支 `homework/alice`、目录 `members/alice/`、PR 标题中的 `alice` 都须换成**本人相同的平台登录名**。如果推送提示无权限，请组长核实组织成员及仓库权限；本人解决后继续，不要让组长代为提交。若分支名已存在，在自己的分支上继续，不要重复创建。

## 三、本人发 PR，另一人审核并合并

在本组章节仓库中，使用自己的平台账号发起 Pull Request：`base: main`，`compare: homework/alice`；标题为 `第一次Git实验作业：alice`。正文说明已完成实验，请另一位同学检查是否只修改 `members/alice/README.md`。

另一位同学检查 **Files changed** 并留下可见的审核意见；组长或指定审核人点击合并。无人可审核时可让组长赋予组员审核的权限。

本人在合并后同步并确认：

```bash
git switch main
git pull --ff-only origin main
git log --oneline -n 5
cat members/alice/README.md
```

不得直接向 `main` 推送，不得由组长替别人发 PR 或交 Issue。

## 四、到教师统一入口交链接

打开[教师仓库 Issue 提交页面](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/new/choose)，选择本次 Git 作业对应的表单。**每组提交一条作业 Issue**，填写组号、本组章节仓库 URL、小组成员对应账号、小组成员对应PR地址。参考示例 [本次issue示例](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/2)，注意携带正确label

不要在公开 Issue 填写敏感信息。有异议请在该 Issue 留言复核。

## 验收标准（每人 100 分）

**个人部分 85 分 + 小组共享的仓库准备 5 分。** 组内某人未提交，不扣其他人的个人分；小组 5 分仅核验组织与本次章节仓库的公开可访问性，不以其他组员是否交作业为条件。`00-group` 的组织与成员登记另行核查，不在这里重复按缺席人数扣分。

| 范围 | 项目 | 分值 | 教师核验什么 |
| --- | --- | ---: | --- |
| 个人 | 本人账号与个人路径 | 20 | 本人平台账号发起 PR，并提交 `members/<本人平台登录名>/README.md`；账号与教师掌握的名单一致 |
| 个人 | 内容理解 | 35 | 保留笔记标题；四问均有本人撰写且基本准确的解释 |
| 个人 | 分支与 PR | 20 | 本人的 `homework/<登录名>` 分支向 `main` 发 PR；标题、正文符合要求，PR 已合并 |
| 个人 | 修改范围 | 10 | PR 的 Files changed 仅有本人的指定文件，未改他人文件 |
| 小组 | 合并后同步 | 10 | `main` 中有本人文件，能展示自己拉取并核对后的结果 |
| 小组 | 章节仓库准备 | 5 | 本组 Organization 与公开的 `git-simple` 章节仓库存在，仓库可访问；全组共享此 5 分，不随组员交卷数量变化 |
| **合计** |  | **100** | **个人 85 + 小组 15** |


## 每组打分情况

下表是登记与公示的**待填模板**，`—` 表示尚未收到或尚未核验，不代表零分。
### 第一层：小组与章节仓库

| 组号 | 当前组织地址（待核时以 00-group 为准） | 本次章节仓库 URL | 小组分（15） |
| ---: | --- | --- | :---: |
| 1 | [https://gitee.com/pinhaodui](https://gitee.com/pinhaodui) | 待登记 | — |
| 2 | 待更正（现登记为个人账号） | 待登记 | — |
| 3 | [https://gitee.com/sad-open-sourse-learing](https://gitee.com/sad-open-sourse-learing) | 待登记 | — |
| 4 | [https://github.com/wzryqidong-2026](https://github.com/wzryqidong-2026) | 待登记 | — |
| 5 | 待更正（现登记为个人账号） | 待登记 | — |
| 6 | 待更正（现登记为个人账号） | 待登记 | — |
| 7 | [https://github.com/SAD-OpenLab](https://github.com/SAD-OpenLab) | 待登记 | — |
| 8 | 待更正（现登记为个人账号） | 待登记 | — |
| 9 | [https://github.com/tri-queens-code-lab](https://github.com/tri-queens-code-lab) |[https://github.com/tri-queens-code-lab/group9-chapter3](https://github.com/tri-queens-code-lab/group9-chapter3) | 15 | 
| 10 | [https://github.com/aaa-course-project](https://github.com/aaa-course-project) | 待登记 | — |
| 11 | 待更正（现登记为个人账号） | 待登记 | — |
| 12 | [https://github.com/softh-dev](https://github.com/softh-dev) | [https://github.com/softh-dev/group-chapter3](https://github.com/softh-dev/group-chapter3) |15 |
| 13 | [https://github.com/Wolf-F4](https://github.com/Wolf-F4) | 待登记 | — |
| 14 | 待更正（现登记为个人账号） | 待登记 | — |
| 15 | [https://github.com/fishplasma](https://github.com/fishplasma) | [https://github.com/fishplasma/git-simple](https://github.com/fishplasma/git-simple) | 15|
| 16 | [https://github.com/Learning-Rate-LR](https://github.com/Learning-Rate-LR) | 待登记 | — |
| 17 | [https://github.com/System-Analysis-Homework](https://github.com/System-Analysis-Homework) | 待登记 | — |
| 18 | [https://github.com/Team-Kawhi](https://github.com/Team-Kawhi) | 待登记 | — |
| 19 | [https://github.com/star091221](https://github.com/star091221) | 待登记 | — |
| 20 | [https://github.com/shizishizi111](https://github.com/shizishizi111) | 待登记 | — |
| 21 | [https://github.com/s-y-s-temdesign](https://github.com/s-y-s-temdesign) | 待登记 | — |
| 22 | 待更正（现登记为个人账号） | 待登记 | — |
| 23 | [https://github.com/liushuchang1](https://github.com/liushuchang1) | 待登记 | — |
| 24 | [https://github.com/superheror](https://github.com/superheror) | 待登记 | — |
| 25 | [https://github.com/MangDui](https://github.com/MangDui) | [https://github.com/MangDui/01-git-simple](https://github.com/MangDui/01-git-simple) | 15 |
| 26 | [https://github.com/WeLikeVibeCoding](https://github.com/WeLikeVibeCoding) | [https://github.com/WeLikeVibeCoding/git-simple](https://github.com/WeLikeVibeCoding/git-simple) | 15 |
| 27 | 待更正（现登记为个人账号） | 待登记 | — |
| 28 | [https://github.com/OpenSourceLearning2](https://github.com/OpenSourceLearning2) | 待登记 | — |
| 99 | [https://github.com/OpenSourceLearning2](https://github.com/hunnuOpenSourceSoftware2026) | [https://github.com/hunnuOpenSourceSoftware2026/git-simple](https://github.com/hunnuOpenSourceSoftware2026/git-simple) | 15 |



### 第二层：个人提交与评分

各组下方逐人登记本人账号和已合并的 PR 地址。若教师希望成绩仅私下发布，可保留此表作为教师私有版，公开版只展示平台账号和核查状态。

#### 第 99 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | ---  | 
| chenwuyang | [audio-visual](https://github.com/audio-visual) | [https://github.com/hunnuOpenSourceSoftware2026/git-simple/pull/1](https://github.com/hunnuOpenSourceSoftware2026/git-simple/pull/1) | 85 |
| ruokuanwu| [ruokuanwu](https://github.com/ruokuanwu) |[https://github.com/hunnuOpenSourceSoftware2026/git-simple/pull/2](https://github.com/hunnuOpenSourceSoftware2026/git-simple/pull/2) | 55 |
| 刘力阁 | [um-rs](https://github.com/um-rs) | [PR #1](https://github.com/WeLikeVibeCoding/git-simple/pull/1) | 85 |
| 傅国瑞 | [fugory](https://github.com/fugory) | [PR #4](https://github.com/WeLikeVibeCoding/git-simple/pull/4) | 85 |
| 罗伟城 | [xiangsi-max](https://github.com/xiangsi-max) | [PR #5](https://github.com/WeLikeVibeCoding/git-simple/pull/5) | 85 |
| 李首冲 | [seteor-re](https://github.com/seteor-re) | [PR #3](https://github.com/WeLikeVibeCoding/git-simple/pull/3) | 85 |
| 钟啸 | [CirnoNine9](https://github.com/CirnoNine9) | [PR #2](https://github.com/WeLikeVibeCoding/git-simple/pull/2) | 85 |
| 苏可 | [sophiasu051119-glitch](https://github.com/sophiasu051119-glitch) | [PR #1](https://github.com/tri-queens-code-lab/group9-chapter3/pull/1) | 85 |
| 胡嘉豪 | [HNNU-OD](https://github.com/HNNU-OD) | [首次 PR #2](https://github.com/tri-queens-code-lab/group9-chapter3/pull/2) / [修订 PR #4](https://github.com/tri-queens-code-lab/group9-chapter3/pull/4) | 85 |
| 谭灿英 | [ttt587](https://github.com/ttt587) | [PR #3](https://github.com/tri-queens-code-lab/group9-chapter3/pull/3) | 85 |
| 邓鑫 | [dx0110](https://github.com/dx0110) | [PR #2](https://github.com/MangDui/01-git-simple/pull/2) | 82：正文仍保留 `alice` |
| 李晟熙 | [LSX-item](https://github.com/LSX-item) | [PR #4](https://github.com/MangDui/01-git-simple/pull/4) | 85 |
| 毛恩奇 | [Mao123415](https://github.com/Mao123415) | [PR #3](https://github.com/MangDui/01-git-simple/pull/3) | 82: 正文仍保留 `alice` |
| jinsilong | [Telemono](https://github.com/Telemono) | [PR #1](https://github.com/fishplasma/git-simple/pull/1) | 85 |
| wangyuanqin | [yuan-0-meta](https://github.com/yuan-0-meta) | [PR #3](https://github.com/fishplasma/git-simple/pull/3) | 85 |
| zouyanyi | [ZoriaYi](https://github.com/ZoriaYi) | [PR #2](https://github.com/fishplasma/git-simple/pull/2) | 85 |
| 杨欣华 | [faw-k123](https://github.com/faw-k123) | [PR #8](https://github.com/softh-dev/group-chapter3/pull/8) | 85 |
| 钟萱 | [zx-123470](https://github.com/zx-123470) | [PR #1](https://github.com/softh-dev/group-chapter3/pull/1) | 85 |
| 于傲然 | [pupycyper](https://github.com/pupycyper) | [PR #5](https://github.com/softh-dev/group-chapter3/pull/5) | 85 |





#### 第 2 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 陈光彩 | [chencai170](https://github.com/chencai170) | [PR #2](https://github.com/chencai11/chapter3/pull/2) | 73：−3 未保留学习笔记标题；−3 PR 正文为空；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 夏添来 | [VersyF](https://github.com/VersyF) | [PR #3](https://github.com/chencai11/chapter3/pull/3) | 57：−10 指定路径不符（实际 members/Versy/README.md）；−3 未保留学习笔记标题；−3 git commit 的答案未交代保存到本地版本库；−5 分支要求不符（homework/Versy → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−4 未见另一位同学留下可见审核 |
| 祝彬涵 | [ak4399-ctrl](https://github.com/ak4399-ctrl) | [PR #4](https://github.com/chencai11/chapter3/pull/4) | 78：−3 未保留学习笔记标题；−4 未见另一位同学留下可见审核 |

#### 第 3 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 廖博涵 | [Ottor1](https://github.com/Ottor1) | [PR #1](https://github.com/SAD-OpenStudy/chapter3/pull/1) | 73：−3 未保留学习笔记标题；−3 PR 正文为空；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 陈智杰 | [czj-daniel-knox](https://github.com/czj-daniel-knox) | [PR #2](https://github.com/SAD-OpenStudy/chapter3/pull/2) | 58：−10 指定路径不符（实际 members/Daniel/README.md）；−5 分支要求不符（homework/Daniel → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−3 PR 正文未说明检查本次个人修改的请求；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 王栋新 | [yun12345R](https://github.com/yun12345R) | [PR #3](https://github.com/SAD-OpenStudy/chapter3/pull/3) | 75：−3 未保留学习笔记标题；−3 PR 正文为空；−4 未见另一位同学留下可见审核 |
| 欧建 | [cv123456807](https://github.com/cv123456807) | [PR #8](https://github.com/SAD-OpenStudy/chapter3/pull/8) | 78：−3 PR 标题未用本人登录名或未标明本次 Git 实验；−4 未见另一位同学留下可见审核 |
| 喻权 | [yuquan66611](https://github.com/yuquan66611) | [PR #9](https://github.com/SAD-OpenStudy/chapter3/pull/9) | 60：−10 指定路径不符（实际 members/yuquan/README.md）；−5 分支要求不符（homework/yuquan → main，源仓库非本组仓库）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−3 PR 正文为空；−4 未见另一位同学留下可见审核 |

#### 第 4 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 许俊 | [Juliet977](https://github.com/Juliet977) | [PR #4](https://github.com/wzryqidong666/git-team-homework/pull/4) | 71：−3 未保留学习笔记标题；−8 第 4 问未比较 commit 与 push；−3 PR 标题未用本人登录名或未标明本次 Git 实验 |
| 李知润 | [lzr-xsy](https://github.com/lzr-xsy) | [PR #5](https://github.com/wzryqidong666/git-team-homework/pull/5) | 64：−10 指定路径不符（实际 members/lzr-xsy/notes.md）；−3 未保留学习笔记标题；−8 未回答 commit 与 push 的区别 |

#### 第 6 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 杜勇毅 | [maplen1ght](https://github.com/maplen1ght) | [PR #4](https://github.com/astudytissue/git-simple/pull/4) | 82：−3 未保留学习笔记标题 |
| 周家浩 | [zj818136](https://github.com/zj818136) | [PR #5](https://github.com/astudytissue/git-simple/pull/5) | 80：−5 分支要求不符（homework/zj818136-2 → main） |
| 刘子喻 | [Liuziyu0714](https://github.com/Liuziyu0714) | [PR #2](https://github.com/astudytissue/git-simple/pull/2) | 85 |
| 朱家豪 | [Zhu20060529](https://github.com/Zhu20060529) | [PR #6](https://github.com/astudytissue/git-simple/pull/6) | 82：−3 PR 正文未说明检查本次个人修改的请求 |

#### 第 7 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 解欣玥 | [LengGuang2678](https://github.com/LengGuang2678) | [PR #1](https://github.com/SAD-OpenLab/01-git-simple/pull/1) | 80：−3 PR 正文仍有他人或示例路径；−2 由 PR 作者本人合并 |
| 曹洁 | [OdeurCuivre](https://github.com/OdeurCuivre) | [PR #4](https://github.com/SAD-OpenLab/01-git-simple/pull/4) | 85 |
| 谌思雨 | [siyu2026](https://github.com/siyu2026) | [PR #2](https://github.com/SAD-OpenLab/01-git-simple/pull/2) | 85 |
| 梁誉允 | [pigsy123](https://github.com/pigsy123) | [PR #3](https://github.com/SAD-OpenLab/01-git-simple/pull/3) | 85 |

#### 第 10 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 陈宇斌 | [Chenyubin-lang](https://github.com/Chenyubin-lang) | [PR #1](https://github.com/aaa-course-project/git-simple/pull/1) | 79：−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 陈励 | [15873669723](https://github.com/15873669723) | [PR #2](https://github.com/aaa-course-project/git-simple/pull/2) | 85 |
| 曾志强 | [Alice-Lynn](https://github.com/Alice-Lynn) | [PR #3](https://github.com/aaa-course-project/git-simple/pull/3) | 85 |
| 杨斯惠 | [Yes-ysh](https://github.com/Yes-ysh) | [PR #4](https://github.com/aaa-course-project/git-simple/pull/4) | 85 |

#### 第 11 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 魏美城 | [macy1124](https://github.com/macy1124) | [PR #3](https://github.com/Systemteam-alwayswin/git-simple/pull/3) | 76：−3 PR 正文为空；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 周恬恬 | [zhoutiantian616](https://github.com/zhoutiantian616) | [PR #2](https://github.com/Systemteam-alwayswin/git-simple/pull/2) | 76：−3 PR 正文未说明检查本次个人修改的请求；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 王婧 | [keyser66](https://github.com/keyser66) | [PR #1](https://github.com/Systemteam-alwayswin/git-simple/pull/1) | 63：−10 指定路径不符（实际 members/keyser/README.md）；−5 分支要求不符（homework/keyser → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−4 未见另一位同学留下可见审核 |
| 魏铃峂霏 | [4everik](https://github.com/4everik) | [PR #4](https://github.com/Systemteam-alwayswin/git-simple/pull/4) | 60：−10 指定路径不符（实际 members/wltf/README.md）；−3 未保留学习笔记标题；−5 分支要求不符（homework/WLTF → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−4 未见另一位同学留下可见审核 |

#### 第 13 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 肖璟媛 | [lazzy123456](https://github.com/lazzy123456) | [PR #2](https://github.com/Wolf-F4/group13-chapter3/pull/2) | 61：−10 指定路径不符（实际 members/lazzy/README.md）；−5 分支要求不符（homework/lazzy → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 国梓濛 | [sakgratama-collab](https://github.com/sakgratama-collab) | [PR #3](https://github.com/Wolf-F4/group13-chapter3/pull/3) | 85 |
| 曾紫婷 | [zinnia1214](https://github.com/zinnia1214) | [PR #1](https://github.com/Wolf-F4/group13-chapter3/pull/1) | 64：−10 指定路径不符（实际 members/Zinnia/README.md）；−3 未保留学习笔记标题；−5 分支要求不符（homework/Zinnia → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验 |
| 曹紫欣 | [czx666859](https://github.com/czx666859) | [PR #4](https://github.com/Wolf-F4/group13-chapter3/pull/4) | 69：−10 指定路径不符（实际 homework/czx666859/README.md）；−3 未保留学习笔记标题；−3 PR 标题未用本人登录名或未标明本次 Git 实验 |

#### 第 14 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 李韵怡 | [7uuu-uuu](https://github.com/7uuu-uuu) | [PR #2](https://github.com/open-source-slackers/git-simple/pull/2) | 79：−3 未保留学习笔记标题；−3 PR 正文未说明检查本次个人修改的请求 |
| 奉静怡 | [jyer910](https://github.com/jyer910) | [PR #1](https://github.com/open-source-slackers/git-simple/pull/1) | 81：−4 未见另一位同学留下可见审核 |

#### 第 16 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 占竞 | [Jing-Zhan](https://github.com/Jing-Zhan) | [PR #5](https://github.com/Learning-Rate-LR/01-git-submit/pull/5) | 68：−5 分支 Jing-Zhan 未按 homework/<登录名> 命名；−3 PR 标题未标明本次 Git 实验；−3 PR 正文为空；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 黄雨婷 | [hhyt28](https://github.com/hhyt28) | [PR #2](https://github.com/Learning-Rate-LR/01-git-submit/pull/2) | 75：−3 PR 标题未用本人登录名或未标明本次 Git 实验；−3 PR 正文未说明检查本次个人修改的请求；−4 未见另一位同学留下可见审核 |
| 汤佳琪 | [jiaqitang-1](https://github.com/jiaqitang-1) | [PR #3](https://github.com/Learning-Rate-LR/01-git-submit/pull/3) | 73：−5 分支要求不符（Jiaqi-Tang → main）；−3 PR 正文未说明检查本次个人修改的请求；−4 未见另一位同学留下可见审核 |
| 陈灵湘 | [Xoyeir](https://github.com/Xoyeir) | [PR #11](https://github.com/Learning-Rate-LR/01-git-submit/pull/11) | 55：−10 指定路径不符（实际 members/Lingxiang-Chen/notes.md）；−3 未保留学习笔记标题；−5 分支要求不符（homework/Lingxiang_Chen → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−3 PR 正文未说明检查本次个人修改的请求；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |

#### 第 17 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 张佳琦 | [Phantasy-28](https://github.com/Phantasy-28) | [PR #3](https://github.com/System-Analysis-Homework/git-simple/pull/3) | 67：−10 指定路径不符（实际 members/Phantvsy/README.md）；−5 分支要求不符（homework/Phantvsy → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验 |
| 冉鹏洲 | [R4NZH0U](https://github.com/R4NZH0U) | [PR #2](https://github.com/System-Analysis-Homework/git-simple/pull/2) | 85 |
| 罗进 | [BrandonRowe-l](https://github.com/BrandonRowe-l) | [PR #1](https://github.com/System-Analysis-Homework/git-simple/pull/1) | 82：−3 PR 正文未说明检查本次个人修改的请求 |

#### 第 18 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 付悰安 | [quan-gen](https://github.com/quan-gen) | [PR #1](https://github.com/Team-Kawhi/git-simple/pull/1) | 78：−3 PR 正文仍有他人或示例路径；−4 未见另一位同学留下可见审核 |
| 李艺淼 | [its-manty](https://github.com/its-manty) | [PR #5](https://github.com/Team-Kawhi/git-simple/pull/5) | 81：−4 未见另一位同学留下可见审核 |
| 洪嘉伟 | [kky-112](https://github.com/kky-112) | [PR #4](https://github.com/Team-Kawhi/git-simple/pull/4) | 54：−3 未保留学习笔记标题；−8 没有回答 git restore notes.md；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−3 PR 正文未说明检查本次个人修改的请求；−4 未见另一位同学留下可见审核；−10 PR 修改 2 个文件，超出个人单文件要求 |

#### 第 19 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 周怡君 | [Yijun-Zhou6568](https://github.com/Yijun-Zhou6568) | [PR #2](https://github.com/star091221/git-simple/pull/2) | 82：−3 PR 标题未用本人登录名或未标明本次 Git 实验 |
| 陈柄竹 | [cbz0211](https://github.com/cbz0211) | [PR #3](https://github.com/star091221/git-simple/pull/3) | 82：−3 未保留学习笔记标题 |
| 秦钰欣 | [3478415652](https://github.com/3478415652) | [PR #4](https://github.com/star091221/git-simple/pull/4) | 60：−10 指定路径不符（实际 members/qyx/README.md）；−3 未保留学习笔记标题；−5 分支要求不符（homework/qyx → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−4 未见另一位同学留下可见审核 |

#### 第 20 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 袁诗文 | [shizi-shizi](https://github.com/shizi-shizi) | [PR #1](https://github.com/shizishizi111/git-simple/pull/1) | 85 |
| 王陈业 | [rtzsh](https://github.com/rtzsh) | [PR #2](https://github.com/shizishizi111/git-simple/pull/2) | 68：−3 未保留学习笔记标题；−5 分支要求不符（mytask → main）；−3 PR 正文未说明检查本次个人修改的请求；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 龚健 | [Mr-ship](https://github.com/Mr-ship) | [PR #3](https://github.com/shizishizi111/git-simple/pull/3) | 35：−3 未保留学习笔记标题；−32 内容是 status、log、pull、clone、diff 介绍，四问均未作答；−5 分支要求不符（main → main，源仓库非本组仓库）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−3 PR 正文未说明检查本次个人修改的请求；−4 未见另一位同学留下可见审核 |

#### 第 21 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 刘洋 | [L-Y-LEARN](https://github.com/L-Y-LEARN) | [PR #1](https://github.com/nai-lon-g/git-simple/pull/1) | 78：−3 未保留学习笔记标题；−4 未见另一位同学留下可见审核 |

#### 第 22 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 张涛 | [Tao-2333](https://github.com/Tao-2333) | [PR #1](https://github.com/hunnuOpenSourceSoftware2026Group001/chapter3/pull/1) | 79：−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 张玟涛 | [lyriraymond2369-a11y](https://github.com/lyriraymond2369-a11y) | [PR #2](https://github.com/hunnuOpenSourceSoftware2026Group001/chapter3/pull/2) | 60：−10 指定路径不符（实际 members/wentao-2333/README.md）；−3 未保留学习笔记标题；−5 分支要求不符（homeword/wentao-2333 → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−4 未见另一位同学留下可见审核 |
| 瞿凯峰 | [Li0Fong1](https://github.com/Li0Fong1) | [PR #3](https://github.com/hunnuOpenSourceSoftware2026Group001/chapter3/pull/3) | 78：−3 PR 正文未说明检查本次个人修改的请求；−4 未见另一位同学留下可见审核 |
| 刘尚昆 | [GRAGEKUN](https://github.com/GRAGEKUN) | [PR #6](https://github.com/hunnuOpenSourceSoftware2026Group001/chapter3/pull/6) | 70：−5 分支要求不符（homework/GRAGEKUN-supplement → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−3 PR 正文为空；−4 未见另一位同学留下可见审核 |

#### 第 23 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 刘舒畅 | [shuchang3](https://github.com/shuchang3) | [PR #1](https://github.com/liushuchang1/git-simple/pull/1) | 76：−3 PR 标题未用本人登录名或未标明本次 Git 实验；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |
| 肖楚惟 | [egg1000-cpu](https://github.com/egg1000-cpu) | [PR #2](https://github.com/liushuchang1/git-simple/pull/2) | 82：−3 PR 正文仍有他人或示例路径 |
| 周姝奕 | [jully-91](https://github.com/jully-91) | [PR #6](https://github.com/liushuchang1/git-simple/pull/6) | 85 |
| 邓珊 | [shan18374533](https://github.com/shan18374533) | [PR #4](https://github.com/liushuchang1/git-simple/pull/4) | 85 |
| 何梦楠 | [Aglioble](https://github.com/Aglioble) | [PR #5](https://github.com/liushuchang1/git-simple/pull/5) | 67：−10 指定路径不符（实际 members/nan/README.md）；−5 分支要求不符（homework/nan → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验 |

#### 第 24 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 阳凌杰 | [3524967016ylj-jpg](https://github.com/3524967016ylj-jpg) | [PR #6](https://github.com/superheror/group24-chapter3/pull/6) | 57：−10 指定路径不符（实际 members/yanglingjie/README.md）；−3 未保留学习笔记标题；−5 分支要求不符（homework/yang → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−3 PR 正文未说明检查本次个人修改的请求；−4 未见另一位同学留下可见审核 |
| 周丽 | [zhou043](https://github.com/zhou043) | [PR #3](https://github.com/superheror/group24-chapter3/pull/3) | 67：−10 指定路径不符（实际 members/zhouli/README.md）；−5 分支要求不符（homework/zhouli → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验 |
| 郭夏琪 | [qiqi341](https://github.com/qiqi341) | [PR #2](https://github.com/superheror/group24-chapter3/pull/2) | 66：−10 指定路径不符（实际 members/xiaqi/README.md）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−2 由 PR 作者本人合并；−4 未见另一位同学留下可见审核 |

#### 第 27 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| zgypx228 | [zgypx228](https://github.com/zgypx228) | [PR #2](https://github.com/RoxyOS-i/System-Analysis/pull/2) | 81：−4 未见另一位同学留下可见审核 |

#### 第 28 组

| 组员姓名 | 平台账号 | 地址：本人 PR / 作业 Issue | 个人分（85） |
| --- | --- | --- | --- |
| 赵禹翔 | [Chrono-Sharon](https://github.com/Chrono-Sharon) | [PR #1](https://github.com/SoftwareGrp28/git-simple/pull/1) | 61：−10 指定路径不符（实际 members/Chrono-Sharno/README.md）；−3 未保留学习笔记标题；−5 分支要求不符（homework/Chrono-Sharno → main）；−3 PR 标题未用本人登录名或未标明本次 Git 实验；−3 PR 正文未说明检查本次个人修改的请求 |
| 顾翎妤 | [yuuuuoooo](https://github.com/yuuuuoooo) | [PR #2](https://github.com/SoftwareGrp28/git-simple/pull/2) | 85 |
| 郑亦婷 | [Chuixiyue](https://github.com/Chuixiyue) | [PR #3](https://github.com/SoftwareGrp28/git-simple/pull/3) | 82：−3 未保留学习笔记标题 |

### 待审核 Issue

[#16](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/16)、[#46](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/46)、[#49](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/49)、[#50](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/50)、[#57](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/57)、[#59](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/59)、[#60](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/60)、[#142](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/142)
