<div align="center">

**中文** · [English](./README.en.md)

# 🧰 AMO Skills

#### AMO 自用的一组 AI Skill，集中放在这里

[![License](https://img.shields.io/badge/License-MIT-3B82F6?style=for-the-badge)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-6-10B981?style=for-the-badge)](#-skills)
[![Content Types](https://img.shields.io/badge/Content_Types-1-EC4899?style=for-the-badge)](#-content-types)
[![Packages](https://img.shields.io/badge/Packages-1-F59E0B?style=for-the-badge)](#-packages)
[![AgentSkills](https://img.shields.io/badge/AgentSkills-Standard-8B5CF6?style=for-the-badge)](https://agentskills.io)

[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-D97706?style=flat-square&logo=anthropic&logoColor=white)](#-安装方式)
[![Codex](https://img.shields.io/badge/Codex-Skill-10B981?style=flat-square&logo=openai&logoColor=white)](#-安装方式)
[![OpenCode](https://img.shields.io/badge/OpenCode-Skill-3B82F6?style=flat-square)](#-安装方式)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Skill-8B5CF6?style=flat-square)](#-安装方式)

</div>

这里是 AMO 账号维护的 AI Skill 集合。每个 Skill 都是在真实工作流里沉淀出来的结构化指令集，面向写作、Obsidian、Share Pages、团队 Wiki、公众号文章归档和信息流自动化等场景。

这个仓库本身是索引和工作区：`skills/` 里的每个 Skill 都以 Git submodule 挂载，实际实现保留在各自独立仓库里。`humanize-content` 下面的 `vendor/copywriting/` 还挂了一个第三方文字 / 文案类参考：`khazix-writer`，用于参考个人风格写作 Skill 的组织方式。

---

## 📋 目录

| 名字 | 一句话 | SKILL.md |
|---|---|---|
| 🪄 [**humanize-content（内容去 AI 味）**](#-humanize-content内容去-ai-味) | 把中文或双语内容改得更像真人写的：更具体、更有判断、更少模板腔 | [SKILL.md](https://github.com/AMortalsOdyssey/humanize-content-skill/blob/main/SKILL.md) |
| 🗂️ [**conversation-recap-to-obsidian（会话总结入库）**](#-conversation-recap-to-obsidian会话总结入库) | 把对话、日报、周报整理成可复盘的 Obsidian 笔记 | [SKILL.md](https://github.com/AMortalsOdyssey/conversation-recap-to-obsidian/blob/main/SKILL.md) |
| 🌐 [**share-pages-publisher（Share Pages 发布）**](#-share-pages-publishershare-pages-发布) | 把 Markdown、HTML、SVG、Mermaid、幻灯片和前端产物发布成 Share Pages 链接 | [SKILL.md](https://github.com/AMortalsOdyssey/share-pages-publisher-skill/blob/main/SKILL.md) |
| 📚 [**team-wiki（团队 Wiki）**](#-team-wiki团队-wiki) | 用 Git 管理团队 Wiki：同步、写页、索引、日志和外部内容导入 | [SKILL.md](https://github.com/AMortalsOdyssey/team-wiki-skill/blob/main/SKILL.md) |
| 📰 [**wechat-article-to-obsidian（公众号文章入库）**](#-wechat-article-to-obsidian公众号文章入库) | 把微信公众号文章抓取、清洗并保存成 Obsidian Markdown | [SKILL.md](https://github.com/AMortalsOdyssey/wechat-article-to-obsidian/blob/main/SKILL.md) |
| 🛰️ [**follow-builders-sidecar（Builders 信息流边车）**](#-follow-builders-sidecarbuilders-信息流边车) | 接管 follow-builders 的定时与投递层，生成并发送信息流摘要 | [SKILL.md](https://github.com/AMortalsOdyssey/follow-builders-sidecar/blob/main/SKILL.md) |

---

## 📦 安装方式

在 Claude Code、Codex、OpenClaw 等支持 Skill 的 Agent 里，直接说：

```text
帮我安装这个 skill：https://github.com/AMortalsOdyssey/<skill-repo>
```

把 `<skill-repo>` 换成上面任意一个 Skill 的独立仓库，比如 `humanize-content-skill`、`conversation-recap-to-obsidian`、`share-pages-publisher-skill`。

如果你要把这个集合仓库完整拉下来：

```bash
git clone --recurse-submodules https://github.com/AMortalsOdyssey/amo-skills.git
```

如果已经普通 clone 了，再补一次子模块：

```bash
git submodule update --init --recursive
```

`khazix-writer` 是 `humanize-content` 下面的第三方 vendor submodule。完整拉取后，它位于：

```text
skills/humanize-content/vendor/copywriting/khazix-skills/khazix-writer
```

---

## ✨ Skills

<a id="-skills"></a>

<table>
<tr><td>

<a id="-humanize-content内容去-ai-味"></a>

### 🪄 humanize-content（内容去 AI 味）

> *"不要只把话写顺。要让它像一个真的人，在一个真的处境里说出来。"*

这个 Skill 用来处理中文或双语内容：文章、教程、产品文案、小红书笔记、视频脚本、图片提示词、海报概念都可以。它会先判断内容媒介，再按对应规则补足真实场景、具体证据、角色视角和可验证细节。

**内容类型**

<a id="-content-types"></a>

[![AMO Humanize](https://img.shields.io/badge/AMO-Humanize_Content-10B981?style=flat-square)](https://github.com/AMortalsOdyssey/humanize-content-skill/blob/main/SKILL.md)
[![Writing](https://img.shields.io/badge/Writing-khazix--writer-EC4899?style=flat-square)](https://github.com/KKKKhazix/khazix-skills/tree/main/khazix-writer)
[![Submodule](https://img.shields.io/badge/Submodule-khazix--skills-8B5CF6?style=flat-square)](https://github.com/KKKKhazix/khazix-skills)

`khazix-writer` 是挂在 `humanize-content/vendor/copywriting/` 下的第三方文字 / 文案类参考。它来自 [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)，实际写作 Skill 在 `khazix-writer/SKILL.md`，适合参考“个人公众号长文风格如何被封装成 Skill”。

**适合**

- 把泛泛而谈的 AI 文案改得更像真人写的
- 给技术文章、产品说明、社媒内容增加具体感和可信度
- 检查一段内容哪里还像模板、哪里缺证据

**怎么触发**

```text
把这段话去 AI 味
让这篇文章更像真人写的
按 blog-of-anthropic 的风格改一下
这段小红书文案太空了，帮我改实一点
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/humanize-content-skill/blob/main/SKILL.md) · [khazix-writer/SKILL.md](https://github.com/KKKKhazix/khazix-skills/blob/main/khazix-writer/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="-conversation-recap-to-obsidian会话总结入库"></a>

### 🗂️ conversation-recap-to-obsidian（会话总结入库）

> *"不是把聊天压缩成摘要，而是把它变成之后真的能复盘、能链接、能继续推进的笔记。"*

这个 Skill 用来把一次对话、一天的工作记录或一周的项目进展整理进 Obsidian。它关注结果、处理过程、关键结论和后续可链接的文档，而不是生成流水账。

**它会处理三层内容**

- 单次会话：沉淀成 Daily Note 里的工作条目
- 当日总结：把同一天的多个事项合并成可复盘摘要
- 周报整理：跨天合并同类事项，输出更适合复盘和发送的版本

**怎么触发**

```text
总结这次会话到 Obsidian
刷新今天的 Daily Note 总结
帮我整理上周周报
把这几天的项目进展合并一下
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/conversation-recap-to-obsidian/blob/main/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="-share-pages-publishershare-pages-发布"></a>

### 🌐 share-pages-publisher（Share Pages 发布）

> *"把本地内容变成一个干净、稳定、能分享的页面。"*

这个 Skill 是 Share Pages 的发布 SOP。它可以把 Markdown、HTML、SVG、Mermaid、幻灯片、前端应用产物和当前对话总结发布到 Share Pages Cloudflare Worker，并在上传前做必要的隐私清理。

**它能做什么**

- 生成公开或按需加密的 Share Pages 链接
- 保留 Markdown / SVG / Mermaid 等源格式，让页面运行时渲染
- 对 slide deck / 前端 app 做完整资源打包，而不只是传一个孤立 HTML
- 校验页面是否能访问、标题是否存在、敏感标记是否泄露

**怎么触发**

```text
把这个 Markdown 发到 Share Pages
给这份报告生成一个公开链接
把这个 HTML 页面发布出去
这个内容需要加密分享
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/share-pages-publisher-skill/blob/main/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="-team-wiki团队-wiki"></a>

### 📚 team-wiki（团队 Wiki）

> *"团队 Wiki 不是一堆 Markdown 文件，而是要能同步、能追踪、能长期维护的知识库。"*

这个 Skill 用 Git 管理团队 Wiki：固定配置入口、显式分支、schema 路由、推送前 rebase、按提交月份写 log，并维护项目级 Change Log 和导航索引。

**核心原则**

- Wiki 操作一律通过 Git clone / pull / push 完成
- 每次写操作都要追加日志
- 分支、路径和项目描述都来自配置，不靠临时猜测
- 外部文档导入后，也要进入同一套 Wiki 结构

**怎么触发**

```text
同步团队 Wiki
帮我新增一个 Wiki 页面
把这份飞书 Markdown 导入 Wiki
更新 Wiki 的 index 和 change log
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/team-wiki-skill/blob/main/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="-wechat-article-to-obsidian公众号文章入库"></a>

### 📰 wechat-article-to-obsidian（公众号文章入库）

> *"看到一篇公众号文章，不想只收藏链接，要变成 Obsidian 里可搜索、可引用的 Markdown。"*

这个 Skill 用来保存微信公众号文章。它通过 `curl` 拉取服务端渲染内容，再用 Node.js 清洗成 Markdown，最后写入 Obsidian：标题、作者、发布时间、来源链接都会进入 frontmatter。

**它会自动处理**

- 保留正文图片和链接
- 清理公众号尾部装饰、关注提示和多余排版
- 合并特殊小节标题
- 根据配置写入默认 Obsidian 路径

**怎么触发**

```text
保存这篇公众号文章到 Obsidian
把这个 mp.weixin.qq.com 链接归档一下
批量导入这些微信文章
存到 reading/ai 目录
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/wechat-article-to-obsidian/blob/main/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="-follow-builders-sidecarbuilders-信息流边车"></a>

### 🛰️ follow-builders-sidecar（Builders 信息流边车）

> *"不改上游 skill，只把定时、生成和投递这层接过来。"*

这个 Skill 是 `follow-builders` 的 OpenClaw-only sidecar。它会导入原配置、停掉原 cron、创建自己的定时任务，定期检查上游 feed 变更，生成 digest，并通过 OpenClaw 或飞书卡片投递。

**适合**

- 想接管 follow-builders 的定时投递
- 想切换日报 / 周报、语言、时区或投递渠道
- 想检查 sidecar 是否接管成功
- 想回滚到原来的 cron

**怎么触发**

```text
接管 follow-builders 的投递
把 builders 摘要改成每周发送
检查 sidecar 状态
关闭 sidecar，恢复原 cron
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/follow-builders-sidecar/blob/main/SKILL.md)

</td></tr>
</table>

---

## 📦 Packages

<a id="-packages"></a>

<table>
<tr><td>

<a id="-mail-invoice-archiver发票归档"></a>

### 🧾 mail-invoice-archiver（发票归档）

> *"邮箱网页负责找发票，本地 runtime 负责整理、去重、打包和汇总。"*

这是一个多形态 skill package，包含 OpenClaw、Codex、Hermes 入口和同一套 Python runtime。它的工作流是先从真实邮箱 Web UI 下载可用发票文件，再由本地 runtime 导入、去重、生成报表、打包月度归档。

**它能做什么**

- 按月份导入从邮箱下载的 PDF / 图片发票
- 用发票号码和金额去重
- 跳过 OFD-only、行程单、酒店水单等非最终发票材料
- 生成月度汇总、交付包和合并 PDF

→ [README.md](https://github.com/AMortalsOdyssey/mail-invoice-archiver/blob/main/README.md) · [Codex SKILL.md](https://github.com/AMortalsOdyssey/mail-invoice-archiver/blob/main/codex-skills/mail-invoice-archiver/SKILL.md)

</td></tr>
</table>

---

## 🛠️ 维护方式

这个仓库只跟踪子模块指针和轻量索引文档。Skill 的实现改动应进入对应子仓库。

更新所有子模块到当前锁定提交：

```bash
git submodule update --init --recursive
```

拉取每个子模块默认分支的最新提交：

```bash
git submodule update --remote --merge
```

新增一个 Skill：

```bash
git submodule add https://github.com/AMortalsOdyssey/<repo>.git skills/<skill-name>
git commit -m "Add <skill-name> skill submodule"
```

在 `humanize-content` 下面新增文字 / 文案类外部类型：

```bash
git -C skills/humanize-content submodule add https://github.com/<owner>/<repo>.git types/<type-name>
```

---

## 🌟 关于

AMO Skills 是 AMortalsOdyssey 账号下的一组自用 AI Skill 集合。这里的 Skill 不追求大而全，优先解决真实工作里反复出现、值得沉淀成结构化流程的问题。

如果某个 Skill 对你有帮助，欢迎直接使用、修改、再分发；如果发现问题，也欢迎在对应子仓库或这个集合仓库里提 Issue。

---

<div align="center">

[MIT License](./LICENSE) · 自由使用 / 修改 / 再分发

Made by [@AMortalsOdyssey](https://github.com/AMortalsOdyssey)

</div>
