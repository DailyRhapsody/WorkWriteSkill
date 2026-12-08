# WorkWriteSkill

[简体中文](README.md) | English

An [editing guide](SKILL.md) for AI assistants that write professional Chinese: product requirements, technical proposals, research reports, and weekly updates. Cut boilerplate without losing who said something, when it applies, or what nobody has measured yet.

**Before** · A fictional progress report:

> 本次试点取得了显著成效。两家试点门店反馈盘点比以前快，实际用时尚未测量。

**After**

> 两家试点门店反馈盘点比以前快，实际用时尚未测量。

The edit removes one sentence: “The pilot achieved significant results.” Two stores *reported* that stocktaking felt faster. Nobody had timed it. The rest of the paragraph already says exactly what the author knows.

## 1. The fifteen writing rules

1. [Write specific, parallel headings](SKILL.md#一红线一标题必须专业且对称). Use a similar grammatical form for headings at the same level. They need not be the same length.
2. [Write direct sentences](SKILL.md#二红线二句式规范). State the claim plainly. Cut rhetorical questions, stock openings, and comparisons framed as a negation.
3. [Use professional language](SKILL.md#三红线三使用专业语言). Define unfamiliar terms on first use. Replace vague jargon with a concrete actor or action.
4. [Number headings hierarchically](SKILL.md#四红线四标题必须带编号从一级逐级往下). Leave the document title unnumbered. Number body headings in sequence without skipping a level.
5. [Keep the drafting process out of the document](SKILL.md#五红线五交互仅作分析依据正文不掺过程性文字). Use the brief to guide editorial choices. Remove chat instructions and commentary on how the draft was written.
6. [Cut previews, asides, and needless transitions](SKILL.md#六红线六减少过渡预告与备注语句). Remove sentences that merely announce the next section. Put a necessary condition in the sentence it qualifies.
7. [Use visuals where they explain more than prose](SKILL.md#七红线七减少纯文字输出多用可视化). Diagram a workflow or compare options in a table. Use prose to explain the choice without repeating the visual.
8. [Verify claims before writing; use figures selectively](SKILL.md#八红线八先调研核实结论不堆数字). Check research and field records. Mark what remains uncertain; retain necessary figures such as parameters and prices.
9. [Remove contradictions, repetition, and filler](SKILL.md#九红线九全文无矛盾无重复无冗余). Use one term for each concept. Check conflicting claims against the source and keep repeated arguments in one place.
10. [Do the checks you claim](SKILL.md#十红线十不要偷懒). Even a short draft needs source checks and a full read-through. Say which checks remain undone.
11. [Break analysis, background, and proposals into numbered points](SKILL.md#十一红线十一分析背景方案必须分点拆分). Give each point one claim, followed by the reasoning that supports it.
12. [Cross-review and revise complex work](SKILL.md#十二红线十二复杂问题必须多agent交叉评审与自动优化). Have multiple AI assistants independently check the facts, reasoning, and adherence to the rules. Review and revise at least twice.
13. [Learn from the author’s edits](SKILL.md#十三红线十三文风蒸馏与自我优化). With permission, turn recurring corrections into rules or examples. Keep unpublished drafts and personal feedback local.
14. [Challenge assumptions, including your own](SKILL.md#十四红线十四保持批判性). Look for a counterexample and identify when a conclusion stops holding. Apply the same test to your own claims.
15. [Add only what the reader needs](SKILL.md#十五红线十五如无必要勿增实体). Omit sections, fields, and prompts with no clear use. Retain errors, risks, and constraints that affect a decision.

## 2. Install and try it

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

## 3. What changes in a draft

| Common problem | What the guide asks for |
| --- | --- |
| A requirement promises “flexible configuration.” A developer cannot tell when it is done. | Name the person who can change the setting, the conditions, and the visible result. See the [sample requirement](references/style-profile-prd.md). |
| A report treats an interviewee’s impression as a measured outcome. | Keep the attribution and scope. Say which metric has not been measured. |
| Each option gets a page, but their costs and constraints are hard to compare. | Compare the options against the same criteria in one table. Use prose for why one was chosen. |
| An edit quietly turns “available in the pilot” into “released.” | Check the actor, scope, and status against the source. Qualifiers that change the claim stay. |

The [full guide](SKILL.md) includes sentence-level examples and a final review checklist.

## 4. Checking an edit

Read the new draft against the original. Can the reader still tell who made the claim and under what conditions it holds? Changing “staff reported” to “we verified” is grounds to reject an edit, even if the prose reads better.

The guide is for professional written Chinese. A simple rewrite can go straight to editing. For disputed or consequential claims, it calls for at least two rounds of independent review and revision. If only one assistant is available, say that independent review was not completed. The Markdown file itself does not call other models or verify sources.

## 5. License and acknowledgments

[MIT](LICENSE). The organization of this README was inspired by [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills). Some Chinese editing rules are adapted from `deslop-zh`; see [third-party notices](THIRD_PARTY_NOTICES.md) for attribution and further reading.
