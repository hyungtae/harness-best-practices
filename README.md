# Coding-Agent Harness Best Practices

A zero-build editorial field guide to coding-agent harness design, drawing on 2025–2026 papers, engineering reports, and practitioner postmortems. It includes a measured impact ledger, a searchable source directory, and deep dives on Freehand and introducing Jev / System-One decision models.

[Read the guide on GitHub Pages](https://hyungtae.github.io/harness-best-practices/).

## Eight pillars

1. **Append-only KV-cache and prefix discipline:** Keep the provider-visible prefix stable within an epoch.
2. **Freehand, tier-adaptive scaffolding, and unhobbling:** Match the intervention to the model and task without weakening runtime controls.
3. **Context hygiene and event-log-first memory:** Preserve raw evidence and compact only the working view.
4. **Crisp action spaces, adaptive editing, and tool batching:** Make tools easier to select and their outputs easier to use.
5. **Typed failures, `MaxTokens` gating, and pre-context screening:** Treat retry, delivery, and trust as runtime decisions.
6. **Jev / System-One and selective test-time scaling:** Use calibrated classifiers for narrow decisions and escalate uncertainty.
7. **Verification, sandboxing, and durable execution:** Separate independent checks, permissions, and replay from model judgment.
8. **Software factories, evaluation discipline, and human review:** Measure released outcomes with stable evaluations and clear ownership.

## Preview locally

Run from the repository root, then open `localhost:8000` in a browser:

```sh
python3 -m http.server
```

The guide works without JavaScript; the theme switcher, scroll-spy, source filters, and copy buttons are progressive enhancements.
