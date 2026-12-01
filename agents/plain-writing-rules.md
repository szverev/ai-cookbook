# Plain writing rules for AI-written copy

Readers now spot AI-written text in a line or two, and stop trusting it. Most of the tells are mechanical, so an agent can avoid them if you tell it exactly what they are. These are the rules we give every agent that writes anything we publish: posts, captions, landing copy, emails, docs.

Paste the block into your CLAUDE.md, a system prompt, or a writing skill.

```markdown
# Writing rules

## Never
- Em dashes (—), anywhere: copy, docs, code comments, commit messages. Use a comma, a colon or a full stop.
- Bold for emphasis in prose. Structure with headings and lists instead.
- Hard-wrapped paragraphs in anything that will be pasted into a CMS, forum or email. One paragraph is one line.
- Hype and filler vocabulary: unlock, leverage, empower, elevate, harness, embrace, seamless, game-changer, supercharge, delve, landscape, journey, "in today's fast-paced world".
- Set-up phrases: "here's the thing", "here's the truth", "let me explain", "what if I told you", "let's be real", "the best part?".
- Punchline after punchline: a strong idea broken into many tiny sentences or one-line paragraphs. Join them into one sentence.
- Closing questions as engagement bait ("Agree?", "Which of these would help you most?"). End on where to go next, or just end.
- Lists of "5 lessons" and a moral added because posts are supposed to have one.
- Fake vulnerability and exaggerated certainty.
- Invented anecdotes, numbers, customers or quotes. If a fact is missing, ask for it or leave a [placeholder].

## Do
- Write the way a person thinks out loud: longer sentences are fine when the thought is long.
- Say the result, not the feature list.
- State uncertainty when it is real ("I used to think X, now I think Y").
- Keep the brand voice consistent: decide "we" or "I" per account and stick to it.
- Reuse lines that already exist (the site, earlier posts, the founder's own words) before inventing a new slogan.
- Add a call to action only when it genuinely helps the reader.
```

## Make it mechanical where you can

Rules in a prompt drift. A check in the repo does not:

```bash
# fail the build if an em dash slipped into copy
if grep -rn "—" src/ content/ ; then echo "em dash found"; exit 1; fi
```

When we first added this check to our site, it found 150 em dashes across 40 files that every reviewer had missed.

## A note on "sound human" checklists

Many humanising prompts tell the model to write in fragments, three short sentences in a row, lowercase openers. Applied as a checklist, that produces copy that passes every surface test and still reads machine-made. Keep the vocabulary bans; drop the forced rhythm.

---

From how we work at [Trood](https://trood.com).
