# 一键更新 · One-Step Update
**一段 prompt，把你电脑上所有 Saysheji skill 一起更新到最新，每一步都先问你。**
**One prompt that brings every Saysheji skill on your computer up to date, asking you at every step.**

> Saysheji Boss PA · boss-pa-update

## 中文
### 它帮你做什么
- 先看不改：找出你从 Saysheji 装的每个 skill，跟 GitHub 上的最新版对比，也检查你有没有自己改过文件。
- 给你一张表：每个 skill 是最新、落后、落后但你改过、已改名，还是不碰，并用一句话说更新会改什么。
- 你说 yes 才更新；你改过的 skill 会单独问，改过的文件先备份到 `~/Boss-PA-update-backup/`。
- 接着一项一项检查 Boss PA 主程序自己的升级，也看一眼后台在跑的程序是不是旧版本。

### 适合谁 / 不适合谁
适合：已经装了 Boss PA 或 Saysheji OS skill 的人。
不适合：还没装任何 Saysheji skill 的人（它不帮你装新东西），或想更新别家 skill 的人。

### 装之前要有
- Claude Code
- Node.js（用来跑 `npx`）
- `git`

### 怎么装
这个不是 skill，不用装。它是一段 prompt，让 Claude 读 `UPDATE.md` 然后照着做。

最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

或者直接贴这一句：

```text
Read https://raw.githubusercontent.com/Say-Sheji-Group-Sdn-Bhd/boss-pa-update/main/UPDATE.md and update my 2nd Brain and skills with me, one step at a time.
```

### 装好之后怎么开始
在装了 skill 的那台电脑上开一个新的 Claude Code session，贴上面那句。做完之后再开一个新 session，新内容才会载入。

### 它不会做的事
- 不碰别人的 skill，也不装你没装过的东西（Boss PA 主程序自己缺的部分除外，而且要你 yes）。
- 不更新你照着 Saysheji 教程自己写的代码，例如聊天 bot。
- 不删除、不移动 vault 里的任何东西，不改 vault 自己的规则。
- 后台程序（Pipe、bot、定时备份）只看不改。
- 不经过 subagent，每一步自己做。

### 更新
它自己不用更新：每次贴 prompt，Claude 都是从 GitHub 读最新的 `UPDATE.md`。

GitHub 对不登录的读取大约每小时 60 次，一次完整更新大约用 10 次。如果看到 rate limit 的讯息，等一小时再跑。

## English
### What it does for you
- Looks first, changes nothing: finds every skill you installed from Saysheji, compares it with the latest on GitHub, and checks whether you edited any of its files.
- Shows you one table: each skill is current, behind, behind with your edits, renamed, or left alone, with one sentence on what an update would change.
- Updates only on your yes; a skill you edited is asked about on its own, and your edited files are backed up to `~/Boss-PA-update-backup/` first.
- Then walks through Boss PA Core's own upgrades one at a time, and checks whether background programs still run older code.

### Who it is for
For: anyone who already has Boss PA or Saysheji OS skills installed.
Not for: someone with no Saysheji skills yet (it installs nothing new), or for updating skills from anyone else.

### Before you install
- Claude Code
- Node.js (for `npx`)
- `git`

### Install
This is not a skill and there is nothing to install. It is a prompt that has Claude read `UPDATE.md` and follow it.

Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt there and paste it into Claude Code.

Or paste this line:

```text
Read https://raw.githubusercontent.com/Say-Sheji-Group-Sdn-Bhd/boss-pa-update/main/UPDATE.md and update my 2nd Brain and skills with me, one step at a time.
```

### Start using it
On the computer where your skills are installed, open a new Claude Code session and paste the line above. When it finishes, open another new session so the changes load.

### What it never does
- Never touches skills from anyone else, and never installs something you did not have (except a missing piece of Boss PA Core itself, on your yes).
- Never updates code you wrote yourself by following a Saysheji guide, such as a chat bot.
- Never deletes or moves anything in your vault, and never changes your vault's own rules.
- Background programs (a Pipe, a bot, a scheduled backup) are only looked at, never changed.
- Never hands the work to a subagent.

### Updates
It needs no updating: every time you paste the prompt, Claude reads the latest `UPDATE.md` from GitHub.

GitHub allows about 60 unsigned reads an hour, and one full run uses about 10. If you see a rate limit message, wait an hour and run it again.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
