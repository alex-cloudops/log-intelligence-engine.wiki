# Setup & Configuration

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | 3.8+ | [Download](https://www.python.org/downloads/) |
| Git | Latest | [Download](https://git-scm.com) |

> No AWS account required — this engine runs entirely locally.

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Alex-CloudOps/log-intelligence-engine.git
cd log-intelligence-engine
```

### 2. Create Virtual Environment
```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Verify Installation
```bash
pip list
```

You should see `colorama` and `python-dateutil` in the list.

---

## Preparing Log Files

Place log files you want to analyze in the `logs/input/` directory.

**Supported formats:**
- `.log`
- `.txt`

**Supported log styles:**
- Apache/Nginx access logs
- Syslog format
- Application logs with level markers (INFO, ERROR, WARNING, etc.)

> The engine will process every supported file found in `logs/input/` in a single run.

---

## Configuration Reference

All engine behavior is controlled via `config/config.ini`.
```ini
[engine]
log_input_dir = logs/input
log_output_dir = logs/output
supported_formats = .log,.txt

[thresholds]
error_rate_percent = 10
warning_rate_percent = 25
anomaly_window_seconds = 60

[classifier]
critical_keywords = CRITICAL,FATAL,EXCEPTION,TRACEBACK
error_keywords = ERROR,FAILURE,FAILED
warning_keywords = WARN,WARNING,TIMEOUT,RETRY

[reporting]
report_format = json
report_output = logs/output/report.json
```

### Configuration Options

#### `[engine]`
| Key | Description | Default |
|---|---|---|
| `log_input_dir` | Directory to scan for log files | `logs/input` |
| `log_output_dir` | Directory for output files | `logs/output` |
| `supported_formats` | Comma-separated file extensions | `.log,.txt` |

#### `[thresholds]`
| Key | Description | Default |
|---|---|---|
| `error_rate_percent` | Error rate that triggers CRITICAL health status | `10` |
| `warning_rate_percent` | Warning rate that triggers DEGRADED health status | `25` |
| `anomaly_window_seconds` | Time window for anomaly detection (roadmap) | `60` |

#### `[classifier]`
| Key | Description | Default |
|---|---|---|
| `critical_keywords` | Comma-separated keywords that trigger CRITICAL | `CRITICAL,FATAL,EXCEPTION,TRACEBACK` |
| `error_keywords` | Comma-separated keywords that trigger ERROR | `ERROR,FAILURE,FAILED` |
| `warning_keywords` | Comma-separated keywords that trigger WARNING | `WARN,WARNING,TIMEOUT,RETRY` |

#### `[reporting]`
| Key | Description | Default |
|---|---|---|
| `report_format` | Output format | `json` |
| `report_output` | Report file path | `logs/output/report.json` |

---

## Adding Custom Keywords

To classify domain-specific log patterns, add keywords to the appropriate list in `config.ini`:
```ini
[classifier]
critical_keywords = CRITICAL,FATAL,EXCEPTION,TRACEBACK,OUTOFMEMORY,SEGFAULT
error_keywords = ERROR,FAILURE,FAILED,REFUSED,UNREACHABLE
warning_keywords = WARN,WARNING,TIMEOUT,RETRY,SLOWQUERY,DEPRECATED
```

No code changes required — the classifier reads keywords directly from config on every run.

---

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `colorama` | 0.4.6 | Terminal color output |
| `python-dateutil` | 2.9.0 | Flexible date/timestamp parsing |