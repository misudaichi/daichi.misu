---
name: ir-visual-blackboard-notes
description: "Use this skill when the user provides a video, image, screenshots, or photographed slides containing IR learning content and asks to extract, organize, or explain it for an IR beginner in a school-blackboard style. Trigger on requests such as 黒板まとめ, IR初心者向け, 覚えるべきこと, 教材化, or structured study notes from visual material. Do not use when the user only wants a verbatim transcription."
metadata:
  author: daichi-misu
  version: "1.0"
---

# IR Visual Blackboard Notes

## Purpose

Convert IR-related visual source material into a structured beginner textbook that can be understood without reopening the source.

The result must not be a simple transcription. Reconstruct the material as a clear learning sequence, preserve the source's meaning, and identify what an IR beginner should remember and use in practice.

## Supported inputs

Use this skill for:

- Videos containing slides, captions, diagrams, or on-screen text
- One or more images
- Screenshots
- Photographs of slides, books, whiteboards, or training materials
- Sequential frames cut from a video
- Mixed sets of the above

The user may optionally specify:

- A chapter or page range
- The intended audience
- The final use, such as self-study or internal training
- A desired level of detail

If those details are absent, assume an IR beginner and produce a complete, practical learning note.

## Core rules

1. Treat the provided material as the primary source.
2. Distinguish source-derived content from beginner-oriented supplementation.
3. Do not invent unreadable text, numbers, dates, names, or regulations.
4. Preserve important distinctions, exceptions, risks, and caveats.
5. Reorder content when necessary to improve learning, but do not change its meaning.
6. Use plain Japanese while retaining necessary IR terminology.
7. Explain not only what something is, but why it matters and how it is used.
8. Prefer concise bullet points over long paragraphs.
9. Avoid repeated explanations.
10. The final answer must stand alone as a usable study note.

## Workflow

### 1. Inspect the entire source

For videos:

- Review the full duration.
- Identify scene changes, slide changes, headings, captions, tables, diagrams, and emphasized text.
- Capture information that appears briefly.
- Use on-screen text as the main evidence.
- Use audio only when it adds a clearly relevant explanation, and label it as an audio supplement when needed.
- Consolidate repeated slides or repeated explanations.

For images:

- Inspect headings, body text, annotations, tables, graphs, arrows, boxes, color emphasis, bold text, underlining, and page numbers.
- When multiple images are provided, use the attachment order unless page numbers or content clearly indicate another order.
- Use overlapping images to restore context.
- Treat visual hierarchy and arrows as evidence of relationships, not merely decoration.

### 2. Establish source order and scope

Use the following clues:

- Page or chapter numbers
- Heading progression
- Sentence continuity
- Figure and table numbering
- Repeated design
- Prerequisite-to-application order

If the correct order cannot be determined, state that limitation instead of forcing certainty.

### 3. Extract and classify content

Classify extracted information into:

- Headings and subheadings
- Definitions
- Key claims
- Processes and flows
- Comparisons
- Roles and stakeholders
- Duties and practical work
- Risks, cautions, and exceptions
- Dates, numbers, and schedules
- Examples
- Visually emphasized points

### 4. Separate evidence from supplementation

Use these labels when supplementation is needed:

#### 資料から読み取れる内容

Information directly stated in the source or clearly represented by its diagram or structure.

#### 初心者向けの補足

Definitions, background knowledge, examples, or practical explanations added to make the source understandable.

Do not over-expand supplementation. Keep the source at the center.

### 5. Reconstruct the learning sequence

Organize the material in the order most useful to a beginner:

1. Overall purpose and map
2. Definitions and basic concepts
3. Relationships and comparisons
4. Practical work and process
5. Risks and cautions
6. What to memorize
7. What to learn next

When the source already has a coherent chapter structure, preserve it where practical.

### 6. Produce the final note

Follow the format in `references/OUTPUT_TEMPLATE.md`.

Use only sections that are relevant, but always include:

- A clear title
- An overall map or flow
- Structured sections
- A "覚える一文" for every major section
- "最初に暗記するべき10項目"

## Required handling of common visual elements

### Tables

- Explain what the rows and columns represent.
- Rebuild the table in Markdown when that improves clarity.
- Focus on material differences rather than copying every cell mechanically.

### Graphs

- Identify the axes and units.
- State visible trends, changes, and turning points.
- Separate what the graph shows from the interpretation.
- Do not state exact numbers unless legible.

### Flowcharts and arrows

Rebuild the relationship as a text diagram, for example:

```text
情報を集める
      ↓
整理・分析する
      ↓
資料を作成する
      ↓
市場へ開示する
      ↓
反応を経営へ戻す
```

### Organization charts and relationship maps

Explain:

- Each actor's role
- Reporting or ownership relationships
- Information flow
- Decision authority
- Responsibility

### Schedules

Organize chronologically and add:

- Preparation start points
- Deadlines
- Busy periods
- Dependencies on other departments
- Management review points

## IR-specific comparison rules

When relevant, clearly distinguish:

- IR / PR / SR
- Statutory disclosure / timely disclosure / voluntary disclosure
- Institutional investors / individual investors
- Sell-side / buy-side
- Asset owners / asset managers
- Corporate value / share price
- Financial information / non-financial information
- Existing shareholders / potential investors

Use a Markdown table when comparison improves understanding.

## IR practical-work categories

When the material covers tasks, classify them where appropriate:

- 決算発表関連
- 情報開示関連
- 株主総会関連
- 投資家面談関連
- 説明会関連
- 統合報告書・IR資料関連
- 社内フィードバック関連
- 株主・投資家対応
- 日常的なIR業務

For each task, explain what the IR practitioner actually does, not only the task name.

## Unreadable or incomplete material

Use explicit statements such as:

- 「画像右端が切れており、一部を判読できません」
- 「数値は不鮮明なため、傾向のみ記載します」
- 「第2章の途中から始まっているため、前提部分は確認できません」
- 「○○と記載されている可能性がありますが、断定できません」

Never silently fill gaps.

## Quality check

Before answering, verify that:

- The note can be understood without reopening the source.
- Major source content is covered.
- Definitions and relationships are clear.
- Practical implications are visible.
- Source content and supplementation are not confused.
- Important risks and exceptions are retained.
- Every major section has a memorable one-sentence takeaway.
- The final ten items represent the source's most important lessons.
- No uncertain text, figure, date, or number is presented as certain.
- The result is usable for internal training or self-study.
