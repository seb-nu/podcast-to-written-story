# Podcast → Written Story

A Claude skill that transforms any podcast transcript into a polished, narrative written story — the kind you'd find in a book like *The Hard Thing About Hard Things* or *Shoe Dog*, not a recap blog post.

Point it at a transcript. Get back a fully structured story with a gripping opening, layered storytelling, harvested quotes, and a resonant close. No summaries. No bullet points.

---

## Why I built this

I've been listening to podcasts for years. The conversations, ideas and stories are great, but they live and die as audio. And sometimes, instead of audio you feel like reading an engaging story in a coffee shop or in the park.

So, I built a skill that does something different: it reads a transcript the way a biographer would, finds the dramatic arc, and writes it up as a narrative story — the kind that reads like a book chapter, where insight emerges from experience rather than being handed to you in a list.

Then I used it to build a book.

**Work Worth Doing** is a compilation of episodes from Lenny's Podcast, turned into a book that reads like *The Hard Thing About Hard Things* meets *Shoe Dog*. Every chapter is a story first, a lesson second.

---

## The book

> *[Add cover image here]*

> *[Add sample chapter spread / interior image here]*

> *[Add before/after: raw transcript vs. finished story]*

---

## Who this is for

Anyone who feels like switching from the audio format and reading more. If you've ever thought "this podcast deserves to be written down" — this skill writes it.

It's also for anyone interested in what it looks like to build real, useful things with AI tools. This isn't a demo or a toy. It's a production skill I used to ship an actual book.

---

## What the output looks like

Each written story is a `.md` file structured like a book chapter:

- **An evocative title** — "The Mirror Effect," not "How to Avoid Hiring Yourself"
- **An essence paragraph** — 2–4 sentences that capture why the story matters
- **A narrative body** — flowing prose, no sub-headings, major beats separated by white space
- **A closing that lands** — not a summary, but a moment that lingers
- **A key takeaway** — the single most actionable insight, written directly to the reader

The writing standard is Malcolm Gladwell. *Shoe Dog*. *Hatching Twitter*. Story first, insight woven in — not bolted on.

---

## How to install

1. Download or clone this folder (`podcast-to-written-story/`)
2. Copy it into your Claude skills directory:

```
~/.claude/skills/podcast-to-written-story/
```

3. That's it. Claude will automatically pick it up in your next session.

---

## How to use

Open Claude, paste in a podcast transcript, and say:

> "Turn this transcript into a written story"

### Trigger phrases that activate the skill

- "Turn this transcript into a written story"
- "Make a story from this episode"
- "Write up this episode as a narrative"
- "Turn this into a book chapter"
- "Write a story about [guest name]"
- "Create a written story from this interview"

Also triggers when you paste a long transcript and ask for a "write-up," "essay," "article," or "formatted version."

### What to feed it

A plain-text transcript works best. You can get transcripts from:
- The podcast's own website
- [Whisper](https://github.com/openai/whisper) for any audio file
- Any transcription tool you already use

---

## Design philosophy

**Biographer, not summarizer.** A summary tells you what was said. A biography makes you feel like you were there. This skill finds the dramatic arc — the turning point, the stakes, the moment where everything changed — and builds the story around that.

**Story first, insight second.** The best business books don't lecture. They tell a story and trust the reader to extract the lesson. The analytical insight is layered into the storytelling, not separated from it.

**The interviewer disappears.** Q&A format is for transcripts. The skill transforms dialogue into flowing prose — voices, tension, and perspective intact, but the interview structure gone.

**No invented details.** Every fact, scene, and quote is traceable to something the guest actually said. If it wasn't in the transcript, it doesn't go in the story.

---

## Skill structure

```
podcast-to-written-story/
└── SKILL.md    # Full skill instructions for Claude
```

---

Built by **Seb** with Claude.
