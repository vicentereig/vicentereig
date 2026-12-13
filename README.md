# Vicente Reig Rincón de Arellano

I’m a Fractional Engineering Lead. I help teams keep shipping while we change the systems their products depend on.

I mostly work with startups, from bootstrapped companies through Series B. I’ve spent 20 years building software, including time at **Apple**, **Atlassian**, and **New Relic**.

## Billing and metering at Netlify

I’m a founding member of Netlify’s **FINFRA** team. Over the past year, we’ve reworked billing and metering to support growth from 10 million to 25 million users.

I ask [product managers to bring engineering into discovery](https://vicente.services/blog/2026/12/06/in-the-age-of-agents-these-are-the-things-i-expect-from-product-managers/) so we can decide what to meter and when to start charging. When a customer asks where a charge came from, our [billing ledger](https://vicente.services/blog/2026/08/22/batching-the-billing-ledger-small-trade-offs-with-high-impact/) lets us trace it back to usage.

## Open source

### Evaluating language models in Ruby

I maintain [DSPy.rb](https://github.com/vicentereig/dspy.rb), a Ruby library for building and testing language model programs. You define a predictor’s inputs and outputs, then test it against labeled examples.

One weekend I built a predictor that read medical reports one sentence at a time and [flagged descriptions of adverse drug events](https://vicente.services/blog/2025/08/11/training-medical-llm-predictors-process,-costs,-and-optimization-with-dspy.rb/).

I got 100% recall in tests with 8 to 25 examples. When I tried 200 examples, recall dropped to 75%. The smaller test was much kinder.

### Command-line tools

I keep building CLIs. Can’t seem to stop. I build them for my own work and share them as open source.

After ten transatlantic flights in 2025, I built [garmin-cli](https://github.com/vicentereig/garmin-cli) to dig into my Garmin Connect data. [How long did it take me to recover from each trip?](https://vicente.services/blog/2025/12/14/when-ai-replaces-dashboards/) About a week.

- [plausible-cli](https://github.com/vicentereig/plausible-cli) — Query Plausible Analytics directly or through an AI agent.
- [orb](https://github.com/vicentereig/orb) — Investigate billing discrepancies in Orb.
- [lf-cli](https://github.com/vicentereig/lf-cli) — Inspect Langfuse traces and metrics.
- [quaid](https://github.com/vicentereig/quaid) — Export ChatGPT and Claude conversations to your computer.
- [whatsapp-cli](https://github.com/vicentereig/whatsapp-cli) — Automate WhatsApp with a JSON interface.
- [exa-ruby](https://github.com/vicentereig/exa-ruby) — Search Exa.ai from the terminal or a typed Ruby client.

### Ruby and Rails

- [sorbet-baml](https://github.com/vicentereig/sorbet-baml) — Sorbet type definitions for BAML.
- [sorbet-toon](https://github.com/vicentereig/dspy.rb/blob/main/lib/sorbet/toon/README.md) — Typed Markdown tables for LLMs. Structs survive the round trip.
- [a2ui-rails](https://github.com/vicentereig/a2ui-rails) — A Rails port of Google’s A2UI using DSPy.rb and Turbo Streams.

### Claude Code skills

- [engineering](https://github.com/vicentereig/engineering) — My collection of engineering skills for Claude Code.
- [dspy-rb-skill](https://github.com/vicentereig/dspy-rb-skill) — A skill for developing with DSPy.rb.

## Find me

[vicente.services](https://vicente.services) · [@highwayvaquero](https://x.com/highwayvaquero) · [LinkedIn](https://linkedin.com/in/vicentereig)
