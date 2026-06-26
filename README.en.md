<div align="center">

[中文](./README.md) · **English**

# 🧰 AMO Skills

#### A focused collection of AMO-owned AI Skills

[![License](https://img.shields.io/badge/License-MIT-3B82F6?style=for-the-badge)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-6-10B981?style=for-the-badge)](#-skills)
[![Content Types](https://img.shields.io/badge/Content_Types-1-EC4899?style=for-the-badge)](#-content-types)
[![Packages](https://img.shields.io/badge/Packages-1-F59E0B?style=for-the-badge)](#-packages)
[![AgentSkills](https://img.shields.io/badge/AgentSkills-Standard-8B5CF6?style=for-the-badge)](https://agentskills.io)

[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-D97706?style=flat-square&logo=anthropic&logoColor=white)](#-install)
[![Codex](https://img.shields.io/badge/Codex-Skill-10B981?style=flat-square&logo=openai&logoColor=white)](#-install)
[![OpenCode](https://img.shields.io/badge/OpenCode-Skill-3B82F6?style=flat-square)](#-install)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Skill-8B5CF6?style=flat-square)](#-install)

</div>

AMO Skills is a collection of structured agent instructions maintained under the AMortalsOdyssey account. The collection covers writing, Obsidian workflows, Share Pages publishing, Git-backed team wikis, WeChat article archiving, and feed delivery automation.

This repository is an index and workspace. Every top-level skill under `skills/` is mounted as a Git submodule, while implementation work stays in each child repository. `humanize-content/vendor/copywriting/` also carries a third-party writing reference, `khazix-writer`, for personal-voice long-form writing.

---

## 📋 Index

| Name | One-liner | SKILL.md |
|---|---|---|
| 🪄 [**humanize-content**](#-humanize-content) | Humanizes Chinese or bilingual content with concrete details, point of view, and less AI smell | [SKILL.md](https://github.com/AMortalsOdyssey/humanize-content-skill/blob/main/SKILL.md) |
| 🗂️ [**conversation-recap-to-obsidian**](#-conversation-recap-to-obsidian) | Turns conversations, daily notes, and weekly notes into review-ready Obsidian records | [SKILL.md](https://github.com/AMortalsOdyssey/conversation-recap-to-obsidian/blob/main/SKILL.md) |
| 🌐 [**share-pages-publisher**](#-share-pages-publisher) | Publishes Markdown, HTML, SVG, Mermaid, slide decks, and app artifacts to Share Pages | [SKILL.md](https://github.com/AMortalsOdyssey/share-pages-publisher-skill/blob/main/SKILL.md) |
| 📚 [**team-wiki**](#-team-wiki) | Manages Git-backed team wiki pages, indexes, logs, sync, and external imports | [SKILL.md](https://github.com/AMortalsOdyssey/team-wiki-skill/blob/main/SKILL.md) |
| 📰 [**wechat-article-to-obsidian**](#-wechat-article-to-obsidian) | Saves WeChat public-account articles as clean Markdown notes in Obsidian | [SKILL.md](https://github.com/AMortalsOdyssey/wechat-article-to-obsidian/blob/main/SKILL.md) |
| 🛰️ [**follow-builders-sidecar**](#-follow-builders-sidecar) | Takes over scheduling and delivery for the follow-builders digest workflow | [SKILL.md](https://github.com/AMortalsOdyssey/follow-builders-sidecar/blob/main/SKILL.md) |

---

## 📦 Install

In any agent that supports Skills, such as Claude Code, Codex, or OpenClaw, say:

```text
Install this skill: https://github.com/AMortalsOdyssey/<skill-repo>
```

Replace `<skill-repo>` with a child repository, for example `humanize-content-skill`, `conversation-recap-to-obsidian`, or `share-pages-publisher-skill`.

To clone the full collection:

```bash
git clone --recurse-submodules https://github.com/AMortalsOdyssey/amo-skills.git
```

If you already cloned it without submodules:

```bash
git submodule update --init --recursive
```

The `khazix-writer` reference is a third-party vendor submodule under `humanize-content`:

```text
skills/humanize-content/vendor/copywriting/khazix-skills/khazix-writer
```

---

## ✨ Skills

<a id="-skills"></a>

<table>
<tr><td>

<a id="-humanize-content"></a>

### 🪄 humanize-content

> *"Do not just make the words smooth. Make them sound like a real person speaking from a real situation."*

This skill rewrites or critiques Chinese and bilingual content across articles, tutorials, product copy, Xiaohongshu notes, video scripts, image prompts, and poster concepts. It identifies the medium first, then adds concrete situations, evidence, role perspective, and verifiable detail.

**Content Types**

<a id="-content-types"></a>

[![AMO Humanize](https://img.shields.io/badge/AMO-Humanize_Content-10B981?style=flat-square)](https://github.com/AMortalsOdyssey/humanize-content-skill/blob/main/SKILL.md)
[![Writing](https://img.shields.io/badge/Writing-khazix--writer-EC4899?style=flat-square)](https://github.com/KKKKhazix/khazix-skills/tree/main/khazix-writer)
[![Submodule](https://img.shields.io/badge/Submodule-khazix--skills-8B5CF6?style=flat-square)](https://github.com/KKKKhazix/khazix-skills)

`khazix-writer` is mounted under `humanize-content/vendor/copywriting/` as a third-party writing and copywriting reference. It comes from [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills), with the actual writing skill under `khazix-writer/SKILL.md`. It is useful as an example of packaging a personal WeChat long-form writing voice into a Skill.

**Good for**

- Removing generic AI tone from public-facing copy
- Making technical articles, product docs, and social posts more grounded
- Reviewing where a draft still feels templated or under-evidenced

**How to trigger**

```text
Make this sound less AI-generated
Humanize this article
Rewrite this using the blog-of-anthropic style rule
This Xiaohongshu draft feels too vague; make it more concrete
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/humanize-content-skill/blob/main/SKILL.md) · [khazix-writer/SKILL.md](https://github.com/KKKKhazix/khazix-skills/blob/main/khazix-writer/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

### 🗂️ conversation-recap-to-obsidian

> *"Do not compress a chat into a summary. Turn it into notes that can be reviewed, linked, and continued later."*

This skill writes conversation recaps, daily summaries, and weekly reports into Obsidian. It focuses on outcomes, decisions, key points, and durable links rather than transcript-like logs.

**It works across three layers**

- Session entries: capture one work block into a Daily Note
- Daily summaries: merge same-day work into reusable conclusions
- Weekly reports: synthesize related work across days

**How to trigger**

```text
Save this conversation recap to Obsidian
Refresh today's Daily Note summary
Create last week's weekly report
Merge these project updates across several days
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/conversation-recap-to-obsidian/blob/main/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

### 🌐 share-pages-publisher

> *"Turn local content into a clean, stable, shareable page."*

This skill is the Share Pages publishing SOP. It publishes Markdown, HTML, SVG, Mermaid, slide decks, frontend app artifacts, and conversation summaries to a Share Pages Cloudflare Worker, with privacy cleanup before upload.

**What it can do**

- Create public or explicitly encrypted Share Pages links
- Preserve Markdown, SVG, Mermaid, and text as source when possible
- Package full slide decks and frontend apps instead of isolated HTML
- Verify access, title rendering, and sensitive-marker cleanup

**How to trigger**

```text
Publish this Markdown to Share Pages
Create a public link for this report
Publish this HTML page
Make this content an encrypted share page
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/share-pages-publisher-skill/blob/main/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

### 📚 team-wiki

> *"A team wiki is not a pile of Markdown files. It has to sync, track changes, and stay maintainable."*

This skill manages Git-backed team wikis with fixed config, explicit branches, schema routing, pull-rebase before push, monthly logs by commit time, project change logs, and index maintenance.

**Core rules**

- Wiki operations go through Git clone, pull, and push
- Every write appends a log entry
- Branch, path, and project description come from config
- Imported external content enters the same wiki structure

**How to trigger**

```text
Sync the team wiki
Create a new wiki page
Import this Feishu Markdown into the wiki
Update the wiki index and change log
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/team-wiki-skill/blob/main/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

### 📰 wechat-article-to-obsidian

> *"A WeChat article should become searchable, linkable Markdown, not just another saved URL."*

This skill saves WeChat public-account articles into Obsidian. It fetches server-rendered content with `curl`, parses it with Node.js, cleans it into Markdown, and writes title, author, publish time, and source URL into frontmatter.

**It automatically handles**

- Preserving article images and links
- Removing promotional tails and decorative WeChat clutter
- Merging special section headings
- Saving to the configured default Obsidian path

**How to trigger**

```text
Save this WeChat article to Obsidian
Archive this mp.weixin.qq.com link
Batch import these WeChat articles
Save it under reading/ai
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/wechat-article-to-obsidian/blob/main/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

### 🛰️ follow-builders-sidecar

> *"Do not patch the upstream skill. Take over the scheduling, generation, and delivery layer beside it."*

This OpenClaw-only sidecar imports the original follow-builders config, disables the original cron, owns its own scheduled job, watches upstream feed commits, generates digests, and delivers them through OpenClaw or Feishu cards.

**Good for**

- Taking over follow-builders delivery
- Switching daily or weekly frequency, language, timezone, or delivery driver
- Checking whether sidecar takeover worked
- Rolling back to the original cron

**How to trigger**

```text
Take over follow-builders delivery
Switch builders digest to weekly
Check sidecar status
Disable sidecar and restore the original cron
```

→ [SKILL.md](https://github.com/AMortalsOdyssey/follow-builders-sidecar/blob/main/SKILL.md)

</td></tr>
</table>

---

## 📦 Packages

<a id="-packages"></a>

<table>
<tr><td>

### 🧾 mail-invoice-archiver

> *"The mailbox web UI finds invoices. The local runtime organizes, deduplicates, packages, and summarizes them."*

This is a multi-shape skill package with OpenClaw, Codex, Hermes entries, and one shared Python runtime. The reliable workflow is to download usable invoice files from the real mailbox web UI first, then let the runtime import, deduplicate, report, and package monthly archives.

**What it can do**

- Import PDF or image invoices downloaded from webmail by month
- Deduplicate by invoice number and amount
- Skip OFD-only files, itineraries, hotel folios, and non-final invoice material
- Generate monthly summaries, delivery bundles, and merged PDFs

→ [README.md](https://github.com/AMortalsOdyssey/mail-invoice-archiver/blob/main/README.md) · [Codex SKILL.md](https://github.com/AMortalsOdyssey/mail-invoice-archiver/blob/main/codex-skills/mail-invoice-archiver/SKILL.md)

</td></tr>
</table>

---

## 🛠️ Maintenance

This repository tracks submodule pointers and lightweight index documentation. Implementation changes should happen in the child skill repositories.

Update all submodules to their pinned commits:

```bash
git submodule update --init --recursive
```

Pull the latest commit from every submodule's default branch:

```bash
git submodule update --remote --merge
```

Add a new top-level skill:

```bash
git submodule add https://github.com/AMortalsOdyssey/<repo>.git skills/<skill-name>
git commit -m "Add <skill-name> skill submodule"
```

Add a writing or copywriting reference type under `humanize-content`:

```bash
git -C skills/humanize-content submodule add https://github.com/<owner>/<repo>.git types/<type-name>
```

---

## 🌟 About

AMO Skills is a practical skill collection under the AMortalsOdyssey account. It does not try to cover everything. It focuses on repeated real workflows that are worth turning into structured agent instructions.

If a skill helps you, feel free to use, modify, and redistribute it. Questions and suggestions are welcome in the relevant child repository or in this collection repository.

---

<div align="center">

[MIT License](./LICENSE) · Free to use, modify, and redistribute

Made by [@AMortalsOdyssey](https://github.com/AMortalsOdyssey)

</div>
