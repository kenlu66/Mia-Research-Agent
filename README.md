# Memory-Augmented Oncology Research Agent

This is a small Python project for the internship assignment on a simplified Memory Intelligence Agent (MIA). It builds an offline oncology research-agent prototype that stores compressed workflow memories from past runs and retrieves them when answering new questions.

The oncology examples are synthetic and used only for controlled evaluation. This project is an engineering demonstration only and not clinical decision support.

## Objective

The assignment goal is to compare a memory-free research agent with memory-augmented versions. Instead of putting full raw trajectories into the prompt, the system compresses prior runs into short workflow summaries and retrieves those summaries for future planning.

This implementation does not use live web search, external LLM calls, or parametric memory training. It is meant to test the basic memory-agent pipeline end to end.

## Architecture

| Component | What it does |
|---|---|
| Manager | Reads raw trajectories and compresses them into `WorkflowSummary` records. |
| MemoryStore | Indexes `compressed_summary_text` and retrieves relevant summaries with TF-IDF cosine similarity. |
| Planner | Builds a category-aware plan from the question and retrieved summaries. |
| Executor | Produces deterministic offline answers for each evaluation condition. |

The five question categories are treatment guidelines, biomarker matching, drug mechanisms, adverse effects, and clinical trial interpretation.

## Install

From the project directory:

```bash
pip install -r requirements.txt
```

`scikit-learn` is listed for TF-IDF retrieval. If it is not available, the vector store has a simple local TF-IDF fallback so the demo can still run.

## Run

Generate workflow summaries:

```bash
python -m src.agents.manager
```

Check memory retrieval:

```bash
python -m src.memory.vector_store
```

Run the full evaluation:

```bash
python -m src.evaluation.run_eval --condition all
```

Run one condition:

```bash
python -m src.evaluation.run_eval --condition baseline_no_memory
python -m src.evaluation.run_eval --condition mia_k1
python -m src.evaluation.run_eval --condition mia_k3
python -m src.evaluation.run_eval --condition random_k3
```

## Evaluation Conditions

| Condition | Description |
|---|---|
| `baseline_no_memory` | Executor answers directly without retrieved memory or a plan. |
| `mia_k1` | Retrieves the top 1 workflow summary, then plans and answers. |
| `mia_k3` | Retrieves the top 3 workflow summaries, then plans and answers. |
| `random_k3` | Retrieves 3 random summaries to test whether relevance matters. |

## Metrics

| Metric | Meaning |
|---|---|
| Accuracy | Fraction of answers whose keyword F1 clears the deterministic threshold. |
| Keyword F1 | Coverage of reference keywords in the generated answer. |
| Average steps to answer | Mean number of simulated Executor steps. |
| Memory hit rate | Fraction of questions with at least one retrieved memory from the same category. |

## Results

| Condition | Accuracy | Keyword F1 | Avg. Steps | Memory Hit Rate |
|---|---:|---:|---:|---:|
| `baseline_no_memory` | 0.333 | 0.550 | 5.00 | N/A |
| `mia_k1` | 0.750 | 0.767 | 3.50 | 1.000 |
| `mia_k3` | 1.000 | 1.000 | 3.50 | 1.000 |
| `random_k3` | 0.333 | 0.583 | 4.67 | 0.333 |

## Interpretation

The memory conditions perform better than the baseline. `mia_k1` improves answer completeness and reduces the simulated number of steps. `mia_k3` does best on this small dataset because it usually has more relevant workflow context.

The random retrieval condition stays close to the baseline. That is useful because it shows that adding memory text is not enough by itself; the retrieved summaries need to match the question category.

## Limitations

- The data is synthetic and small. Some sample content may have been generated or assisted, and it is used only to exercise the pipeline.
- The Executor is a deterministic simulator, not a real biomedical search agent.
- The evaluation uses reference-keyword coverage, not clinical expert review.
- The Manager uses heuristic compression.
- The MemoryStore uses TF-IDF retrieval or a simple TF-IDF fallback, not a validated biomedical retriever.
- There is no real LLM reasoning, clinical search, or parametric memory training.

## Safety Note

This project is an engineering demonstration only and not clinical decision support. It is not medical advice or a diagnostic tool. Real oncology decisions require qualified clinicians and authoritative medical references.
