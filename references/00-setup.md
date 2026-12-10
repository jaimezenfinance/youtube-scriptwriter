# Phase 0 — Setup (first time only)

Goal: build the creator's `channel-profile.md`, the only place where channel-specific information lives. Every other phase reads it.

## How to run it

- Explain in 2 lines: "Before the first video I need to know your channel. I'll ask about 10 short questions, one at a time. You can answer 'skip' and fill it in later."
- Ask **one question per turn**, with options when they make sense. Accept voice notes and messy answers; you tidy them up.
- If the creator already has brand documents (positioning, audience, style guide), ask them to paste or attach them and only ask about what is missing.
- Never invent answers. Leave a field as `TBD` if the creator skips it, and mention it once at the end.

## Questions (in this order)

1. **Niche and expertise**: what do you teach, and what real experience do you have that others don't? (This is the source of "Proof" in every hook.)
2. **Audience**: who watches, what situation are they in, what do they already know and not know?
3. **Role**: you are the guide, the viewer is the hero. In one sentence, what do you help them achieve?
4. **Voice**: 3-5 adjectives for how you sound, plus things you never say or do (e.g. no hype, no swearing, no attacking competitors). Ask for one phrase they repeat often with clients or friends.
5. **Language and spelling**: language, regional variant, formal or informal "you".
6. **Calls to action**: what the viewer should do (a free resource, a call, a newsletter). Max 2-3 valid CTAs, with links if they exist. Which one goes mid-video (usually the free resource) and which at the close?
7. **Cadence**: publishing day, recording rhythm (one video at a time or batches), how far ahead scripts should be ready.
8. **Visual identity**: main color, dark color, accent color, background color, headline font. If they have none, offer 3 palette options for their niche and let them pick.
9. **Thumbnail style**: do they appear in thumbnails? Framing, clothing, expression, background. Things they never want (shock face, pointing, red arrows...).
10. **Tools**: which of these do they use? Keyword tool, task manager, spreadsheet for metrics, image model, video editor, NotebookLM, teleprompter app.
11. **Published videos**: link to the channel or a list of existing videos (to avoid cannibalisation and to link a series).

## Output

Fill `references/channel-profile-template.md` with the answers and deliver it as `channel-profile_v1.md`. Then tell the creator where to keep it:

- **Claude Projects**: add it to the project's files, so every conversation in that project reads it automatically.
- **Claude Code / desktop**: keep it in the folder where you work on videos.
- **Anywhere else**: paste it at the start of each new conversation.

Finish with the "What's next" block (see SKILL.md): next is Phase 1 (monthly planning) if they want to plan several videos, or Phase 2 if they already have one topic in mind.
