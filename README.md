# ORBIT — Objective Reasoning Benchmark for ITOps Automation

This repository is the **anonymized artifact** accompanying the ORBIT paper (under
double-blind review). ORBIT is a multi-step reasoning benchmark for IT operations,
grounded in operational documentation, APM product docs (Instana, Datadog, Dynatrace),
and practitioner forums (Stack Overflow, Reddit). Each instance has a problem statement,
candidate responses, a verified answer, structured reasoning traces, and provenance links.

> **Anonymity note.** This artifact has been scrubbed of author identity, institution,
> internal hostnames, and credentials. Internal inference endpoints are replaced with a
> generic OpenAI-compatible placeholder (`OAICOMPAT`); grounding-source repository
> references are replaced with a neutral `anon/grounding_docs` token.

## Layout

| Dir | Purpose | Stack |
|-----|---------|-------|
| `dataset/` | The released benchmark: `curated/` (full corpus with reasoning-type labels) and `expansion/` (generated reasoning-type question sets) | JSON |
| `benchmark/` | Scoring models on the dataset (multi-provider LLM client + MCQ/open-ended runners) | Python, `litellm` |
| `uq/` | Uncertainty quantification over answers | Python, `lm-polygraph` |
| `qa/` | Annotation quality pipeline (dedup, repair, grounding resolution) | Python |
| `IAA-Labelling/` | Inter-annotator labelling UI **and** the human-vs-judge response-grading study (blind, backend-free Streamlit app) | Streamlit |

Each component is independently runnable and has its own README. There is no top-level build.

## Quick start

```bash
# 1) Benchmark a model (set credentials in benchmark/.env; see benchmark/.env.example)
cd benchmark && pip install litellm && python run_benchmark.py --help

# 2) Human-vs-judge grading app (no database; runs on Streamlit Cloud)
cd IAA-Labelling && pip install -r requirements.txt && streamlit run response_grading_app.py

# 3) Compute human-vs-judge agreement once annotations are collected
python IAA-Labelling/compute_judge_human_agreement.py --human-dir <folder> --judge judge_scores.json
```

## The benchmark harness (`benchmark/llm_agent.py`)

A single multi-provider client fans out via `litellm` to: `OAICOMPAT` (any
OpenAI-compatible inference endpoint), `WATSONX` (watsonx.ai foundation models),
`OPENAI`, `ANTHROPIC`, `LITELLM` (generic gateway), and `GEMINI`. Credentials come from
`benchmark/.env`; only the provider(s) you use are required.

## Paper

See the anonymized submission. (Artifact URL to be served via
`anonymous.4open.science` for the review period.)

## License

Code is released under the MIT License (see `LICENSE`). The dataset under `dataset/` is
released under **CC BY 4.0**. Forum-derived content retains attribution to its original
public sources via the per-instance `grounding` provenance fields.
