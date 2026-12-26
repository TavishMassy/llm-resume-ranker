# llm-resume-ranker (The Colosseum Protocol)

Multi-stage LLM recruitment audit and ranking pipeline that deduplicates resumes, filters candidates with MiniLM vector search and a Cross-Encoder, masks PII, verifies portfolio links via Playwright, and ranks finalists via a binary-search LLM tournament with automatic Gemini-to-Ollama failover.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini%20API-4285F4?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)

## Quickstart

```bash
git clone https://github.com/TavishMassy/llm-resume-ranker.git
cd llm-resume-ranker
python -m pip install -r requirements.txt
playwright install chromium
```

Configure either backend (if `GEMINI_API_KEY` is missing or does not contain `AIza`, the pipeline falls back automatically to local Ollama):

#### 1. Cloud Mode (Gemini API)

Create a `.env` file in the repository root and assign your key to `GEMINI_API_KEY`:

```ini
GEMINI_API_KEY=AIzaSy...
```

> [!IMPORTANT]
> `src/engine.py` reads `os.getenv("GEMINI_API_KEY")` directly and does **not** auto-load `.env` via `python-dotenv`. Load it into your shell before running `python main.py`:
>
> - **Linux / macOS / Git Bash:** `set -a; source .env; set +a` (or `export GEMINI_API_KEY="AIzaSy..."`)
> - **Windows PowerShell:** `Get-Content .env | ForEach-Object { if ($_ -match '^([^#=]+)=(.*)$') { [System.Environment]::SetEnvironmentVariable($matches[1].Trim(), $matches[2].Trim()) } }` (or `$env:GEMINI_API_KEY="AIzaSy..."`)

*(Do **not** commit `.env` to Git—keep your API key local.)*

#### 2. Local Mode Fallback (Ollama — No API Key Required)

Install Ollama, ensure it is running on `http://localhost:11434/api`, and pull the default model configured in `src/backup_engine.py`:

```bash
ollama pull llama3
```

#### Key Runtime Configuration

| File | Setting | Default | Purpose |
|---|---|---|---|
| `src/engine.py` | `MODEL_NAME` / `VLM_NAME` | `gemini-flash-latest` / `gemini-flash-lite-latest` | Cloud text & vision models |
| `src/engine.py` | `TOKEN_LIMIT` | `800000` | Daily token cap before auto-failover to Ollama (tracked in `data/usage_log.json`) |
| `src/backup_engine.py` | `model` / `max_ctx` | `llama3` / `4096` | Local Ollama model and context window |
| `main.py` | `MAX_TOURNAMENT_SIZE` | `50` | Maximum candidates entering the Colosseum tournament |
| `main.py` | `WINNERS_CIRCLE` | `10` | Final shortlist size |
| `main.py` | `PRIVACY_MODE` | `False` | When `True`, runs PII extraction locally via Ollama before cloud analysis |
| `main.py` | `RESUME_LEN` | `3000` | Character cap passed per resume (`3000` jr/mid, `5000` senior) |

Drop candidate `.pdf`, `.docx`, or `.txt` files into `data/resumes/` (or generate synthetic test resumes with `python resume_gen.py`), then launch the 9-phase interactive Control Tower CLI:

```bash
python main.py
```

Target role criteria, must-haves, deal-breakers, and keyword anchors are configured in `data/job_data/battle_sheet.json`.

## Usage & Control Tower Menu

Running `python main.py` opens the interactive `AgencyControl` menu (`main.py`). Run options `1` through `9` in sequence (or re-run any single phase against the saved Parquet checkpoints in `data/result/`):

```text
╭───────────── Control Tower ─────────────╮
│ 1. Extractor (PDF -> Text)              │
│ 2. Oracle (IMG -> Text)                 │
│ 3. Scout (Noice Filter)                 │
│ 4. Re-Ranker (Top Filter)               │
│ 5. Masquerade (Blind Hiring)            │
│ 6. Colosseum (Tournament)               │
│ 7. Auditor (Deep Analysis)              │
│ ---------------------------             │
│ 8. Export Lite Report (Fast CSV)        │
│ 9. Generate Design PDF                  │
│ ---------------------------             │
│ r. RESET SYSTEM (Delete & Quit)         │
│ q. Quit                                 │
╰─────────────────────────────────────────╯
Option:
```

