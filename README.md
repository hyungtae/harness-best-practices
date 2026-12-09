# Coding-Agent Harness Best Practices

Eight practical lessons from 2025–2026 on building the software that gives coding models tools, context, and guardrails. The guide starts with what to do, then shares key numbers and a searchable source directory.

[Read the live guide](https://hyungt.ae/harness-best-practices/).

## Eight pillars

1. **Keep the prompt prefix stable so caching works.** Put stable instructions first and add new information at the end so the provider can reuse earlier work.
2. **Match scaffolding to model strength (Freehand & unhobbling).** Give each model only the guidance that helps on real tasks, without weakening safety checks.
3. **Keep raw logs and trim context before summarizing.** Keep the original evidence searchable and replace bulky old output with references the agent can reopen.
4. **Give agents fewer, clearer tools and batch big payloads.** Make each tool’s job obvious and use code to pull useful details out of large results.
5. **Classify tool errors instead of letting agents retry blindly.** Retry only temporary errors that are safe to repeat, and don’t count cut-off replies as finished.
6. **Use small decision models (Jev) for fast routing and filtering.** Ask narrow questions, pass uncertain cases along, and enforce permissions in code.
7. **Verify finished work outside the model and sandbox every tool.** Run required checks independently and grant each tool only the access it needs.
8. **Keep autonomous factories bounded and human review manageable.** Limit work in progress, compare changes on stable tests, and give reviewers the evidence they need to decide.

## Preview locally

Run from the repository root, then visit the address printed by the server:

```sh
python3 -m http.server
```

The guide works without JavaScript; the theme switcher, scroll-spy, source filters, and copy buttons are progressive enhancements.
