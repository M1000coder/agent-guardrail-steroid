# Agent Guardrail Steroid

![Agent Guardrail Steroid](assets/hero.svg)

**Catch the leaked key in the prompt before the tool call runs.**

> Proof: prompts and tool calls are checked locally for secrets, PII and injection patterns before execution.
> **Try it: open `index.html`, paste a risky prompt, read the flags.**

## Problem
Agents receive hostile prompts and propose risky tool calls. Without a check before execution, a leaked key, a customer's card number or an `rm -rf` can sail straight through.

## Result
A local-first safety checker in one HTML file. Paste a prompt and/or a tool call (name + JSON arguments), configure the policy — PII, secrets, injection phrases, dangerous commands, tool and domain allowlists — and get a risk score with an ALLOW / REVIEW / BLOCK verdict, masked findings and a redacted copy safe to log or share. Payment-card detection uses the Luhn check to cut false positives. History persists in `localStorage`; export/import JSON.

## Try it
1. Open `index.html` in any modern browser (no server, no account).
2. Click **Risky sample** to see a BLOCK verdict, then **Safe sample** for ALLOW.
3. Set an allowed-tools list and check a tool call outside it.

## Honest limits
This is a transparent rule-based heuristic, not a security boundary: paraphrased injections and novel exfiltration will slip past, and legitimate text can false-positive. Use it for prototyping policies, redacting logs and teaching — production agents still need server-side validation, least-privilege tools and human approval for destructive actions.

## Tests
```bash
node tests/test.js
```

## Privacy
No network calls, no CDN, no tracking. Checked text never leaves the browser; findings are masked.
