# Persona Builder

A [Claude Code](https://claude.com/claude-code) skill that builds a complete target customer persona from your business context.

Give it your company context and it outputs a full persona across 6 dimensions:

1. **Who they are** — demographics, job title, life stage
2. **What they struggle with** — the real pain, not the surface complaint
3. **What they want** — the outcome they're actually buying
4. **How to message them** — tone, language, what to lead with
5. **Where to reach them** — channels, platforms, moments
6. **What objections they have** — and how to handle each one

Auto-reads your ABOUT ME files if they exist, so the output is grounded in your actual business. If those files aren't set up, it asks you for context instead — which makes it useful for anyone.

## Why this exists

Most persona exercises produce generic output that could apply to any business. This skill forces specificity by anchoring every dimension to your real context — your product, your language, your positioning.

## Requirements

- [Claude Code](https://claude.com/claude-code) or Claude Cowork

## Install

Download `persona-builder.skill` and open it in Claude Code or Claude Cowork.

Or clone this repo:

```bash
git clone https://github.com/celinekrzan/persona-builder.git
```

Then open `persona-builder.skill` in Claude.

## Usage

In Claude Code:

```
/persona-builder
```

The skill will:

1. Check for your ABOUT ME files (or ask for your context if they don't exist)
2. Ask who you're trying to reach — or build the persona from scratch if you're not sure
3. Output all 6 dimensions in a format you can copy straight into a deck, doc, or brief

## Optional: ABOUT ME files

If you drop files named `ABOUT ME` or similar into your Claude project folder, the skill reads them automatically and uses your actual business context — no copy-pasting required.

Built by [Celine Krzan](https://github.com/celinekrzan).
