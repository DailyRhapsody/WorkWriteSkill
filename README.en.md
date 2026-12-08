# WorkWriteSkill

[简体中文](README.md) | English

An [editing guide](SKILL.md) for AI assistants that write professional Chinese: product requirements, technical proposals, research reports, and weekly updates. Cut boilerplate without losing who said something, when it applies, or what nobody has measured yet.

**Before** · A fictional progress report:

> 本次试点取得了显著成效。两家试点门店反馈盘点比以前快，实际用时尚未测量。

**After**

> 两家试点门店反馈盘点比以前快，实际用时尚未测量。

The edit removes one sentence: “The pilot achieved significant results.” Two stores *reported* that stocktaking felt faster. Nobody had timed it. The rest of the paragraph already says exactly what the author knows.

## 1. Install and try it

From your project directory, install the skill for Claude Code and Codex. If you use just one, keep only that agent name. This command requires Node.js and Git.

```sh
npx skills add DailyRhapsody/WorkWriteSkill --skill WorkWriteSkill --agent claude-code codex -y
```

Try the paragraph above with this prompt:

```text
用 WorkWriteSkill 改这段周报，发给运营负责人。保留能确认的事实和仍未测量的部分，只给修改后的正文。
```

You can also [read the guide](SKILL.md) without installing anything, or clone the repo and ask any file-aware assistant to read `WorkWriteSkill/SKILL.md` before editing:

```sh
git clone --depth 1 https://github.com/DailyRhapsody/WorkWriteSkill.git
```

## 2. What changes in a draft

| Common problem | What the guide asks for |
| --- | --- |
| A requirement promises “flexible configuration.” A developer cannot tell when it is done. | Name the person who can change the setting, the conditions, and the visible result. See the [sample requirement](references/style-profile-prd.md). |
| A report treats an interviewee’s impression as a measured outcome. | Keep the attribution and scope. Say which metric has not been measured. |
| Each option gets a page, but their costs and constraints are hard to compare. | Compare the options against the same criteria in one table. Use prose for why one was chosen. |
| An edit quietly turns “available in the pilot” into “released.” | Check the actor, scope, and status against the source. Qualifiers that change the claim stay. |

The [full guide and review checklist](SKILL.md) contain fifteen rules for writing and reviewing Chinese documents.

## 3. Checking an edit

Read the new draft against the original. Can the reader still tell who made the claim and under what conditions it holds? Changing “staff reported” to “we verified” is grounds to reject an edit, even if the prose reads better.

The guide is for professional written Chinese. A simple rewrite can go straight to editing. For disputed or consequential claims, it calls for at least two rounds of independent review and revision. If only one assistant is available, say that independent review was not completed. The Markdown file itself does not call other models or verify sources.

## 4. License and acknowledgments

[MIT](LICENSE). The organization of this README was inspired by [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills). Some Chinese editing rules are adapted from `deslop-zh`; see [third-party notices](THIRD_PARTY_NOTICES.md) for attribution and further reading.