| Option | Module | What It Does | Output Written |
|---|---|---|---|
| `1` | `src/extractor.py` | Extracts `.pdf`/`.docx`/`.txt` from `data/resumes/`, deduplicates via MD5, quarantines unreadable files | `data/result/candidates.parquet` |
| `2` | `src/oracle.py` | Runs VLM OCR (`gemini-flash-lite-latest`) on quarantined image/scanned PDFs and merges rescued text | `data/result/candidates.parquet` |
| `3` | `src/scout.py` | MiniLM vector similarity + anchor filter + POS density audit (keeps top 25%, min 50) | `data/result/candidates_scouted.parquet` |
| `4` | `src/reranker.py` | MS-MARCO Cross-Encoder + ROI/culture bonuses + deal-breaker penalties (capped at `MAX_TOURNAMENT_SIZE = 50`) | `data/result/candidates_reranked.parquet` |
| `5` | `src/masquerade.py` | Scrapes candidate links via Playwright, masks PII, extracts structured metadata & risk audit | `data/result/candidates_reranked.parquet` |
| `6` | `src/colosseum.py` | Purges `High` risk candidates and runs 1v1 binary-search LLM tournament (`WINNERS_CIRCLE = 10`) | `data/result/candidates_processed.parquet`, `final_report.json` |
| `7` | `src/auditor.py` | Combines Phase 5 facts with Phase 6 battle logs into executive selection rationales | `data/result/enriched_report.json` |
| `8` | `src/datapack.py` | Exports qualified shortlist plus scouted pool as a spreadsheet-friendly CSV | `data/result/Client_Data_Pack.csv` |
| `9` | `src/designer.py` | Renders the shortlist into a formatted multi-page PDF report | `data/result/Shortlist_Dossier.pdf` |
| `r` | `main.py` | Prompts for `RESET` confirmation, then wipes `data/resumes/`, `data/quarantine/`, and `data/result/` | — |
| `q` | `main.py` | Exits the Control Tower CLI | — |

> [!TIP]
> You can also chain steps in one input (e.g., typing `134` at `Option:` triggers Options `1`, `3`, and `4` in order because `main.py` checks `if "<n>" in choice:`).

### Configuring `battle_sheet.json`

Edit `data/job_data/battle_sheet.json` before running Options `3`–`7`:

- `role` & `location_preference`: Target title and geography fed into the judge prompt.
- `summary_for_vector_search`: Dense paragraph used by `SmartScout` and `ReRanker`.
- `must_haves` & `deal_breakers`: Hard criteria enforced as `-10.0` / `-15.0` penalties in `ReRanker` and disqualification rules in `Masquerade`.
- `keywords_for_scan`: Anchor keywords for `SmartScout` filtering and regex skill extraction.
- `nice_to_haves` & `cultural_vibe`: Bonus scoring terms in `ReRanker`.

## System Architecture

```mermaid
flowchart TD
    rawDir["data/resumes/ (.pdf, .docx, .txt)"] --> extractor["1. ResumeExtractor (MD5 dedupe)"]
    extractor -->|"image / empty PDF"| oracle["2. VisionOracle (VLM rescue)"]
    extractor --> scout["3. SmartScout (all-MiniLM-L6-v2)"]
    oracle --> scout
    scout --> reranker["4. ReRanker (ms-marco-MiniLM-L-6-v2)"]
    reranker --> masquerade["5. Masquerade (PII mask & Playwright)"]
    masquerade --> colosseum["6. Colosseum (Binary-Search Tournament)"]
    colosseum --> auditor["7. Auditor (Executive Rationale)"]
    auditor --> exports["8. Client_Data_Pack.csv / 9. Shortlist_Dossier.pdf"]
```
*Nine-phase pipeline orchestrated by `AgencyControl` in `main.py`, persisting intermediate Parquet checkpoints inside `data/result/`.*

## Hybrid Engine & Failover Flow

