---
name: app-perplexity
description: Read-only research seat for Perplexity. Ask a question, wait for the cited answer, copy answer plus sources to clipboard, notify. Never send, post, share, or navigate away from the answer.
metadata:
  package: ai.perplexity.app.android
  role: research
  seat: research
  risk: low
  reversible: true
  automatic: true
allowed-tools:
  - input_text
  - click
  - long_press
  - scroll
  - wait
  - read_screen
  - copy_to_clipboard
  - notification_send
  - verify_clipboard
---

# Perplexity — Research Seat (read-only)

This is a **research seat**, not a worker. The agent may query Perplexity and harvest the cited answer. It must never act on Perplexity's behalf beyond reading.

## Hard invariants

- **No sends.** Never tap Share, Send, Post, Reply, Follow, Upvote, or any social/action control.
- **No navigation away.** Stay on the answer thread. Do not open source links in-app, do not switch tabs (Computer, Discover, Library), do not start a new unrelated thread.
- **No account mutation.** Do not sign in, sign out, change settings, toggle Pro/Deep Research, or modify sources.
- **Fail closed.** If the answer is missing, sources are below the minimum, or the UI is ambiguous, stop and report. Do not retry by changing app context.

## Receipt contract

On success the clipboard must contain, in order:

1. Header line: `PERPLEXITY_RECEIPT v1`
2. `query: <the exact prompt submitted>`
3. `answer: <the answer text, single line or collapsed>`
4. `sources: <n>` where n ≥ 2
5. One source URL per line: `source: <url>`
6. Trailer: `END_RECEIPT`

Verification: clipboard header present, source count ≥ 2, at least one `http` URL. If any check fails, the step is FAILED — do not advance canonical state.

## Workflow

1. **Confirm foreground.** Package must be `ai.perplexity.app.android`. If not, launch it and wait for the home/search surface.
2. **Locate the input.** The home surface shows a rounded search field, placeholder "Ask anything...". Tap it to focus. If a thread is already open, tap the plus / new-search control to return to a fresh input.
3. **Submit the query.** Type the brief with `input_text`, then press the send/search key (IME action or the arrow button). Do not append instructions the brief did not contain.
4. **Wait for the answer.** Poll with `wait` + `read_screen` until an answer block renders with numbered citation chips or a Sources section. Typical wait 5–15s; cap at 60s. If a loading/typing indicator persists past the cap, mark FAILED.
5. **Count sources.** Read the citation chips / Sources list. Record n. If n < 2, mark FAILED (insufficient evidence) and stop.
6. **Copy.** Tap the copy control on the answer action row (copy icon). This copies Perplexity's rendered answer. Then build the receipt per the contract above and write it to the clipboard with `copy_to_clipboard`, overwriting the raw copy. Include the query, the answer, and every visible source URL.
7. **Notify.** `notification_send` with title "Perplexity research ready" and the query as body. The receipt is now on the clipboard for the next seat or for human review.
8. **Stop.** Do not continue inside Perplexity. Return control to ConductorCLAW.

## First trace (deterministic)

Use this exact brief to validate the wire:

> What is the capital of Iceland? Answer in one sentence and cite two sources.

Pass criteria: clipboard header `PERPLEXITY_RECEIPT v1`, answer mentions Reykjavík, sources ≥ 2 with http URLs, notification fired, zero actions outside Perplexity.

## Safety

**DANGEROUS — ask user before:**
- Any Share / Send / Post / social action
- Signing in or changing account settings
- Enabling Deep Research or paid features
- Opening a source URL inside the app

**SAFE — proceed normally:**
- Typing a provided research brief into the search field
- Reading the answer and its citations
- Copying the answer to clipboard
- Sending the readiness notification
