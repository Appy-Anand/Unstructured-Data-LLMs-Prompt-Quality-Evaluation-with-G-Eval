# Prompt Quality Evaluation with G-Eval (Faithfulness) — PV Customer Emails

This notebook runs an **end-to-end prompt evaluation pipeline** for an email-extraction task in a German Photovoltaic (PV) service context.  
It compares multiple prompt strategies for extracting the *core customer request* **verbatim** from unstructured emails, and scores them using **G-Eval (LLM-as-a-judge)** on the **Faithfulness** metric.

**Main notebook:** `Prompt_Quality_Evaluation_G-Eval.ipynb`

---

## What this project does

- Loads a labeled PV customer email dataset from Excel.
- Generates extractions using a “worker” LLM (offline via **Ollama**).
- Runs quality checks (empty output, bullet-only formatting, paraphrase hints).
- Evaluates each extraction with an “auditor” LLM using **G-Eval (Faithfulness 1–5)** across multiple runs and averages the score.
- Produces:
  - Comparative prompt performance analysis
  - Error analysis (worst cases + failure patterns)
  - A final recommendation + practical guardrails for production use

---

## Dataset

The notebook expects an Excel file with (at minimum) these columns:

- `ID` — unique identifier
- `customer_email` — raw email text
- `expected` — reference extraction (ground truth)

**Default path in the notebook:**
`/content/pv_kundenkommunikation_datensatz - N30_emails.xlsx`

> If you run locally, update `DATA_PATH` to your local file path.

---

## Prompt strategies compared

The notebook evaluates three extraction approaches:

1. **Zero-Shot**
   - Straight instructions: copy only the core request **verbatim** (no summary/paraphrase).

2. **Few-Shot**
   - Uses a small set of example emails + expected outputs to teach the pattern before extracting from new emails.

3. **Role-Based**
   - Adds a domain persona: “professional service assistant at a German PV company” to improve focus, structure, and relevance.

---

## Evaluation methodology (G-Eval)

- **Metric:** Faithfulness (1–5)
- **Judge model:** `ministral-3:8b` (via Ollama)
- **Worker model:** `gemma3:1b` (via Ollama)
- Each (email, prompt) pair is scored **multiple times** (default: `n_runs=3`) with different seeds.
- Final evaluation output includes:
  - `score_mean` — average Faithfulness score
  - `score_std` — variability across runs
  - Short rationales from the judge model

Why Faithfulness matters here:
- The extraction must be **fully supported by the email text**
- No invented details, tone hallucinations, or meaning drift
- Ideally aligns with the `expected` reference extraction

---

## How to run

### Option A — Google Colab (recommended)
1. Open the notebook in Colab.
2. Upload the dataset Excel file into `/content/` (or change `DATA_PATH`).
3. Run all cells from top to bottom:
   - Ollama install + server start
   - Model pulls
   - Extraction runs
   - Sanity checks
   - G-Eval scoring
   - Analysis & outputs

### Option B — Local Jupyter
Prerequisites:
- Install and run **Ollama** locally.
- Pull required models:
  ```bash
  ollama pull gemma3:1b
  ollama pull ministral-3:8b
  ollama serve