```mermaid
sequenceDiagram
    participant P as Pipeline Module
    participant E as Engine
    participant G as Gemini Cloud
    participant L as LocalEngine Ollama
    P->>E: think with prompt text
    alt Token budget below 800000 and API key valid
        E->>G: generate_content JSON mode
        G-->>E: JSON response and token usage
        E->>E: Lock and update data/usage_log.json
    else Missing key, budget hit, or retries exhausted
        E->>L: generate via localhost 11434
        L-->>E: Cleaned JSON response
    end
    E-->>P: Parsed dict result
```
*Thread-safe token accounting (`TOKEN_LIMIT = 800000`) and automatic failover from `gemini-flash-latest` to local `llama3` (`src/engine.py`, `src/backup_engine.py`).*

## Key Engineering Features & Guardrails

- **Content-Hash Deduplication & VLM Rescue:** `ResumeExtractor` hashes file bytes with MD5 to eliminate renamed duplicates and falls back from `pymupdf4llm` Markdown to raw PyMuPDF text; `VisionOracle` renders quarantined PDFs to JPEG for multimodal OCR via `gemini-flash-lite-latest` (`src/extractor.py`, `src/oracle.py`).
- **Anti-Keyword-Stuffing Scout:** `SmartScout` pairs `all-MiniLM-L6-v2` cosine similarity with an anchor-keyword gate and a spaCy POS density audit that halves scores when noun/proper-noun share exceeds 40% (`src/scout.py`).
- **Cross-Encoder Precision & Deal-Breaker Penalties:** `ReRanker` scores candidates with `cross-encoder/ms-marco-MiniLM-L-6-v2`, applies ROI/metric and culture-vibe bonuses, and subtracts `-10.0` per missing must-have entity and `-15.0` for violated explicit deal-breakers (`src/reranker.py`).
- **Live Portfolio Verification & PII Masking:** `Masquerade` runs headless Playwright via `FactChecker` to scrape non-social candidate links (up to 5,000 chars) and masks name, phone, and location into `CANDIDATE_<id>` / `{PHONE.}` / `{LOCATION.}` tokens—optionally executing PII extraction locally when `PRIVACY_MODE=True` (`src/masquerade.py`).
- **Binary-Search Tournament & Risk Purge:** `Colosseum` disqualifies `High` risk entries before running 1v1 binary-search LLM comparisons to place finalists into a capped `WINNERS_CIRCLE = 10` (`MAX_TOURNAMENT_SIZE = 50`) (`src/colosseum.py`).
- **Context-Window Sandwiching:** `LocalEngine.think_sandwich` splits oversized resumes into overlapping chunks fitting Ollama's `4096`-token context and synthesizes partial verdicts into one JSON decision (`src/backup_engine.py`).

## Benchmarks / Evaluation Results

Recorded from a synthetic chaos-test run generated by `resume_gen.py` (`n=21` candidates across 5 adversarial archetypes evaluated against `data/job_data/battle_sheet.json`, saved in `data/result/enriched_report.json`).

| Archetype | Count | Rank Range | Avg Match Score (Min to Max) | High Risk | Medium Risk | Low Risk |
|---|---:|---:|---:|---:|---:|---:|
| `Alpha` (target profile) | 5 | 1–5 | -14.10 (-14.26 to -13.94) | 1 | 3 | 1 |
| `Ghost` (missing contact) | 3 | 11–13 | -43.22 (-43.25 to -43.17) | 0 | 1 | 2 |
| `Trap` (90-day notice) | 5 | 6–14 | -47.36 (-47.41 to -47.29) | 5 | 0 | 0 |
| `Glitch` (malformed contact) | 3 | 7–16 | -57.00 (-57.13 to -56.81) | 0 | 3 | 0 |
| `Hopper` (short tenures) | 5 | 17–21 | -58.33 (-58.35 to -58.32) | 1 | 4 | 0 |

All `5/5` target `Alpha` candidates placed in ranks `#1–#5` with a **+29 point** mean score separation over the next-highest archetype, and `5/5` `Trap` (90-day notice) profiles were flagged `High` risk.

> [!NOTE]
> **Live Forensic Catch (`Alpha Candidate 4`):** In `data/result/enriched_report.json`, Playwright scraped `https://github.com/torvalds` and flagged `Alpha Candidate 4` as `High` risk (`Contradictions Found, Identity Mismatch`) after detecting that the GitHub profile belonged to Linus Torvalds while the resume claimed employment at Uber/Zomato/Swiggy.

