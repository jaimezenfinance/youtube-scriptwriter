# Phase 6 — Packaging: title and thumbnail

Goal: **maximise clicks without empty clickbait**. If the title promises something, the video delivers it. The title chosen here is the promise the script must keep.

Numbers always in digits, in titles, thumbnails, descriptions and posts.

## Step 0 — Read recent metrics

Check the last videos' CTR and notes (metrics log in the profile). On a small channel (tens of views per video), CTR and retention are not reliable: any pattern is a **hypothesis under observation**, never a rule. Don't present any variant as "the one that will perform best" based on that data.

## Title formula

**Validated query + ":" + a concrete benefit or risk.**
Example: "Used car inspection: the 5 checks sellers hope you skip".

- The benefit or risk has no alarmism, no villain and no shortcut promises.
- **Impact or curiosity phrases** ("Don't sign anything until you check this") never go in the title: they go in the thumbnail text or a Short's hook.
- **The exact query stays untouched** at the start; variants add the "who" or the benefit after it. Watch the mobile cut around ~55 characters.
- **Different promise**: you can reuse the keyword of the titles that dominate the search (research brief), never their promise. The promise comes from the locked angle.
- Max 60-70 characters, no shouting caps, no emojis. Mark "verify before publishing" if a claim depends on figures that change.

### The WHAT + WHO filter (apply to every variant)

A title works when it names the concrete **WHAT** (the fact, mechanism, document or number) and the **WHO** (explicit or situational). Without one of them it competes against the whole niche.

- Vague WHAT → bad: "what you need to know", "tips", "secrets", the bare topic.
- Concrete WHAT → good: names the real mechanism, document or number.
- Explicit WHO: names the segment ("freelancers", "beginners", "couples").
- Situational WHO: describes the situation ("if you have debt", "before you sign", "first time").
- **Front-loading**: WHAT and WHO in the first ~40 characters.

### Variants

Offer up to 6, labelled: **Curiosity · Urgency (only a real, recent change) · Clarity · Concrete number · Question · Human angle** (enters through the viewer's life moment or emotion, not the definition; skip it if the topic doesn't allow it naturally). All must start with the query and pass WHAT + WHO.

If a variant borrows a format from another channel or niche, add one line on *why* that format got clicks there and whether the same reason applies to this audience.

If a title-scoring tool is available, score all variants in one go and show the score next to each. It's a tie-breaker, not a verdict. If one is clearly below the rest, rewrite it once and rescore.

Remind the creator that YouTube Studio's **Test & Compare** can test up to 3 titles instead of settling everything in theory.

## Thumbnail

### Information gap

The gap between what the viewer already knows (thumbnail + title) and what they want to know. If the thumbnail text only repeats the title, the gap is minimal. Between image + title + text, three jobs must be done: grab attention, appeal to an interest, spark curiosity.

**Search videos are the exception**: someone who searched a query wants to confirm at a glance that they found the answer. That's why search videos test a gap version against a literal one (see A/B below).

### Guided process (one step per turn, numbered options in the message)

0. **Competitor pattern**: use the "Winning thumbnails" section of the research brief. Other channels' thumbnails are a pattern, never a template, and are never passed to the image model as a reference.
1. **Thumbnail text first**: target 3-4 words, with the key document, object or number. Each proposal explains what the title leaves uncovered and where that phrase will appear in the script. If the title is a question, the text is not another question. Once chosen, the script says it word for word.
2. **3 object concepts**, one or two sentences each, with your vote and why. The object suggests, the text explains. It works best when the creator's gesture performs the action of the text.
3. Creator picks one → full prompt in English for their image model, using the profile's thumbnail style, in a code block.
4. Creator shares the result → **honest review** (what works, what fails, thinking at mobile size) and, if needed, an edit prompt with one single change.

### Object rules

- No ticks and crosses: they turn tension into a recipe.
- At most one written word on the object, only if essential.
- Double contrast: the object must stand out against the creator's clothing and against the background. Ask for an outline or shadow if the shape gets lost.
- The headline and the object never touch: always ask for empty background between them.
- Reuse the object inside the video as a recurring graphic, so thumbnail and video read as the same piece.

### Prompt template (fill the brackets from the profile)

```
Create a photorealistic YouTube thumbnail, 16:9, 1920x1080, editorial portrait photography. Generate 5 variations keeping the same composition, subject, text and colors, varying only small details of pose, hands and lighting.

SUBJECT ([SIDE] of the frame, framed from mid-chest up, both arms inside the frame): The person from the reference photos, identical face and features. Shot like an 85mm portrait at about 2 m, natural proportions. Wearing [CLOTHING]. Expression: [EXPRESSION FROM PROFILE]. Direct eye contact, calm and trustworthy.

CONTEXT OBJECT ([POSITION], closer to the camera than the face so it reads large, clear at small sizes): [OBJECT: what it is, size, exact colors, any single word on it]. [GESTURE: what the hands do]. Calm, deliberate gesture.

BACKGROUND: [BACKGROUND FROM PROFILE].

HEADLINE ([POSITION], no box behind it): The exact text "[LINE 1] [LINE 2]" in [FONT], all caps, two lines: "[LINE 1]" in [COLOR] and "[LINE 2]" in [ACCENT COLOR], same size, flat colors, soft dark drop shadow. Very large, readable on a phone. It must not touch the object, hands or arms. Spell every word exactly as written.

LIGHTING AND STYLE: Soft, even frontal light on the face, crisp focus on eyes and object, balanced contrast and saturation, no HDR look.

AVOID: caricature, exaggerated features, wide-angle distortion, plastic skin, shocked expression, open mouth, pointing fingers, tick or cross marks, metallic or gradient text, 3D or bevelled letters, arms cut off by the frame, deformed hands, extra people, logos, watermarks, text overlapping the subject or object, [OBJECT-SPECIFIC ERRORS].
```

### Edit template

```
Edit this image. Keep absolutely everything identical: face, expression, hair, clothing, hands, object, background, lighting, and the headline with its exact font, size, position, colors and shadow.

Change only this: [ONE change, described precisely].
```

Usage: edits for small tweaks, a new image for pose or object changes; one change per edit; if something resists twice, move the other element or finish in a design tool. Check that numbers and text come out complete and in order. If the face looks off, use a real frame from the recording as the face reference.

## A/B testing (search videos)

- **Separate tests**: never title and thumbnail at the same time. First the title test with one thumbnail; once there is a winner, the thumbnail test.
- **Fixed title** in the thumbnail test: the one that works with every version (no thumbnail repeats its promise).
- **2 versions**:
  - **Brand version**: the profile's fixed thumbnail style.
  - **Competitor version**: imitates the look that wins in that search (composition, colors, typography, pose), even if it leaves the brand style. The "never" list of the profile still applies. Describe background, layout and typography in detail; the creator only uploads their own photos, never the competitor's thumbnail.

## Retitling published videos

Only videos with impressions and low CTR, not the whole catalogue. Two at a time with Test & Compare: first the title (new vs current), then the thumbnail.

Save the chosen title and thumbnail text right away (SKILL.md, "Saving deliverables").

➡️ Next: Phase 7 — voice dump + interview. The creator needs 5-10 minutes to talk freely.
