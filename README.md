# Content Repurposer

An n8n + Claude agent that turns one finished piece of work into a LinkedIn post, a five-slide
carousel, and a 30-second video script — then **checks its own output against the brand voice
rules in code** and refuses to hand over anything that fails.

The voice check is the point. Everything else is a wrapper around it.

---

## Why a code-level voice check

You can put "never write 'unlock' or '10x'" in a prompt. The model will comply, mostly, for a
while, and then one day it won't — and you won't notice, because you're skimming. A banned-word
list in a prompt is a request. The same list in code is a gate.

So the prompt asks, and then the parser checks:

- **Banned vocabulary** — grind, crush it, 10x, hustle, guru, unlock, game-changer, supercharge,
  elevate, seamless, robust, cutting-edge, revolutionise, empower, delve, dive in, "reach out",
  "circle back", "touch base", "in today's fast-paced", "passionate about", "ever wondered"
- **Structure** — a LinkedIn post must not end on a question, must land between 90 and 230 words,
  and the carousel must have exactly five slides

Anything flagged routes to *Flag for Rewrite* instead of *Send Drafts*. The draft is still saved
either way — you may disagree with the gate, and the gate shouldn't destroy work.

---

## Measured, not estimated

Two live executions. Full data in [`evidence/runs.json`](evidence/runs.json).

| Run | Input | Time | Result |
|---|---|---|---|
| 32 | A real build note about the review-reply agent | 6.91s | Voice check **passed** → drafts sent |
| 33 | A source deliberately written in hustle language | 7.25s | **Flagged**: `10x, unlock, linkedin length 57 words` |

**Average 7.08 seconds** for three formats.

Run 32's LinkedIn draft, verbatim and unedited:

> Built an n8n + Claude agent that reads customer reviews and refuses to post most of them.
>
> It classifies sentiment, decides what needs human eyes, drafts replies. Three live runs averaged
> 3.48 seconds. A 5-star got queued for one-tap approval. A 2-star alleging food poisoning went
> straight to escalation. A 1-star about a child's rash? The model declined to draft anything at
> all—then explained why in the output instead of leaving a blank.
>
> The refusal rules live in code, not prompts. Unparseable output escalates rather than guesses.
>
> Zero cost beyond tokens. Self-hosted n8n, database, Telegram alerts.

Run 33 is the honest half. Fed a source that explicitly demanded "crush it", "hustle harder",
"game-changing 10x growth", "seamless robust cutting-edge", the model resisted most of it on its
own — and the two that survived were caught by the gate rather than by a human noticing later.

### The delivery bug runs 32 and 33 never triggered — fixed 2026-08-09

Both Telegram nodes shipped with no `parse_mode` set. That is not "plain text": n8n's Telegram node
forces **legacy Markdown** whenever the field is falsy (`addAdditionalFields` in
`GenericFunctions.js` — `if (!additionalFields.parse_mode) additionalFields.parse_mode =
'Markdown'`). A single `_` or `*` then makes Telegram reject the whole message:

```
Bad Request: can't parse entities: Can't find end of the entity starting at byte offset 30
```

This agent is the most exposed of the three, because it pipes **model-written prose** —
`linkedin_post`, `carousel`, `video_script` — straight into the alert, and drafts use underscores
and asterisks freely. Runs 32 and 33 passed on luck. `Log to Drafts` runs before either send, so
the draft would have been saved and looked fine while nothing arrived.

Same fix as the inbox agent (`inbox-triage-agent` 0cbf416): `parse_mode=HTML` plus HTML-escaped
`tg_*` copies of every interpolated field. Raw fields stay unescaped for the data table.

Verified live (exec 40) with a title of `quote_request *pricing* <urgent> & invoice_chase` —
drafts delivered. Applied to the running n8n workflow too, not just this file.

---

## Running it

Requires self-hosted n8n, an Anthropic API key, a Telegram bot.

```bash
curl -X POST -H "X-N8N-API-KEY: $N8N_KEY" -H "Content-Type: application/json" \
  http://localhost:5678/api/v1/workflows -d @workflow.json
curl -X POST -H "X-N8N-API-KEY: $N8N_KEY" \
  http://localhost:5678/api/v1/workflows/<id>/activate
```

Needs an **Anthropic credential**, a **Telegram credential** plus `TELEGRAM_CHAT_ID`, and a data
table named `content_drafts` with: `received_at`, `created_at`, `source_title`, `angle`,
`linkedin_post`, `carousel`, `video_script`, `voice_flags`, `needs_rewrite` (boolean).

```bash
curl -X POST http://localhost:5678/form/repurpose-intake-v1 \
  -F "field-0=What you built" -F "field-1=The notes, as long as you like." \
  -F "field-2=Counterintuitive claim"
```

Temperature is 0.7 here, against 0.3 in the sibling agents — this one is writing, not classifying.

## Making it yours

The whole voice is two places: the system message in the `AI Repurposer` node, and the `BANNED`
array in `Parse & Merge`. Replace both with your own rules and the agent is yours. The seven
angles it picks from (open loop, counterintuitive claim, constraint as brief, quiet flex, pattern
interrupt, borrowed frame, I-tried-it-so-you-don't-have-to) are a taste system, not a law — swap
them.

## Cost

$0 beyond Anthropic tokens.

---

Built by [Mishael Vallar](https://mvallarautomations.cc) · [handlit.app](https://handlit.app)
