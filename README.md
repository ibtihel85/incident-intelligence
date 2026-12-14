# Incident Intelligence

![CI](https://github.com/ibtihel85/incident-intelligence/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

A multi-stage pipeline that turns raw incident telemetry (metrics and logs) into a structured incident report. It detects anomalies, infers a root cause with an explicit causal chain, finds similar past incidents and proposes prioritised fixes.

**What this is and isn't:** every stage is deterministic Python: statistical detectors, a weighted-evidence rule engine and TF-IDF search. **No LLM or trained ML model is involved.** The project focuses on pipeline design, explainable reasoning and evaluation against ground truth. It's built so that an LLM-based stage could later replace one of the rule-based ones and be measured against the same benchmark.

---

## Problem

During an outage, on-call engineers have to correlate dozens of metric series and thousands of log lines under time pressure. The first questions are always the same: *What is anomalous? What is the likely cause? Have we seen this before? What do we do first?* This project automates that first pass and leaves an auditable trail of why it reached each conclusion.

---

## Architecture

```
incident JSON (metrics + logs)
        │
        ▼
1. DataIngestionAgent        validate schema, normalise metrics and logs
2. AnomalyDetectionAgent     thresholds, spikes, monotonic growth (leaks),
                             error bursts, Z-score and IQR outliers
3. RootCauseAnalysisAgent    weighted-evidence rules → category, confidence,
                             causal chain
4. KnowledgeRetrievalAgent   TF-IDF search over past incidents
5. FixRecommendationAgent    prioritised remediation actions
6. ReportGeneratorAgent      Markdown incident report
        │
        ▼
reports/incident_report_<id>.md
```

`IncidentOrchestrator` (`pipeline/orchestrator.py`) runs the stages in order over a shared context. Each stage subclasses `BaseAgent`, which adds timing and logging. All thresholds live in `config/settings.yaml`.

Stages call **tools** through a small registry (`tools/base.py`) modelled on the Model Context Protocol pattern. Each tool declares a schema and returns structured output. This is an in-process imitation of the pattern, not an MCP server.

| Tool | Purpose |
|---|---|
| `log_query` | Filter logs by level, service, time window and keyword |
| `metrics_retrieval` | Per-series statistics, trend (slope) and peaks |
| `knowledge_search` | TF-IDF similarity over historical incidents (7 built-in examples, or `data/knowledge_base.json` if present) |
| `code_executor` | Runs allow-listed diagnostic commands (`df`, `free`, …) with a timeout, or returns simulated output |

---

## Getting started

```bash
git clone https://github.com/ibtihel85/incident-intelligence.git
cd incident-intelligence
pip install -r requirements.txt          # only PyYAML + pytest

python main.py --input data/synthetic/cpu_spike.json      # writes reports/incident_report_<id>.md
python main.py --eval                                      # benchmark on all scenarios
```

A generated report is in [`docs/sample_report_memory_leak.md`](docs/sample_report_memory_leak.md).

### Input format

```json
{
  "incident_id": "INC-CPU-2024-001",
  "services": ["api-gateway", "worker-service"],
  "metrics": {
    "cpu_usage":    [{"timestamp": "2024-06-15T14:00:00Z", "value": 22.1}, ...],
    "memory_usage": [...], "error_rate": [...], "latency_ms": [...]
  },
  "logs": [{"timestamp": "...", "level": "ERROR", "service": "...", "message": "..."}]
}
```

---

## Evaluation

`evaluation/benchmark.py` runs the pipeline on four synthetic scenarios with labelled ground truth (expected anomaly types, root-cause category and severity). Each scenario's score is 30% anomaly-type recall, 35% correct root cause, 20% severity (within one level) and 15% report completeness. A scenario passes at 65% or above.

Result of `python main.py --eval`:

| Scenario | Expected root cause | Detected | Severity (expected / got) | Score |
|---|---|---|---|---|
| CPU spike from a runaway ML job | RESOURCE_EXHAUSTION | ✓ (93%) | CRITICAL / CRITICAL | 100% |
| Memory leak via unclosed DB connections | APPLICATION_BUG | ✗ DEPENDENCY_FAILURE (95%) | HIGH / CRITICAL | 65% |
| PostgreSQL connection-pool exhaustion | DEPENDENCY_FAILURE | ✓ (95%) | CRITICAL / CRITICAL | 100% |
| Normal operation | UNKNOWN (no incident) | ✓ | LOW / UNKNOWN | 100% |
| **Overall** | | **Root cause 3/4** | | **91.2%** |

**Known weakness:** in the memory-leak scenario, the database-error log rules outweigh the memory-growth evidence. The system blames the database (a symptom) instead of the application leak (the cause), and is still 95% confident. This kind of over-confident misattribution is exactly what the benchmark is meant to surface. The scenarios are synthetic and small, so these numbers show the pipeline works end to end. They don't predict accuracy on real incidents.

---

## Testing

```bash
pytest -q
```

46 tests cover all six agents, all four tools, the tool registry and a full pipeline run. They run in well under a second with no external services.

---

## Project structure

```
agents/        six pipeline stages + BaseAgent
tools/         tool registry and four tools
pipeline/      IncidentOrchestrator
evaluation/    ground-truth benchmark
config/        settings.yaml (all thresholds)
data/synthetic four labelled incident scenarios
utils/         typed models (dataclasses/enums), config loader, logger
tests/         unit tests
docs/          sample generated report
```

---

## Limitations and next steps

- **Rule-based reasoning.** Root-cause rules are hand-weighted. A natural next step is an LLM stage that reads the anomalies and log excerpts and proposes a cause with citations, evaluated on this same benchmark against the rule engine.
- **Synthetic data only.** Four scenarios with five-minute resolution. Real telemetry (for example exported from Prometheus or Loki) would need an ingestion adapter.
- **Lenient scoring.** Severity counts as correct within one level, and `UNKNOWN` versus `LOW` counts as a match for the no-incident case.
- **TF-IDF retrieval** over a 7-incident built-in knowledge base. Embedding search over a real incident history would be the production version.

---

## License

MIT, see [LICENSE](LICENSE).
