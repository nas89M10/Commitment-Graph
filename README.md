# Commitment Graph

> **Who promised what, by when, and what depends on what.**

A multi-agent AI system that turns meeting transcripts, minutes and documents into verified commitments, an animated dependency graph, risk warnings and a follow-up email.

**Live demo:** https://commitment-graph-blush.vercel.app/

![Home page] ![alt text](1-home-1.png)

## Contents
[Problem](#problem) · [Features](#features) · [Use cases](#use-cases)  · [How it works](#how-it-works) · [Model](#model) · [Deploy](#deploy-to-vercel) · [API](#api) · [Testing](#testing-and-evaluation) · [Limitations](#limitations)

## Problem
People make promises in meetings, then tasks get forgotten, deadlines slip, or one task silently waits on another. A summary tells you what was said. Commitment Graph shows what must be done and where the plan might break.

## Features
| Feature | What it does |
|---|---|
| Commitment extraction | Separates real promises from vague ideas |
| Evidence check | Code drops any commitment whose quote is not in the source |
| Dependency graph | Animated graph of which task waits on which; cycles are rejected |
| Delay simulation | Make one task late and see the tasks it holds up |
| Risk flags | Unclear owner, missing or past deadline, conflicting deadlines, overload, cycles |
| Cause and effect map | Shows stated "what affects what" links, even when there are no tasks |
| Dashboard | Counts, tasks per owner, risks by severity, deadlines by date |
| Many file types | PDF, Word, Excel, PowerPoint, OpenDocument, images, CSV, HTML, RTF, subtitles, text |
| Outputs | Follow-up email, JSON results, downloadable SVG graph |

## Use cases
| Use case | Typical user | Value | Example |
|---|---|---|---|
| [Central bank / SBP-style minutes](usecases/1-sbp-minutes/README.md) | Policy analyst | Track which department acts after a decision | `data/practice_sets/sbp_1_inflation_review.pdf` |
| [Company board meeting](usecases/2-board-meeting/README.md) | Company secretary | Turn discussion into an action register | `data/practice_sets/board_1_cement_company.xlsx` |
| [Market data releases](usecases/3-market-releases/README.md) | Research desk lead | Plan which work waits for which release | `data/practice_sets/market_2_inflation_day.docx` |
| [Political / policy meeting](usecases/4-policy-meeting/README.md) | Committee researcher | Follow each step of a policy process | `data/practice_sets/policy_1_water_reform.docx` |

All example data is **fictional**. None of it is a real State Bank of Pakistan, company or government record. Use meeting date `2026-12-30` for the practice files.

```mermaid
flowchart LR
  a[Policy analyst] --> u1([Track central bank actions])
  b[Company secretary] --> u2([Build board action register])
  c[Research lead] --> u3([Plan work around data releases])
  d[Committee researcher] --> u4([Follow policy process])
  u1 & u2 & u3 & u4 --> g([Commitment graph])
  g --> r([See risks])
  g --> s([Simulate a delay])
  g --> e([Send follow-up email])
```

## How it works
### Architecture
```mermaid
flowchart LR
  F[PDF, Word, Excel, image, text] -->|read in browser| U[User browser]
  U -->|text, date, code| A[/api/analyze on Vercel/]
  A --> P[Prepare lines and meeting type]
  P --> E[Extractor] --> R[Resolver] --> D[Dependency Builder] --> K[Risk Checker] --> W[Follow-up Writer]
  E & R & D & K & W & C -.-> M[(OpenAI gpt-6-luna)]
  W --> C[Cause-Effect Mapper] --> A --> V[Dashboard and animated graph]
```

### Step by step
```mermaid
flowchart TD
  s1[1. Upload a document or paste text] --> s2[2. Number each line]
  s2 --> s3[3. Extract commitments and ideas]
  s3 --> s4{4. Quote found in cited lines?}
  s4 -- No --> x[Drop it]
  s4 -- Yes --> s5[5. Fill owners and convert dates]
  s5 --> s6[6. Propose dependencies]
  s6 --> s7{7. Creates a cycle?}
  s7 -- Yes --> y[Reject link and report risk]
  s7 -- No --> s8[8. Check risks]
  y --> s8
  s8 --> s9[9. Write email]
  s9 --> s10[10. Map cause and effect]
  s10 --> s11[11. Show dashboard and graphs]
```

### Sequence
```mermaid
sequenceDiagram
  actor User
  participant Web
  participant API
  participant Agents
  participant Model as OpenAI model
  User->>Web: Choose use case, add text
  Web->>API: POST /api/analyze
  API->>Agents: run pipeline
  loop six agents
    Agents->>Model: structured request
    Model-->>Agents: structured answer
  end
  Agents-->>API: verified results
  API-->>Web: JSON
  Web-->>User: Animated graph and dashboard
  User->>Web: Delay a task
  Web-->>User: Highlight held-up tasks
```

### Agents
| # | Agent | Job |
|---|---|---|
| 1 | Extractor | Finds commitments and ideas, with quotes |
| 2 | Resolver | Fills owners and deadlines |
| 3 | Dependency Builder | Proposes links between tasks |
| 4 | Risk Checker | Finds contradictions and hidden blockers |
| 5 | Follow-up Writer | Writes the email opening and closing |
| 6 | Cause-Effect Mapper (website) | Maps stated cause-and-effect links |

Plain Python code, not the AI, verifies quotes, converts dates, rejects cycles and applies the rule-based risk checks.

## Model
| Item | Value |
|---|---|
| Provider | OpenAI |
| Model | `gpt-6-luna` (change with the `CG_MODEL` variable) |
| Reasoning effort | `low` |
| Training | None. The model is called through the API, not trained or fine-tuned here |
| Demo mode | Keyword rules, no AI. Used without an access code or if the AI call fails |

## Tech stack
Python · Pydantic · NetworkX · dateparser · OpenAI API · Vercel serverless functions · HTML, CSS, JavaScript and SVG · pdf.js · JSZip · Tesseract.js

## Folder structure
```
commitment-graph/
├── api/analyze.py      server function
├── public/             dashboard, file reader, samples
├── src/                agents, verification, graph rules, CLI
├── data/               sample and practice files
├── usecases/           one example per use case
├── tests/              code-rule tests
└── docs/               diagrams, screenshots, build order
```

## Deploy to Vercel
1. Run `npx vercel deploy --prod` from the project folder.
2. In the Vercel project settings, add the variables below.
3. Deploy again.

| Variable | Needed for | Meaning |
|---|---|---|
| `OPENAI_API_KEY` | Live mode | Your OpenAI key |
| `APP_CODE` | Live mode | A long access code you choose |
| `CG_MODEL` | Optional | A different model |

Never commit keys or codes to GitHub.

## API
`GET /api/analyze` returns the configured model.

`POST /api/analyze`
```json
{"text": "Ali: I will send the report by Friday.", "date": "2026-12-30", "code": "", "type": "general"}
```
`type` is `general`, `sbp`, `board`, `market` or `policy`. The reply holds `mode`, `model`, `commitments`, `edges`, `risks`, `musings`, `links`, `lines` and `email`.

A commitment looks like this:
```json
{"commitment_id": "C1", "owner": "Ali", "recipient": null, "action": "Send the report",
 "deadline_raw": "Friday", "deadline_iso": "2027-01-01", "priority": "medium", "confidence": 0.9,
 "evidence": [{"quote": "I will send the report by Friday.", "line_start": 1, "line_end": 1}]}
```

## Testing and evaluation
`pytest` checks quote verification, date conversion, cycle rejection and sentence splitting. These tests do not measure AI accuracy.

The project notebook compares the pipeline with a single-prompt baseline using precision, recall, F1, owner accuracy, deadline accuracy and dependency F1. Scores are not reported here; add them only from a **live** run with labels you have checked.

## Privacy and security
- Files are read in the browser; only the extracted text is sent to the server.
- In live mode the text is sent to OpenAI. Do not upload confidential documents.
- Live mode requires an access code, which protects your API credit.

## Limitations
- AI results can be wrong. Check them against the source text.
- Demo mode is rough and mainly understands "I will" and "... will" sentences.
- Only the first 60,000 characters are analysed; files are limited to 25 MB.
- OCR is English only; scanned PDFs are limited to 10 pages.
- Old `.doc`, `.xls`, `.ppt`, audio and video are not supported.
- The delay simulation follows the links; it is not a forecast.

## Future work
Speech-to-text for recordings · calendar and task-tool export · tracking commitments across meetings · more OCR languages · evaluation on a larger labelled set
