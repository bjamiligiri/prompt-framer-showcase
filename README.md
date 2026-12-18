# Prompt Framer

> Type `@frame` in Copilot Chat. Get a structured prompt back.

Prompt Framer is a VS Code extension that turns a rough, one-line prompt into a clear, structured prompt before it reaches an AI coding assistant. It adds a goal, context, constraints, a definition of done and options to weigh, so the assistant has less to guess.

This repository is a showcase only. The source code is private.

## The problem

Prompts sent to coding assistants are often a single vague line, like "fix the login bug and make it faster". With no goal, context or limits, the assistant guesses. That leads to code that solves the wrong problem, wasted tokens on corrections, and uneven results across a team.

## How it works

1. Type `@frame` followed by your rough prompt in the VS Code chat view.
2. A model of your choice rewrites it into a structured prompt.
3. Review it, then send it to Copilot with one click, or copy it.

**Before:** `@frame add retry to the payment client, it keeps failing on timeouts`

**After:** a Goal (add retry with backoff so transient timeouts no longer fail the charge), Constraints (don't change public signatures; no retry on 4xx, to avoid double charging), a Definition of done checklist (timeouts and 5xx retried with backoff; tests cover retry and give-up paths) and Open questions (does the gateway support an idempotency key?).

## Features

- `@frame` chat participant for VS Code
- Bring your own model: a local model through Ollama or LM Studio (such as Qwen), Azure OpenAI, any OpenAI-compatible API, or the built-in VS Code models
- Guided model setup on install
- Frame prompts outside chat from a selection or the Command Palette

## Tech stack

TypeScript, VS Code Chat Participant and Language Model APIs, SecretStorage, Node's built-in test runner, ESLint, Prettier and GitHub Actions. No runtime dependencies.

## Security approach

- API keys are kept in the operating system keychain through VS Code SecretStorage, never in settings files.
- A workspace can't override the endpoint settings, so a cloned project can't redirect prompts or keys.
- Keys are never sent over plain HTTP to a remote host.
- Selected code is only sent when the user turns it on. No telemetry.

## Roadmap

- Reusable team prompt library with a `#suggest` picker
- Streaming output
- Visual Studio version

## Access

The code is in a private repository. To request access, contact the owner, @bhanu507.

Copyright (c) 2026 Bhanu. All rights reserved.
