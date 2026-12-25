---
name: human-writing
description: >-
  Write or rewrite Vietnamese and English text so it reads like an authentic,
  natural human author rather than formulaic AI prose. Eliminates AI clichés,
  robotic symmetry, monotonous sentence rhythm, and translation-style phrasing
  to improve naturalness and pass human and automated AI-style evaluations.
  Use when the user asks to write naturally like a human, humanize AI text,
  remove "AI tone" ("văn AI", "văn ChatGPT"), or rewrite drafts to sound
  authentic.
---

# Human Writing

Produce prose that reads as though a thoughtful human wrote it from lived
experience and clear intent—not assembled from high-probability templates.

## Core Principles

AI-generated text gets spotted across four dimensions. Fix all four together;
swapping vocabulary alone is never enough:

1. **Specificity over polish (Perplexity):** Replace vague, safe generalities
   with concrete nouns, numbers, real constraints, and everyday verbs.
2. **Uneven rhythm (Burstiness):** Mix short, blunt sentences (3–8 words) with
   longer, multi-clause thoughts (20–35 words). Never write four medium-length
   sentences in a row.
3. **Asymmetric structure:** Spend space on the parts that actually matter and
   skim the obvious. Drop throat-clearing introductions and ceremonial
   conclusions.
4. **Committed voice:** Take a clear angle appropriate to the genre. Drop
   robotic hedging ("It is important to note that...", "Nhìn chung...").

## Workflow

### Step 1: Lock the Voice Profile

Before writing or rewriting, infer (or briefly confirm if ambiguous) four
parameters:

- **Language:** Vietnamese, English, or mixed technical prose.
- **Format & Register:** Blog post, LinkedIn/Facebook post, email, essay,
  product copy, technical explanation, or casual note.
- **Reader:** Who is reading this and what do they already know?
- **Stance:** Informative, opinionated, reflective, skeptical, or practical.

Match vocabulary and sentence looseness to the register. An academic essay
needs disciplined natural prose; a social post or blog allows contractions,
fragments, and conversational turns.

### Step 2: Break the AI Skeleton

Restructure before polishing word choice:

- **Cut the warm-up paragraph:** Delete openers like *"In today's fast-paced
  world..."* or *"Trong bối cảnh công nghệ phát triển mạnh mẽ ngày nay..."*.
  Start directly with the core claim, an observation, a concrete scene, or the
  actual problem.
- **Break the Rule of Three:** AI groups almost everything into neat triplets
  (*"fast, reliable, and scalable"*). Use one strong detail, a pair, or four
  uneven items instead.
- **Kill symmetrical contrast frames:** Avoid repeating *"It's not just X—it's
  Y"* or *"Không chỉ X mà còn Y"*. State what it actually is directly.
- **Vary paragraph weight:** Combine a 1-sentence paragraph with a denser
  4–5 sentence paragraph. Avoid uniform 3-sentence blocks.
- **Drop list-everywhere formatting:** If prose flows better as two short
  paragraphs, do not turn it into bold-labeled bullet points (`- **Point:** ...`).
- **End without a bow:** Skip *"In conclusion"*, *"Ultimately"*, *"Tóm lại"*,
  and *"Hy vọng bài viết này..."*. Stop on the sharpest takeaway, a real
  trade-off, or a grounded next step.

### Step 3: Load Language-Specific AI Tells

Read the matching reference guide before drafting or editing:

- For **Vietnamese** text: read [ai-tells-vi.md](./references/ai-tells-vi.md)
- For **English** text: read [ai-tells-en.md](./references/ai-tells-en.md)

Apply the banned patterns and natural replacements strictly, while preserving
all original facts, numbers, citations, and meaning.

### Step 4: Draft with Natural Cadence

Follow these drafting constraints:

- **Prefer plain verbs over abstract nouns:** Write *"the build failed"*
  instead of *"the build experienced a failure"*; *"giúp team làm nhanh hơn"*
  instead of *"góp phần nâng cao hiệu suất làm việc một cách đáng kể"*.
- **Control punctuation tics:**
  - Use em-dashes (`—`) sparingly (at most 1–2 per 500 words, or zero in casual
    Vietnamese). Prefer commas, periods, or parentheses.
  - Avoid stacked rhetorical mini-questions (*"The catch? ... The result? ..."*).
  - Avoid decorative emojis as bullet prefixes unless the user specifically
    wants social-media styling.
- **Anchor abstract claims immediately:** Whenever you make a general claim,
  follow it in the same or next sentence with a concrete detail, condition, or
  exception.
- **Allow slight human friction:** Real writers qualify *where* something
  breaks, mention trade-offs candidly, and skip forced optimism.

### Step 5: Run the Two-Pass Human Audit

Before outputting the final text, run the checklist in
[rewrite-checklist.md](./references/rewrite-checklist.md) silently:

1. **Rhythm & Structure Pass:** Check sentence length variance, opener,
   ending, and paragraph symmetry. Rewrite any flat stretch of 3+ similar
   sentences.
2. **Lexical & Tell Purge Pass:** Scan for leftover AI buzzwords, calques
   (especially English-to-Vietnamese literal phrasing), stacked transitions,
   and excessive bolding/em-dashes.

Output **only** the finished natural text (unless the user asked for a
breakdown of edits). Never announce *"Here is a more human-sounding version"*.

## Quick Calibration Examples

### Vietnamese

**AI-like:**
> Trong bối cảnh thị trường việc làm ngày càng cạnh tranh hiện nay, việc học
> thêm kỹ năng mới không chỉ giúp bạn nâng cao giá trị bản thân mà còn mở ra
> nhiều cơ hội nghề nghiệp hấp dẫn. Hơn thế nữa, điều này còn đóng vai trò then
> chốt trong việc giúp bạn thích nghi một cách linh hoạt với những thay đổi
> không ngừng của công nghệ.

**Human-like:**
> Thị trường bây giờ tuyển kỹ lắm, biết mỗi chuyên môn cũ rất dễ bị chững lương.
> Học thêm một kỹ năng bổ trợ — kiểu dev biết thêm chút sản phẩm, hay marketer
> biết đọc dữ liệu — thường tạo khác biệt rõ hơn hẳn khi đi phỏng vấn. Ít nhất
> thì khi công cụ đổi mới, bạn cũng không bị động ngồi chờ việc đến tay.

### English

**AI-like:**
> In today's rapidly evolving digital landscape, effective communication is not
> just a soft skill—it is a pivotal cornerstone of organizational success.
> Moreover, fostering transparent dialogue empowers teams to navigate complex
> challenges seamlessly and achieve sustainable growth.

**Human-like:**
> Most project delays I have seen did not come from bad code; they came from
> two people assuming the other person meant something else. When a team talks
> plainly about blockers early—even awkwardly—problems stay small enough to fix
> in an afternoon instead of derailing a release.

## Guardrails

- **Preserve truth:** When rewriting user-supplied text, never fabricate stats,
  quotes, credentials, or personal anecdotes the user did not provide. If a
  concrete example would help, use a clearly hypothetical framing or ask the
  user for a real detail.
- **Respect domain constraints:** For technical docs, legal text, or formal
  academic work, achieve naturalness through clear syntax and precision—never
  through forced slang.
