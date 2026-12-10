# Phases 2-4 — Topic + intuition, research brief, immersion

## Before Phase 2 (every new video)

1. **Task manager** (if the creator uses one): create the video's task with the phases of this skill as subtasks. Chosen titles always go in the **main task**, never in a subtask.
2. **Keyword tool credits**: check them and spend first on the decisive searches.
3. **Cannibalisation**: check the topic against published videos (profile table). If it overlaps, retitle the old video and pick another topic.
4. **Topic by the numbers**: whenever a topic must be picked or changed, show the comparison table (volume, competition, autocomplete) before proposing. **The calendar query is not sacred**: compare close variants before locking it. A broader phrasing often has several times more demand.

## Phase 2 — Topic + creator's intuition

Before looking at any competitor, ask the creator for **two lines**: what they think is missing or explained badly about this topic, from what they see in their real work. Save them verbatim. Research is there to test that intuition, not to replace it.

If the creator has no intuition yet, go on without it and say so.

Write down:
- **Literal question** the video answers.
- **Search query** with proven demand.

## Phase 3 — Research brief (Claude prepares it)

### Sources

- **Default: web search + fetch** (free). Find the top-ranking videos and articles in the audience's language and country.
- **Keyword tool** when the topic is competitive or the creator asks:
  - Outliers for the topic keyword (videos performing far above their own channel's average). An outlier shows that **the angle worked**, not only the topic. Some tools only look back a few months; if nothing useful comes back, use a YouTube search + transcript of the most-viewed video.
  - YouTube search for the exact query to see what dominates.
  - Transcripts of 2-3 of those videos.
- For regulated topics (law, health, money, safety) always add **at least one official source** and check its date is after the current rule. Contradictions between sources are settled against the primary text. If one affects something the creator already published, warn them.
- Prefer sources from the audience's country when rules differ by country.

### Competitor thumbnails (part of the brief)

Do this yourself first: search the exact query (title, channel, views of the top ~20) and look at the thumbnails with browser control if available. Only if that fails after 2-3 tries, summarise the title pattern and ask the creator for **one** screenshot of the results page. Never ask for the screenshot before trying.

### Brief format (5-minute read)

```
RESEARCH BRIEF — [topic] — [video code]

Creator's intuition (Phase 2): [verbatim]
Question: [literal question] · Query: [search query]

What dominates the search: titles/promises that repeat in the top results (so we don't repeat the promise, even if we use the keyword).

What's already said (4-5 points): what everyone repeats. The viewer has probably heard it → not the centre of the video.

What's missing (3-5 points): what nobody covers, what is explained badly or oversimplified, and what the viewer feels at this moment.

Outliers (if a keyword tool was used): title · channel · why you think the angle worked.

Winning thumbnails: subject, number of words, object, numbers or steps shown, colors, contrast.

Candidate angles (2-3): each revealing, not polemical, filtered by the profile's voice. Say whether it matches or contradicts the creator's intuition.

Figures to verify ⚠️: numbers or requirements from the sources, each with its source.

Sources for NotebookLM: in a code block, one full URL per line (videos + articles + official source). No short links.
```

Rules:
- Never present as fact something only one secondary source says. Numbers carry a source.
- "What's missing" is a blind spot, not a conspiracy ("what they don't want you to know").
- The brief informs, it doesn't decide: the creator can discard every candidate because their experience gives a better one.

➡️ Next: Phase 4 (optional podcast) or straight to Phase 5.

## Phase 4 — Immersion (optional, the creator does it)

The creator builds a NotebookLM notebook with the brief's URLs and generates an audio overview to listen to in dead time (gym, car) and soak up the topic before locking their angle. Recommended settings: **Deep dive**, **Default** length (the short one usually drops part 3, the most useful one). Give them this customisation prompt, filled in:

```
Language: [language of the audience].
Topic: [VIDEO TOPIC] [add the phases or steps if the video has them], for [AUDIENCE FROM PROFILE].
Structure the conversation in three parts:
1. What every source says: the points that repeat and the viewer has probably heard.
2. What nobody says or oversimplifies: missing nuance, common errors in how it's explained, and what the viewer feels at this moment.
3. Reasonable alternative or contrary positions, without alarmism, and what each would mean for the viewer.
Calm, analytical tone. No urgency, no villains. Focus on what someone needs to understand before making this decision.
```

**Rule**: the podcast is for immersion, not a data source. Any number the creator heard there is verified against the brief or an official source.

When they come back, ask one question with options: confirmed my intuition / changed my angle / showed me something new / nothing special. Then go to Phase 5.