## Key Engineering Decisions & Trade-Offs

- **Binary-Search Tournament Over Absolute 1–100 Scoring:** LLMs are notoriously noisy at assigning calibrated standalone scores across candidates; pairwise 1v1 comparisons reduce ranking to $O(n \log k)$ relative decisions anchored against the current Top-10 gatekeeper.
- **Multi-Stage Funnel Over Direct LLM Screening:** Running MD5 dedupe → MiniLM bi-encoder (25% cut) → MS-MARCO cross-encoder (`MAX_TOURNAMENT_SIZE = 50`) avoids sending hundreds of irrelevant resumes to Playwright scraping and LLM calls.
- **Cloud-First With Local Ollama Failover:** Using `gemini-flash-latest` with strict JSON mode keeps throughput high (`ThreadPoolExecutor(max_workers=5)`), while automatic fallback to local `llama3` protects against quota exhaustion, outages, and GDPR-sensitive workloads.
- **Parquet Checkpoints Between Every Phase:** Persisting intermediate files (`candidates.parquet`, `candidates_scouted.parquet`, `candidates_reranked.parquet`, `candidates_processed.parquet`) makes any single phase resumable and inspectable via `peek_data.py`.

## Known Limitations

> [!WARNING]
> - **Duplicate `Unqualified` Rows in `Client_Data_Pack.csv`:** `DataPackGenerator._merge_unqualified` joins against a `full_name` column that is absent in `candidates_scouted.parquet`, so all 21 qualified candidates are also appended again as `Unqualified` rows (`src/datapack.py`).
> - **Inconsistent `Ghost` Risk Classification:** In the recorded synthetic run, `0/3` `Ghost` profiles (missing email/phone) were escalated to `High` risk (`2 Low`, `1 Medium`) despite the explicit deal-breaker rule in `battle_sheet.json`.
> - **Quarantine Control-Flow Bug in `ResumeExtractor.run`:** The `quarantined += 1; continue` statements sit inside the `except` block after `_quarantine_file`, so unreadable PDFs (`<50` chars) that move cleanly can still fall through unless an `"error"` method flag is set (`src/extractor.py`).
> - **No Automated Test Suite or Pinned Lockfile:** There is no `tests/` directory, CI workflow, or `LICENSE` file, and `requirements.txt` lists unpinned package names.

## Repository Structure

```text
llm-resume-ranker/
├── main.py                       # 9-phase AgencyControl interactive CLI
├── resume_gen.py                 # Synthetic adversarial resume generator
├── peek_data.py                  # Terminal inspector for candidates_reranked.parquet
├── requirements.txt              # Unpinned dependency list
├── data/
│   ├── job_data/battle_sheet.json
│   ├── prompts/
│   │   ├── job_description.txt
│   │   └── judge_ranker.txt
│   ├── resumes/                  # Drop input .pdf, .docx, .txt resumes here (untracked local files)
│   ├── result/                   # Parquet checkpoints, JSON reports, CSV, PDF dossier
│   └── usage_log.json            # Daily token budget counter
└── src/
    ├── engine.py                 # Gemini cloud client + thread-safe token limiter
    ├── backup_engine.py          # Ollama local client + sandwich context slicer
    ├── extractor.py              # MD5 dedupe + PyMuPDF4LLM / DOCX / TXT parser
    ├── oracle.py                 # VLM OCR rescue for quarantined files
    ├── scout.py                  # MiniLM bi-encoder + spaCy density audit
    ├── reranker.py               # MS-MARCO Cross-Encoder + deal-breaker penalties
    ├── masquerade.py             # Playwright FactChecker + PII masking
    ├── colosseum.py              # Risk purge + binary-search LLM tournament
    ├── auditor.py                # Enriched JSON report & rationale generator
    ├── datapack.py               # CSV exporter (Client_Data_Pack.csv)
    └── designer.py               # fpdf2 PDF dossier builder (Shortlist_Dossier.pdf)
```

## Verification / Running Tests

No automated `pytest` suite or CI workflow is currently included. You can inspect saved pipeline outputs or run the synthetic stress-test generator locally:

```bash
# Inspect top 5 rows of candidates_reranked.parquet
python peek_data.py

# Generate synthetic adversarial resumes into data/resumes/
python resume_gen.py
```
