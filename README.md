# V-Lab AI Assistant · NYU Stern Volatility & Risk Institute

<p>
  <a href="https://vlabcb.vercel.app"><img src="https://img.shields.io/badge/Live_demo-vlabcb.vercel.app-6A2CA8?style=for-the-badge" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/LLM-Groq_·_Llama_3.3_70B-2A2230?style=for-the-badge" alt="Groq Llama 3.3 70B">
  <img src="https://img.shields.io/badge/Vercel-Edge_Function-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel Edge">
</p>

<a href="https://vlabcb.vercel.app"><img src="docs/screenshot.png" alt="V-Lab AI Assistant" width="100%"></a>

A conversational assistant for **[V-Lab](https://vlab.stern.nyu.edu/)**, NYU Stern's public platform for volatility, correlation and systemic-risk research. Ask about GARCH volatility, SRISK, liquidity, climate risk or COVOL in plain language, or start from a topic, country or analysis shortcut.

> **About this repo:** this is the public demo of the assistant I built as a Graduate Assistant in the VRI Director's Office (Jan–Jun 2026). The production work behind it is written up in my [portfolio](https://mgupta646.github.io/#vlab): a multi-agent design chosen after benchmarking **6 LLM providers on a 40-point rubric**, which I rebuilt once I caught it rewarding fluency over correctness, followed by log-driven routing fixes after launch.

## Features

- **Topic navigation:** docs shortcuts for Volatility, Correlation, SRISK, Long-Run VaR, Liquidity, Fixed Income, Climate and COVOL, plus live-data links
- **Country & analysis pickers:** country questions are enriched with live data from the REST Countries API; general topics can pull Wikipedia summaries
- **Quick-ask chips** for common questions, a typing indicator, a **stop** button and markdown-rendered answers
- **Rolling context:** the last 20 messages go to the model, with a dated system prompt scoped to V-Lab and VRI
- **VRI events panel** with conferences and past themes

## Architecture

```
Browser (index.html) ──POST──▶ /api/chat  (Vercel Edge Function) ──▶ Groq API · Llama 3.3 70B
                               reads GROQ_API_KEY from the environment;
                               the key never reaches the client
```

The frontend is a single, dependency-free HTML file. The edge function is a thin proxy that validates the request, attaches the server-side key and relays Groq's response.

## Run your own copy

1. Fork this repo and import it into [Vercel](https://vercel.com/new).
2. Add an environment variable `GROQ_API_KEY` with your key from [console.groq.com](https://console.groq.com/keys).
3. Deploy. To run it locally, use `npx vercel dev`.

## Built with

Vanilla HTML, CSS and JavaScript · Vercel Edge Functions · Groq (Llama 3.3 70B) · REST Countries API · Wikipedia REST API

---

<sub>Built by <b>Mehul Gupta</b> · <a href="https://mgupta646.github.io/">Portfolio</a> · <a href="https://www.linkedin.com/in/mehulmg/">LinkedIn</a> · <a href="mailto:mg8671@nyu.edu">mg8671@nyu.edu</a></sub>
