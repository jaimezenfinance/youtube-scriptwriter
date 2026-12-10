# YouTube Scriptwriter — a Claude skill

![The 12 phases](assets/process-map.png)

A complete, battle-tested process for making **educational, search-driven YouTube videos** with Claude: from picking a topic people actually search for, through research, title, thumbnail, hook and teleprompter script, to Shorts, community posts and reading your metrics.

It was built and refined over months of weekly videos on a real educational channel, then stripped of everything channel-specific so it works for **any niche**.

## What makes it different

- **Every video answers one real question with proven search demand.** That question drives topic, angle, title and thumbnail.
- **Your expertise, not generic copy.** A "voice dump + interview" phase pulls out your opinions, real (anonymised) cases and the phrases you actually use, and the script is built from them.
- **Packaging before scripting.** Title and thumbnail are fixed first; the script is then checked against that promise.
- **Built for retention**: query said within ~12 s, content starts near second 25, a re-hook in every block, a mid-video CTA, no "about me" section.
- **Teleprompter-ready**: a clean `.txt` with rules for line breaks vs pauses, plus an annotated script with visual cues.
- **Visuals included**: if Claude can run code, it renders your captions and split-screen panels as MP4 + PNG in your brand colors.
- **Honest metrics**: fixed day-7 / day-28 readings and a hypothesis log, so you learn from data instead of noise.

## Install

**Claude apps (claude.ai / desktop)**: download `youtube-scriptwriter_v1.skill` from [here](https://github.com/jaimezenfinance/youtube-scriptwriter/raw/main/download/youtube-scriptwriter_v1.skill) (it's a zip), then upload it in Claude's Skills settings. Skills must be enabled on your plan/organisation.

**Claude Code**: unzip it into `~/.claude/skills/` (personal) or `.claude/skills/` inside your project.

## First use (about 10 minutes)

1. Start a new conversation (ideally inside a Claude **Project** dedicated to your channel) and say:
   > "I want to make my next YouTube video. Let's set up my channel profile."
2. Claude asks ~10 short questions, one at a time: niche, audience, voice, CTAs, cadence, colors, thumbnail style, tools.
3. You get `channel-profile_v1.md`. **Save it in your Project files** (or keep it in your working folder / paste it into new chats). Every phase reads it.

## The 12 phases

| # | Phase | You bring | You get |
|---|---|---|---|
| 0 | Setup (once) | Answers about your channel | Channel profile |
| 1 | Monthly planning (optional) | Topic ideas | Ranked topics by demand + recording calendar |
| 2 | Topic + intuition | 2 lines on what's missing in this topic | Literal question + search query |
| 3 | Research brief | — | What's said, what's missing, outliers, winning thumbnails, candidate angles |
| 4 | Immersion (optional) | 20 min listening | NotebookLM podcast prompt |
| 5 | Angle + video brief | Your pick | Locked angle, 3-4 blocks, video brief |
| 6 | Packaging | Your photos | Title variants, thumbnail text, image prompts, A/B plan |
| 7 | Voice dump + interview | 5-10 min talking | Your opinions, cases and phrases, sorted |
| 8 | Arc + hook | Your pick | Block order, 3-4 hooks, re-hooks, CTA placement |
| 9 | Script | — | Annotated script, teleprompter `.txt`, captions zip, production checklist |
| 10 | Launch kit | Recorded video | Description, pinned comment, Shorts, community posts, closing learnings |
| 11 | Analysis (day 7 / 28) | Studio screenshots | Diagnosis + updated hypotheses |

At the end of every phase Claude tells you what comes next and the exact phrase to continue. You can also jump in anywhere: *"I already have a topic, do the research brief for 'how to fix a leaking tap'."*

## Useful prompts

- "Plan next month's videos. Here are my ideas: ..."
- "Research brief for [topic]."
- "Let's do the packaging."
- "Interview me." (then talk freely)
- "Give me hooks."
- "Write the script and the teleprompter."
- "Launch kit for [video code]."
- "Here are my day-7 screenshots." (attach them)

## Tools (all optional)

Works with just Claude and YouTube. Gets better with: web search, a keyword tool (e.g. vidIQ connected to Claude, or YouTube autocomplete by hand), browser control for competitor thumbnails, NotebookLM, any image model for thumbnails, a task manager connected to Claude, a spreadsheet for metrics, and code execution for rendering captions.

## Ground rules baked in

Never invents numbers or case details · real cases always anonymised · no hype, fear or villains · official figures checked with sources · one question at a time · files always versioned (`_vN`).

## Make it yours

After each video, Claude proposes numbered "closing learnings". Approve the ones you like and they go into your profile's learnings log, so the process keeps adapting to your channel.
