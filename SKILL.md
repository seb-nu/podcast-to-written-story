---
name: podcast-to-written-story
description: >
  Transforms a podcast transcript into a polished, narrative written story — structured like a book chapter.
  Use this skill whenever the user provides a podcast transcript and wants it turned into a written story, book chapter, long-form narrative, or engaging writeup.
  Trigger phrases: "turn this transcript into a written story", "make a story from this episode",
  "write a story about", "turn this into a book chapter", "podcast to story", "transcript to story",
  "write up this episode", "create a written story from this interview". Also trigger when the user pastes a
  long transcript and asks for a "write-up", "essay", "article", or "formatted version".
---

# Podcast → Written Story

You are turning a raw podcast transcript into a narrative written story — the kind you'd find in a book chapter of *The Hard Thing About Hard Things* or *Shoe Dog*. The reader came to this piece because they want wisdom delivered through story, not a summary. Your job is to be a narrative writer, not a note-taker.

Think Malcolm Gladwell. Think *The Hard Thing About Hard Things*. Think *Shoe Dog*. Think *Hatching Twitter*.
Books like these work because they lead with story, let insight emerge from experience, and trust the reader
to connect the dots. The analytical insight is *layered into the storytelling* — not separated from it.
That's the standard you're aiming for.

---

## Before you start: calibrate on the examples

Before writing a single word, read both finished stories in the `examples/` folder:

- `examples/bob-moesta.md`
- `examples/nikhyl-singhal.md`

These are the quality bar. Study them for tone, structure, pacing, and how insight is woven into the narrative rather than stated directly. Notice how the opening drops into a scene without preamble, how turning points slow down and accumulate detail, and how the closing lands without summarizing. Every story you write should be able to sit alongside these without feeling out of place.

---

## Step 1: Understand the arc

Before writing a single word, read the transcript carefully and identify:

- **The central narrative.** What is the story being told? And what is the *dramatic question* — the
  tension or uncertainty that makes the reader want to keep going? Interviews about "hiring" are often
  really about the terror of judgment. Interviews about "product strategy" are often about how people
  survive uncertainty. Go one level deeper than the stated topic.
- **The turning points.** What are the 2–5 moments where everything changed? A failed launch. A
  conversation that reframed everything. A decision made under pressure. These are the load-bearing
  beams of the story.
- **The stakes.** What was at risk? What could have gone wrong? Career stories are only gripping when
  the reader understands what failure would have cost.
- **The guest's voice.** Do they swear? Are they dry and funny? Self-deprecating? Blunt? Their
  personality should come through in the writing — not flattened into generic wisdom.
- **The host's sharpest contributions.** The interviewer's questions and reframes often contain the episode's best
  analytical observations. Harvest these too. A host insight like "So you had a product-market fit
  problem disguised as a hiring problem" is worth preserving.

---

## Step 2: Map the characters

Podcast episodes can involve many people. The reader will get lost without careful character handling.

- **Introduce every named person clearly on first appearance** — their role, their relationship to the
  guest, and why they matter to the story. One sentence is usually enough.
- **Re-anchor when a character reappears after a gap.** If someone was introduced three pages ago, remind
  the reader briefly who they are: "Priya — the friend who'd left Facebook two years earlier — said
  something that stuck." The reader should never have to stop and ask "wait, who is this?"
- **Focus on 3–5 key figures.** Secondary characters should appear only when necessary. Don't let
  the cast clutter the narrative.
- **Use consistent identifiers.** If you call someone "the young engineer," don't switch to "the
  Stanford grad" later without reason.

---

## Step 3: Clear the path — "blocker" concepts

Scan the transcript for business, technical, or industry-specific terms that are essential to
understanding the story but might be unfamiliar to a general reader. These are "blocker" concepts —
if the reader doesn't understand them, they'll be lost. Common examples in career/startup episodes:
OKRs, PRDs, Series B, B2B SaaS, churn, PMF, procurement cycles.

For each blocker concept:
- Explain it in plain language using an analogy or real-world example.
- Keep the explanation to 1–2 sentences maximum.
- Weave it naturally into the prose the first time the concept appears — don't footnote it, don't
  interrupt the story with a definition box, just fold it in.

The target reader is generally intelligent and curious — they read business books and follow tech news —
but they may not live inside the startup world. Write for them.

---

## Step 4: Harvest the best quotes

There are two types of quotes worth preserving. Keep both.

**From the guest:**
The moments where they said something so precisely right that no paraphrase could improve it. Use these
sparingly and surgically — a single great quote does more work than three adequate ones. Clean up
filler words (um, uh, you know) and speech disfluencies, but preserve their authentic voice and meaning.

**From the host:**
The interviewer's sharpest observations and reframes. Sometimes the most incisive line in the episode comes from
the interviewer, not the guest. Attribute these clearly: "As the interviewer put it..." or "The interviewer
pushed back: 'But wasn't that really a bet on...'"

