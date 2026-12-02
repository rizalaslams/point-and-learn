# Point & Learn

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Point your phone at anything — a plant, a bug, a machine, a dish, a
landmark — and get a structured learning card: what it is, three facts,
one practical tip, read aloud if you like. Built for
[Pollinations](https://gen.pollinations.ai), one static HTML file, no
build step, no server.

## How it works

- Pick a lens (Plant, Bug, Bird, Machine, Food, Landmark, Free) — each one
  is a different expert persona with its own prompt.
- Snap from the live camera or upload a photo.
- The image goes to `POST /v1/chat/completions` with
  `openai/gpt-5.4-nano` (`paid_only: false` on `/v1/models`, so free
  balances work) and `response_format: json_object`; the card renders from
  the parsed JSON, with a plain-text fallback if a model ever returns
  malformed output.
- "Read aloud" uses the browser's built-in speech synthesis — free.
- Sign in with the `<polli-connect>` drop-in so every scan bills the
  visitor's own Pollinations balance; keys are never asked for or stored.

## Run it

It is one file. Open `index.html` in a browser, or:

```bash
npx @pollinations/cli sites deploy ./ --name point-and-learn
```

Camera needs HTTPS (the deployed site has it) or localhost.

## Stack

Vanilla HTML/CSS/JS in a single file. No framework, no dependencies
beyond the `polli-connect` element from
[`@pollinations/ui`](https://www.npmjs.com/package/@pollinations/ui).
