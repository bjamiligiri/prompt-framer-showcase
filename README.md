<h1 align="center">Prompt Framer</h1>

<p align="center">
  <strong>Type <code>@frame</code> in Copilot Chat. Get a prompt your AI assistant can't misread.</strong>
</p>

<p align="center">
  <img alt="VS Code extension" src="https://img.shields.io/badge/VS%20Code-extension-007ACC">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178C6">
  <img alt="Bring your own model" src="https://img.shields.io/badge/model-bring%20your%20own-6E40C9">
  <img alt="Source private" src="https://img.shields.io/badge/source-private-555555">
</p>

> **Demo GIF and screenshots coming soon.**

---

Prompt Framer is a VS Code extension that turns a rough, one-line prompt into a clear, structured prompt before it reaches an AI coding assistant. It adds a goal, context, constraints, a definition of done and open questions, so the assistant has less to guess.

This repository is a showcase only. The source code is private.

## Why it exists

Most prompts sent to coding assistants are a single vague line, like "fix the login bug and make it faster". With no goal, context or limits, the assistant guesses. The result:

- 🎯 **Wrong answers:** code that solves a different problem.
- 💸 **Wasted tokens:** rounds of back-and-forth corrections.
- 📉 **Uneven quality:** results depend on who wrote the prompt.

Prompt Framer fixes the input, not the output, and teaches good prompt structure every time someone uses it.

## Highlights

| | |
| --- | --- |
| 💬 **Lives in Copilot Chat** | Just type `@frame` and your rough prompt. No new window, no new habit. |
| 🧱 **Structured every time** | Goal, Context, Constraints, Definition of done, Options and Open questions. |
| ❓ **Asks instead of guessing** | Missing details come back as open questions, not invented requirements. |
| 🔌 **Bring your own model** | A local model through Ollama or LM Studio (such as Qwen), Azure OpenAI, any OpenAI-compatible API, or the built-in VS Code models. |
| 🏠 **Can run fully local** | With a local model, prompts never leave your machine. |
| 🔐 **Secure by design** | Keys in the OS keychain, no telemetry, selected code sent only when you turn it on. |
| ✋ **You stay in control** | One click drops the framed prompt into Copilot Chat unsent, so you can edit before sending. |

## See it in action

**You type:**

```text
@frame add retry to the payment client, it keeps failing on timeouts
```

**Prompt Framer returns:**

```markdown
## Goal
Add retry with exponential backoff to the payment client so transient
timeouts no longer fail the charge.

## Constraints
- Do not change public method signatures.
- Do not retry on 4xx responses, to avoid double charging.

## Definition of done
- [ ] Timeouts and 5xx responses are retried with backoff.
- [ ] Unit tests cover the retry and give-up paths.

## Open questions (answer before sending)
- Does the gateway support an idempotency key?
```

Then press **Use this prompt** to open Copilot Chat with it filled in, or **Copy**.

## Screenshots

> Screenshots coming soon: the `@frame` request in chat, the framed result with its **Use this prompt** and **Copy** buttons, and the **Configure Model** setup.

## How it works

1. Type `@frame` followed by your rough prompt in the VS Code chat view.
2. Prompt Framer sends it, with framing instructions, to the model you chose.
3. The answer comes back as clear sections in the chat.
4. Review it, then send it to Copilot with one click, or copy it.

## Tech stack

TypeScript · VS Code Chat Participant API · VS Code Language Model API · SecretStorage · Node's built-in test runner · ESLint · Prettier · GitHub Actions. No runtime dependencies.

## Security approach

- 🔑 API keys are kept in the operating system keychain through VS Code SecretStorage, never in settings files.
- 🛡️ A workspace can't override the endpoint settings, so a cloned project can't redirect prompts or keys.
- 🔒 Keys are never sent over plain HTTP to a remote host.
- 🙈 Selected code is only sent when the user turns it on. No telemetry.

## Roadmap

- [ ] Reusable team prompt library with a `#suggest` picker
- [ ] Streaming output
- [ ] Visual Studio version

## Access

The code is in a private repository and is not open source. To request access, contact the owner, @bjamiligiri.

Copyright (c) 2026 Bhanu. All rights reserved.
