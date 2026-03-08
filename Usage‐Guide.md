# Usage Guide

## Running the Engine

Ensure your virtual environment is active and log files are placed in `logs/input/` before running.
```bash
python main.py
```

---

## Understanding the Output

The engine prints a real-time progress summary to the terminal as it processes each stage of the pipeline.

### Sample Output — Healthy Logs
```
==================================================
  LOG INTELLIGENCE ENGINE
==================================================

📂 Parsing log files...
Looking for logs in: D:\projects\log-intelligence-engine\logs\input
Parsing: sample.log
  → 10000/10000 lines parsed

🔍 Classifying log entries...

📊 Analyzing patterns...

📊 Analysis: sample.log
   Total entries : 10000
   Health status : HEALTHY
   Error rate    : 0.17%
   Warning rate  : 0.00%
   Level breakdown: {'INFO': 9983, 'ERROR': 17}

📄 Generating intelligence report...
📄 Report written to: logs/output/report.json

==================================================
  ✅ COMPLETE — 1 file(s) analyzed
==================================================
```

---

## Health Status Meanings

| Status | Meaning | Action |
|---|---|---|
| `HEALTHY` | Error rate below threshold | No action required |
| `DEGRADED` | Warning rate above threshold | Review warning patterns |
| `CRITICAL` | Error rate above threshold | Immediate investigation required |

---

## Reading the Intelligence Report

After every run a structured JSON report is written to `logs/output/report.json`.

### Report Structure
```json
{
    "generated_at": "2026-03-07T13:00:00+00:00",
    "total_files_analyzed": 1,
    "summary": [
        {
            "file": "sample.log",
            "health_status": "HEALTHY",
            "total_entries": 10000,
            "error_rate": 0.17,
            "warning_rate": 0.00,
            "level_counts": {
                "INFO": 9983,
                "ERROR": 17
            }
        }
    ],
    "details": [
        {
            "file": "sample.log",
            "top_issues": [
                {
                    "raw": "192.168.1.1 - ERROR Failed to connect to database",
                    "level": "ERROR",
                    "classified_level": "ERROR",
                    "message": "Failed to connect to database"
                }
            ]
        }
    ]
}
```

### Report Sections

**`summary`** — High level health overview per file:
- `health_status` — HEALTHY, DEGRADED, or CRITICAL
- `error_rate` — Percentage of ERROR + CRITICAL entries
- `warning_rate` — Percentage of WARNING entries
- `level_counts` — Full breakdown by classification level

**`details`** — Top 10 ERROR and CRITICAL entries per file:
- Raw log line
- Detected and classified severity level
- Parsed message content

---

## Processing Multiple Log Files

Drop multiple files into `logs/input/` and the engine processes them all in a single run:
```
logs/input/
├── app-server.log
├── web-server.log
└── database.log
```

Each file gets its own summary and details section in the report.

---

## Adjusting Health Thresholds

Control what constitutes CRITICAL or DEGRADED health in `config/config.ini`:
```ini
[thresholds]
error_rate_percent = 10
warning_rate_percent = 25
```

Lower thresholds for stricter health scoring:
```ini
error_rate_percent = 5
warning_rate_percent = 10
```

---

## Adjusting Classification Keywords

Add domain-specific keywords to improve classification accuracy:
```ini
[classifier]
critical_keywords = CRITICAL,FATAL,EXCEPTION,TRACEBACK,OUTOFMEMORY
error_keywords = ERROR,FAILURE,FAILED,REFUSED,UNREACHABLE
warning_keywords = WARN,WARNING,TIMEOUT,RETRY,SLOWQUERY
```

Changes take effect immediately on the next run — no code changes required.

---

## Output Files

| File | Location | Description |
|---|---|---|
| Intelligence Report | `logs/output/report.json` | Full JSON analysis report |

> Note: `logs/input/` and `logs/output/` are excluded from Git via `.gitignore` — log files and reports are not committed to the repository.