# Local AI Assistant — Starter Resources

A private AI assistant that lives on **your own computer**: it reads files, runs tools, searches the web, remembers what matters, and asks before it changes anything.

This repository is a **showcase** of a practical, no-hype guide for building one — with working code patterns and an honest view of what it takes.

## Start here (free)

**📄 [Local AI Assistant: Starter Checklist (6-page PDF, $0)](https://prokurorus.gumroad.com/l/local-ai-assistant-starter-checklist)**

What's inside:
- The five-layer architecture: engine, tools, memory, control, autonomy
- 9 build steps — from an empty folder to a working assistant in about an hour
- Permission gate and safety basics
- SQLite memory schema (4 tables)
- Five starter prompts and seven mistakes to avoid

## The full guide

**📘 [The Local AI Assistant Blueprint](https://prokurorus.gumroad.com/l/local-ai-assistant-blueprint)** — 10 chapters, 7,000+ words, 34 prompts and starter config templates. Launch coupon `LAUNCH20` (−20%).

## The five layers

| Layer | Job | Minimal version |
|---|---|---|
| Engine | Language model with tool calling | One provider API key |
| Tools | Plain functions the model can request | files, shell, web |
| Memory | What survives a restart | SQLite: 4 tables |
| Control | Permission gate, step limit, kill switch | `approve(call) -> bool` |
| Autonomy | Same loop on a timer | task queue + scheduler |

## Who this is for

- Developers and power users comfortable with a terminal
- People who want an assistant on *their* machine, with *their* files
- Anyone tired of "AI magic" promises and looking for an honest blueprint

## Honesty note

This describes a real system built and tested by its author. It does not promise income, and it does not hide the manual parts: accounts, payments and platform signups are always done by you, in person.

*Version 1.0 — December 2026*
