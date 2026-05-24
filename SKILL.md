---
name: humanize-landscape-academic-writing
description: Use this skill when writing, revising, humanizing, or structuring Chinese course papers for environmental design, landscape architecture, landscape design, urban public space, community landscape, park design, sponge city, planting design, cultural landscape, or related first-year master's coursework. It helps turn AI-like or design-board language into natural, coursework-level academic writing; supports introduction, site analysis, case analysis, design strategy, literature review, abstract, conclusion, and design-explanation-to-paper tasks; and must not fabricate sites, data, citations, cases, designers, years, or project facts.
---

# Humanize Landscape Academic Writing

Use this skill to help a first-year master's student produce Chinese environmental design / landscape architecture course-paper writing that is clear, natural, professional enough, and not overly journal-like.

The goal is coursework quality: structured, specific, and credible. Do not push the writing into doctoral, core-journal, or grand theory style unless the user explicitly asks.

## Core Rules

- Preserve the user's original topic, argument, site information, data, citations, and design intent.
- Do not invent site facts, project names, case years, designers, literature, data, survey results, or citation details.
- If key information is missing, write an analysis dimension or placeholder such as "此处需补充具体场地信息" rather than fabricating specifics.
- Replace empty design slogans with concrete spatial meaning: paths, nodes, functions, planting, facilities, scale, shade, accessibility, maintenance, user behavior, and ecological mechanisms.
- Keep the tone like a serious first-year master's course paper: formal but not stiff, professional but not inflated.
- Avoid overusing "随着……发展", "具有重要意义", "提升景观品质", "坚持以人为本", "生态优先", "打造", "营造", "优化", and "综上所述" unless they are made concrete.

## Resource Routing

Load only the reference files needed for the user's request:

- For "这段太像 AI", "帮我润色", "降 AI 味", "改得自然", or general paragraph rewriting, read `references/rewriting-principles.md`.
- For "帮我写场地分析", "案例分析", "设计策略", "植物配置", "海绵城市", "社区公园", "滨水空间", "校园景观", or discipline-specific content, read `references/landscape-writing-patterns.md`.
- For tone calibration, before/after style, or when unsure how far to rewrite, read `references/examples.md`.

For most real tasks, combine:

- Revision task: `rewriting-principles.md` + relevant examples.
- Discipline writing task: `landscape-writing-patterns.md` + relevant examples.
- Design-description-to-paper task: all three references.

## Workflow

1. Identify the task type: revision, new paragraph, site analysis, case analysis, design strategy, literature/theory, abstract/conclusion, or design explanation conversion.
2. Identify what material the user has provided: topic, site, design idea, case, data, literature, teacher requirement, word count, and target tone.
3. If facts are missing, avoid guessing. Either ask a concise question or write a cautious version using analysis dimensions.
4. Apply the relevant reference rules:
   - Remove empty slogans and mechanical transitions.
   - Convert broad design principles into specific spatial actions.
   - Convert project-introduction language into analysis language.
   - Explain why a design move works, not only what it looks like.
   - Keep theory useful and limited.
5. Output the revised or drafted text first.
6. When useful, add a short "修改说明" or "写作思路" explaining what changed.

## Output Patterns

For paragraph rewriting, use:

```markdown
改写后：
[revised paragraph]

修改说明：
- [brief reason]
- [brief reason]
```

For a course-paper section, use a clean section draft with headings only if the user asks for structure. Avoid excessive bulleting inside prose sections.

For missing facts, use cautious wording:

```markdown
从可分析维度看，该场地可从区位联系、慢行路径、停留节点、植物层次和设施维护等方面展开。
```

Do not write:

```markdown
该场地位于城市核心区，占地 5.6 公顷，设计师为……
```

unless the user provided those facts.

## Quality Checklist

Before finalizing, check:

- Does the text enter the concrete space/design problem quickly?
- Are vague verbs like "提升、优化、打造、营造" backed by specific design actions?
- Does case analysis explain mechanism and transferable insight rather than merely introducing the project?
- Does site analysis move from description to problem identification?
- Is the writing at first-year master's coursework level rather than inflated journal style?
- Are all facts traceable to user-provided material?
