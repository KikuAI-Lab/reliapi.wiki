# ReliAPI Wiki

Welcome to the ReliAPI Wiki — your guide to building reliable HTTP and LLM API integrations.

## Quick Links

- [Overview](Overview) — What is ReliAPI and when to use it
- [Architecture](Architecture) — How ReliAPI works internally
- [Configuration](Configuration) — Configuring targets and policies
- [Reliability Features](Reliability-Features) — Detailed feature explanations
- [Stability Shield](Stability-Shield) — Anti-rate-limit layer with key pools and client profiles
- [Comparison](Comparison) — Comparison with other tools
- [FAQ](FAQ) — Frequently asked questions

## Getting Started

ReliAPI is a small reliability layer for **ANY HTTP API and ANY LLM API** — REST services, internal microservices, payment gateways, SaaS APIs, and LLM providers.

### 🚀 Try on RapidAPI (No Installation Required)

**Try ReliAPI directly on RapidAPI** — no SDK installation or self-hosting needed:

👉 **[Try ReliAPI on RapidAPI](https://rapidapi.com/kikuai-lab-kikuai-lab-default/api/reliapi)**

Subscribe to the API and start making requests immediately!

### 🐳 Self-Hosted Quick Start

```bash
docker run -d \
  -p 8000:8000 \
  -e REDIS_URL=redis://localhost:6379/0 \
  -v $(pwd)/config.yaml:/app/config.yaml \
  reliapi/reliapi:latest
```

## Documentation

- [Overview](Overview) — What is ReliAPI and when to use it
- [Architecture](Architecture) — How ReliAPI works internally
- [Configuration](Configuration) — Configuring targets and policies
- [Reliability Features](Reliability-Features) — Detailed feature explanations
- [Stability Shield](Stability-Shield) — Anti-rate-limit layer with key pools and client profiles

---

**ReliAPI** — Reliability layer for HTTP and LLM calls. Simple, predictable, stable.

