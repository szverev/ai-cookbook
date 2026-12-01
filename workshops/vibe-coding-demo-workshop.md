# Vibe-coding workshop: from a pitch to a live MVP and a demo video in one session

A format we run for founders and teams: someone brings a pitch, and in front of the room it becomes a deployed MVP and a demo video. Three prompts, one pinned stack, and two human steps.

## The pipeline

```
Pitch
  │
ChatGPT: pitch to a fixed-shape spec
  │
Claude: build the spec, make it deploy-ready, push to GitHub
  │
Presenter connects Vercel and Railway from their dashboards, live
  │
Claude: build the demo video (HTML reel), only once front and back are synced
  │
Presenter: picks music, final edit in CapCut
```

## Pin the stack

- Frontend: React + Vite + TypeScript, deployed on Vercel.
- Backend: Express + Prisma + PostgreSQL, deployed on Railway.

It is chosen for being the easiest, not the most impressive. Pinning it removes a decision from the live build.

Deploying is a dashboard connect, not a CLI step. The agent stops at "pushed to GitHub, deploy-ready, env vars listed in the README", and the presenter connects the repo in Vercel and Railway in front of the room. It is more visual for an audience than a terminal.

## Cap depth, not breadth

Our first version capped scope at "exactly one feature" to make sure the build finished in time. That was the wrong lever. Build every feature the pitch needs, but each one shallow: no edge cases, no validation beyond the obvious, no polish, no auth or payments (stub them). Thirteen shallow modules finish in an hour; one feature built to production depth may not.

## The three prompts

The first two interlock (the spec's shape is the build prompt's input). The third stays separate on purpose: the video only starts once front and back are confirmed working together, and that seam is a real checkpoint.

### 1. ChatGPT: pitch to spec

```text
Turn this pitch into a build spec:
- Build every feature the pitch needs, but SHALLOW (no edge cases, no validation, no polish)
- No auth, no payments: stub them if the pitch requires them
- Stack: React+Vite+TS front, Express+Prisma+Postgres back

Output: features, data model, endpoints, screens, click-by-click demo script.

PITCH: {{PITCH}}
```

### 2. Claude: spec to a built, deploy-ready app

```text
Build this spec exactly, no extra features.
React+Vite+TS front, Express+Prisma+Postgres back.

Make it deploy-ready: correct build scripts, env vars listed in the README.

Push to GitHub. Stop there: I will connect Vercel and Railway myself.

SPEC: {{SPEC}}
```

### 3. Claude: the demo video (only after front and back are synced)

```text
Front and back are live and synced.

Build a demo: static HTML frames matching the real app, realistic mock data, 1920x1080.

Subtitles only, no voiceover. Scene by scene, 30 to 60 seconds total.

End with a music mood and BPM suggestion.
```

The HTML conventions for that third step are in [product demo videos from HTML mockups](../video/product-demo-videos-from-html-mockups.md).

## When the pitch says "no backend"

Some pitches (an investor-facing prototype, for example) explicitly ask for mock data and local storage only. Then build it all in the frontend and say so. The stack pin exists to remove a decision, not to override what the pitch asks for.

---

From how we work at [Trood](https://trood.com).