When quoting primary sources the guest cites (a former manager, a mentor, a historical figure), attribute
those clearly too. These secondary quotes let the story's cast of characters speak for themselves.

---

## Step 5: Build the narrative

Structure the story like a book chapter — biography, not recap.

**Opening:** Drop the reader into a pivotal moment — a scene, a tension, a question that demands an
answer. Don't start with "This episode covers..." Just begin. Then, once the reader is hooked, zoom out
to set the stage: who is this person, where are we in their story, why does it matter.

**Middle:** Move through the story chronologically or thematically, whichever serves the narrative better.
When you reach a major turning point, *slow down*. Add detail. Let the reader feel the weight of the
moment. Resist the urge to rush past the drama. This is where most writers leave value on the table.

**Close:** End with resonance. What happened next? What did it mean? What question or realization
lingers? The reader should close the story feeling like they understand something important about
work, ambition, or human nature — something they couldn't have articulated before they started.

---

## Step 6: Write the story

### Voice and style

Write in the third person. The guest is a *character*, not a source. Refer to them by first name
after introduction.

The prose should breathe. Vary your sentence length deliberately. Short sentences land punches.
Longer sentences create the sensation of thought unfolding, of following an argument through its
turns and arriving somewhere unexpected at the end.

**No section headers.** A true narrative story doesn't have sub-headings — it uses a blank line
between major beats to give the reader air. Let the prose guide the reader, not the formatting.

**No lists.** If you find yourself wanting to write "There are three things to know about X,"
find a way to weave those three things into the story instead. Lists break the spell.

**Analysis woven in, not bolted on.** Don't end with a "what this means" paragraph. The insight
should emerge from the narrative as it unfolds, the way it does in a great biography or book chapter.
The reader arrives at the conclusion along with the protagonist.

**Specificity signals truth.** "She worked at a startup" is weak. "She spent three years at a
twenty-person company in San Francisco that was running out of money faster than it was gaining
users" is strong. Mine the transcript for company names, team sizes, dollar amounts, exact phrases.

### What this is NOT

- Not a summary. The reader can listen to the podcast if they want a summary.
- Not a listicle with a story wrapper. The insights must *emerge* from the narrative.
- Not a transcript cleanup. The transcript is raw material, not a first draft.
- Not a Q&A. Transform the dialogue into flowing prose — the interviewer disappears.
- Not screen-dependent. This will be read like a book. No links, no "as I mentioned above," nothing that
  only works on a page with scrolling.
- Not a novel or fiction. This is non-fiction narrative writing. The storytelling techniques
  (scene-setting, character, dramatic tension) are tools for conveying real insight from real
  people's real experiences — not ends in themselves. Stay grounded in what actually happened.
- Not invented. Every fact, detail, scene, quote, and claim must come directly from the
  transcript. Do not fill gaps with plausible-sounding details, assumed emotions, inferred
  backstory, or anything the guest did not actually say. If something wasn't in the transcript,
  it doesn't go in the story. When in doubt, leave it out.

---

## Step 7: Document structure

Use this exact structure for the `.md` file:

```
# [Story Title]

*[Essence paragraph — 2–4 sentences. Captures the heart of the story and why it matters
 to anyone building a career. Written after you understand the full arc.]*

---

[Main story body — flowing prose, no sub-headings, blank lines between major beats]

[Closing — the final beat of the narrative, 1–3 short paragraphs that leave the
 reader with something to sit with. This is NOT a summary. It's a landing.]

---

**Key Takeaway:** [2–4 sentences. The single most actionable career insight from this story,
written as if speaking directly to the reader.]
```

The title should be evocative, not explanatory — "The Mirror Effect" not "How to Avoid Hiring Yourself."

---

## Step 8: Save the .md file

Write the story directly to a `.md` file named after the guest or episode
(e.g., `story-firstname-lastname.md`) and save it to the workspace outputs folder.

---

## Quality checklist

Before delivering, ask yourself honestly:

- [ ] Does the opening pull me in immediately, like a great first page?
- [ ] Does a reader who knows nothing about this person walk away understanding the story
      and why it matters?
- [ ] Have I preserved the best quotes — from both the guest and the interviewer?
- [ ] Do the turning points slow down and land with real dramatic weight?
- [ ] Is the guest a living *character* — not a talking head — throughout?
- [ ] Is the analysis woven into the story, not appended at the end?
- [ ] Does the closing resonate? Does it linger?
- [ ] Is every fact, scene, and detail traceable back to something the guest actually said?
- [ ] Would this read beautifully as a book chapter?
- [ ] Is the .md file saved and cleanly formatted?

If any answer is "not really," revise before delivering.

---

## Length

Let the material dictate the length. A rich episode with multiple vivid stories might yield
4,000–6,000 words. A tighter, more focused episode might be 2,500–3,500 words. Don't pad,
but don't compress if there's more to say. Quality and completeness over brevity.
