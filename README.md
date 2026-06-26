# AMO Skills

AMO account skill collection. This repository is an index and workspace for AMO-owned skills; each skill stays in its own repository and is mounted here as a Git submodule.

## Clone

```bash
git clone --recurse-submodules https://github.com/AMortalsOdyssey/amo-skills.git
```

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

## Skills

| Path | Repository | Purpose |
| --- | --- | --- |
| `skills/humanize-content` | `AMortalsOdyssey/humanize-content-skill` | Humanize copy, articles, video scripts, and image concepts; includes `blog-of-anthropic` style rules. |
| `skills/conversation-recap-to-obsidian` | `AMortalsOdyssey/conversation-recap-to-obsidian` | Save conversation recaps into Obsidian daily and weekly notes. |
| `skills/share-pages-publisher` | `AMortalsOdyssey/share-pages-publisher-skill` | Publish Share Pages artifacts from local content. |
| `skills/team-wiki` | `AMortalsOdyssey/team-wiki-skill` | Manage Git-backed team wiki pages. |
| `skills/wechat-article-to-obsidian` | `AMortalsOdyssey/wechat-article-to-obsidian` | Save WeChat public account articles as clean Markdown in Obsidian. |
| `skills/follow-builders-sidecar` | `AMortalsOdyssey/follow-builders-sidecar` | Run the follow-builders sidecar workflow. |

## Packages

| Path | Repository | Purpose |
| --- | --- | --- |
| `packages/mail-invoice-archiver` | `AMortalsOdyssey/mail-invoice-archiver` | Multi-skill package for syncing and archiving invoice emails. |

## Maintenance

Update all submodules to their pinned commits:

```bash
git submodule update --init --recursive
```

Pull the latest commit from every submodule's default branch:

```bash
git submodule update --remote --merge
```

After updating submodule pointers, commit the changed gitlinks in this collection repository.

When adding a new skill:

```bash
git submodule add https://github.com/AMortalsOdyssey/<repo>.git skills/<skill-name>
git commit -m "Add <skill-name> skill submodule"
```

Keep implementation changes inside the child skill repository. This collection should only track submodule pointers and lightweight index documentation.
