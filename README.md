# StudyLoop — Showcase

> Public showcase for **StudyLoop**, an AI study app built as a portfolio-grade demonstration of
> **applied ML** and **distributed-systems** engineering. The full source is private; this repo holds
> the architecture, write-ups, sanitized code highlights, and a link to the live trial.

**▶ Live demo:** _coming soon_ — a trial mode (seeded sample PDF, capped usage) you can try in the
browser. For full access, [contact me](mailto:aaryansmaralihalli@gmail.com).

---

## What it does

Record voice notes while reading a PDF that **blurs as you speak** (the *blurting* active-recall
method). The system transcribes the audio, filters it down to substantive study content, checks each
note's relevance against the document, and scores how well you covered each chapter — flagging the
important concepts you missed with brief pointers.

## Why it exists

It's a deliberately over-engineered vehicle to exercise two skill sets end to end:

- **Applied ML** — self-hosted speech-to-text (faster-whisper, INT8 + VAD), a trained
  substance/filler classifier, a contrastive-tuned retrieval model for relevance, and LLM-based
  coverage scoring, each with a real evaluation harness (WER / F1 / recall@k / kappa).
- **Distributed systems** — event-driven services over Kafka with idempotency, retries, and
  dead-letter queues; independent autoscaling worker pools; model-serving as its own deployments;
  Kubernetes, observability (Prometheus / Grafana / Jaeger), IaC, and load tests with real numbers.

## Architecture

_Diagram and deep-dive coming to [`docs/`](docs/)._ High level:

```
web (PDF.js + MediaRecorder)
   │  upload audio
   ▼
gateway (auth, rate-limit) → ingestion → [Kafka] → transcription workers → analysis workers
                                              │            │ (Whisper)         │ (embeddings, LLM)
                                         object store   ──────────  model-serving layer  ──────────
                                          (MinIO)        Postgres + pgvector · Redis
```

## Highlights

Sanitized excerpts of the most interesting pieces live in [`highlights/`](highlights/) — Kafka topic
design, Kubernetes manifests, and ML training/eval notebooks. (Populated as the build progresses.)

## Status

Active build. See the live demo link above as it comes online.

---

*Built by [Aaryan S. Maralihalli](https://github.com/Aaryansm11).*
