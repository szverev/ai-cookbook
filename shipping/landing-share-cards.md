# Landing pages that unfurl properly

A landing page is shared before it is visited. The first thing most people see is the preview in Telegram, WhatsApp, Slack or LinkedIn, not your hero. When we checked our own frontends, half of them unfurled as a bare title. This is the checklist we now give every AI agent that builds or changes a landing.

## The tags every landing ships

```html
<link rel="canonical" href="https://<host>/" />

<meta property="og:type" content="website" />
<meta property="og:site_name" content="..." />
<meta property="og:url" content="https://<host>/" />
<meta property="og:title" content="..." />
<meta property="og:description" content="..." />
<meta property="og:image" content="https://<host>/og.png" />
<meta property="og:image:type" content="image/png" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:image:alt" content="..." />

<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="..." />
<meta name="twitter:description" content="..." />
<meta name="twitter:image" content="https://<host>/og.png" />
```

Four things that go wrong most often:

- `og:image` must be an absolute URL. A relative path works in a browser and fails for most crawlers.
- `canonical` names your custom domain. Hosts like Vercel also answer on preview domains, and without it a crawler may index the preview.
- Never point `og:image` at a file that does not exist yet. A broken image renders worse than no tag.
- An SPA rewrite can swallow the image. A catch-all rewrite to `index.html` serves HTML at `/og.png`, so the crawler gets a page where it expected a picture. Exclude the image (and your API) from the rewrite, or drop the rewrite if the site has no client-side router.

## Make the image from HTML

Generate `og.png` (exactly 1200x630) by rendering an HTML card in a real headless browser, and keep the source in the repo:

```
og-image/
  card.html    same fonts, colors and copy as the live hero
  render.mjs   screenshots card.html to public/og.png
  README.md    how to regenerate
```

Because the card uses the hero's copy, the two cannot drift apart the way a designed-once PNG does. Make the render script refuse to write the file unless your brand font reports as loaded: a fallback font still renders, just wrong, and nobody notices until the link is out.

## If there is a form, the lead has to arrive

We send form submissions to a Telegram chat. The failure we actually had in production: the chat id was unset, so every notification was silently discarded while the form kept saying "thank you".

- If a database row is written anyway, the notification is a convenience: fire and forget, never fail the visitor's request because a chat message failed.
- If the notification is the only delivery (a static page with no store), await it and return an honest error (503 when unconfigured, 502 when sending failed). Never answer 200 when nothing was delivered.
- A landing is not launched until a test submission has arrived in the chat.

## Readable by AI assistants, not only Google

ChatGPT, Claude and Perplexity now read your landing as often as search engines do, and most of their crawlers do not run JavaScript.

- Put the copy in the served HTML. Prerender public pages; `curl` the URL and check the text is there.
- In robots.txt, add the AI crawlers (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Google-Extended, Applebot-Extended, CCBot) as extra `User-agent:` lines on the `*` group, not as their own group: a named group replaces `*` for that bot and drops its disallows.
- Add `/llms.txt` (see llmstxt.org), generated from the same data as the page.
- Offer a Markdown version of content pages at `<path>.md`, linked with `<link rel="alternate" type="text/markdown">`. Our home page is about 36K tokens as HTML and under 1K as Markdown.
- Do not expose endless crawlable filter URLs (`/?tags=a,b,c`) on a server-rendered page. Crawlers walking the filter chips on one of our sites once used up our whole hosting CPU quota. Use `rel="nofollow"`, a robots disallow, or filter in the browser.

## When the tags are right and the preview is still wrong

Every messenger caches previews per URL and keeps showing what it saw first.

- WhatsApp uses Meta's crawler and cache. Refresh it in the Facebook Sharing Debugger (developers.facebook.com/tools/debug, Scrape Again). Nothing inside WhatsApp will.
- Telegram: send the link to @WebpageBot.
- Slack expires on its own, usually within half an hour.
- LinkedIn: Post Inspector.

Before blaming the cache, check what the crawler actually receives:

```bash
curl -sA "facebookexternalhit/1.1" https://example.com/ | grep -o 'og:[a-z:]*" content="[^"]*"'
```

Then check the image returns 200 to the same user agent and the redirect chain is short.

## Checklist before it goes live

- [ ] Real 1200x630 `og:image`, absolute URL, with type, width, height and alt
- [ ] Full OG and Twitter set, `canonical` on the custom domain
- [ ] Image reachable, not swallowed by a rewrite
- [ ] `og-image/card.html` in the repo, brand font verified as loaded
- [ ] Form: a test submission actually arrived
- [ ] Copy present in the HTML without JavaScript
- [ ] robots.txt names the AI crawlers on the `*` group, `/llms.txt` exists
- [ ] `/robots.txt` and `/sitemap.xml` return their own content, not the app
- [ ] Pasted into Telegram and WhatsApp once, and the preview looked right

---

From how we work at [Trood](https://trood.com).
