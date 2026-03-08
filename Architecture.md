# Architecture

## Overview

`log-intelligence-engine` is built on a linear pipeline architecture — raw log data flows through four dedicated stages, each owning a single responsibility. The result is a clean, testable, and extensible system that mirrors real-world log intelligence platforms.

---

## Pipeline Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                   log-intelligence-engine                    │
│                                                             │
│  ┌──────────┐   ┌──────────────┐   ┌──────────┐           │
│  │          │   │              │   │          │           │
│  │ parser   │──▶│  classifier  │──▶│ analyzer │           │
│  │          │   │              │   │          │           │
│  └──────────┘   └──────────────┘   └──────────┘           │
│       ▲                                   │                 │
│       │                                   ▼                 │
│  logs/input/                        ┌──────────┐           │
│  *.log, *.txt                       │ reporter │           │
│                                     └──────────┘           │
│                                           │                 │
│                                           ▼                 │
│                                   logs/output/              │
│                                   report.json               │
└─────────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### `parser.py`
The ingestion layer. Reads raw log files from `logs/input/` and extracts structured data from each line using regex pattern matching.

**Supports:**
- Apache/Nginx access logs
- Syslog format
- Application logs with explicit level markers (INFO, ERROR, etc.)
- Custom single-line log formats

**Outputs per file:**
- Total raw lines read
- Total successfully parsed lines
- Array of parsed entry dictionaries

**Each parsed entry contains:**
- `raw` — Original log line
- `ip` — Source IP if present
- `timestamp` — Timestamp if present
- `level` — Detected log level or `UNKNOWN`
- `message` — Parsed message content

---

### `classifier.py`
The intelligence layer. Evaluates each parsed entry and assigns a definitive severity classification.

**Classification priority:**
1. Explicit level marker in log line (`ERROR`, `CRITICAL`, etc.)
2. Keyword scanning against configurable keyword lists
3. Default to `INFO` if no indicators found

**Severity levels:**
| Level | Indicators |
|---|---|
| `CRITICAL` | CRITICAL, FATAL, EXCEPTION, TRACEBACK |
| `ERROR` | ERROR, FAILURE, FAILED |
| `WARNING` | WARN, WARNING, TIMEOUT, RETRY |
| `INFO` | INFO or no indicators |
| `DEBUG` | DEBUG |

> All keyword lists are configurable via `config/config.ini` — no hardcoded values.

---

### `analyzer.py`
The analysis layer. Evaluates classified results at the file level, calculating error rates, warning rates, and an overall health status score.

**Calculates per file:**
- Total entry count
- Level distribution (Counter)
- Error rate percentage (ERROR + CRITICAL / total)
- Warning rate percentage (WARNING / total)
- Health status score

**Health status scoring:**
| Status | Condition |
|---|---|
| `HEALTHY` | Error rate below threshold |
| `DEGRADED` | Warning rate above threshold |
| `CRITICAL` | Error rate above threshold |

> Thresholds are configurable via `config/config.ini`.

---

### `reporter.py`
The output layer. Assembles analysis results into a structured JSON intelligence report and writes it to `logs/output/report.json`.

**Report structure:**
- `generated_at` — UTC ISO timestamp
- `total_files_analyzed` — Count of processed files
- `summary` — Health status and rates per file
- `details` — Top 10 CRITICAL and ERROR entries per file

---

### `config/config.ini`
Single source of truth for all engine behavior.

**Sections:** `[engine]`, `[thresholds]`, `[classifier]`, `[reporting]`

---

## Data Flow
```
1. main.py initializes pipeline
2. parser.py scans logs/input/ for supported file types
3. Each log file is read line by line
4. Regex pattern extracts ip, timestamp, level, message per line
5. classifier.py evaluates each entry — explicit level or keyword scan
6. analyzer.py calculates rates and health status per file
7. reporter.py assembles full intelligence report
8. report.json written to logs/output/
9. Summary printed to terminal
```

---

## Design Principles

- **Linear Pipeline** — Data flows in one direction through four clean stages
- **Single Responsibility** — Each module owns exactly one concern
- **Config-Driven** — All thresholds and keywords controlled via config.ini
- **Extensible** — New parsers, classifiers, or output formats can be added without touching existing modules
- **NOC-Ready** — Output format designed for consumption by dashboards, alerting systems, and human operators