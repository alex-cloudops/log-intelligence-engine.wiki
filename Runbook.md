# Runbook

> NOC-style operational procedures for triaging, investigating, and escalating log intelligence findings produced by `log-intelligence-engine`.

---

## Health Status Response Procedures

### LIE-001 — CRITICAL Health Status

**Trigger:** Error rate exceeds `error_rate_percent` threshold (default: 10%)

**Severity:** HIGH

**Initial Response:**
1. Open `logs/output/report.json`
2. Navigate to the `details` section for the flagged file
3. Review `top_issues` — identify the most frequent error patterns
4. Determine if errors are:
   - **Concentrated** — Same error repeating (likely single root cause)
   - **Distributed** — Many different errors (likely systemic issue)

**If Concentrated Errors:**
1. Extract the repeating error message
2. Search the full log for that pattern:
```bash
   Select-String -Path logs\input\your-file.log -Pattern "YOUR ERROR PATTERN"
```
3. Note the timestamps — is this a sudden spike or gradual increase?
4. Escalate to the owning team with error pattern and timestamp range

**If Distributed Errors:**
1. Review the full `level_counts` breakdown
2. Cross-reference with recent deployments or infrastructure changes
3. Escalate immediately — distributed errors often indicate a systemic failure

**Escalation Trigger:** Any CRITICAL health status requires escalation within 15 minutes

---

### LIE-002 — DEGRADED Health Status

**Trigger:** Warning rate exceeds `warning_rate_percent` threshold (default: 25%)

**Severity:** MEDIUM

**Initial Response:**
1. Open `logs/output/report.json`
2. Review warning rate and level counts in `summary`
3. Search for warning patterns in the source log:
```bash
   Select-String -Path logs\input\your-file.log -Pattern "WARN|WARNING|TIMEOUT|RETRY"
```
4. Identify if warnings are:
   - **Timeout related** — Network or service latency issues
   - **Retry related** — Intermittent connectivity or resource contention
   - **Deprecation related** — Non-urgent, schedule remediation

**If Timeout/Retry Warnings:**
- Check network and dependent service health
- Review if warning rate is trending up or stable
- Escalate if warning rate is increasing over consecutive runs

**If Deprecation Warnings:**
- Log a ticket for remediation
- No immediate escalation required

---

### LIE-003 — HEALTHY Status with Elevated Error Count

**Trigger:** Health status is HEALTHY but `top_issues` in report contains ERROR entries

**Severity:** LOW — Monitor

**Response:**
1. Review error count vs. total entries — is 0.17% acceptable for this system?
2. Determine if errors are expected (known benign errors) or unexpected
3. If unexpected, investigate even at low rates — early detection prevents escalation

---

## Operational Procedures

### Running a Scheduled Log Analysis

For recurring log analysis establish a consistent procedure:

1. Drop latest log files into `logs/input/`
2. Run the engine:
```bash
   python main.py
```
3. Review terminal output for immediate health status
4. Open `logs/output/report.json` for full intelligence report
5. Archive report with timestamp:
```bash
   copy logs\output\report.json logs\output\report-2026-03-07.json
```
6. Document findings in incident log if health status is not HEALTHY

---

### Comparing Reports Across Runs

To identify trends across multiple runs maintain dated report archives:
```
logs/output/
├── report-2026-03-05.json
├── report-2026-03-06.json
├── report-2026-03-07.json
└── report.json  ← always the latest run
```

Compare error rates across dates to identify:
- Improving trends — error rate decreasing over time
- Degrading trends — error rate increasing over time
- Sudden spikes — isolated incident vs. ongoing issue

---

### Adding a New Log Source

When onboarding a new log source to the engine:

1. Obtain a sample of the log file
2. Place it in `logs/input/`
3. Run the engine and review parse rate:
```
   Parsing: new-source.log
     → 8500/10000 lines parsed
```
4. If parse rate is below 80%, review the log format against the regex pattern in `parser.py`
5. If custom keywords are needed, add them to `config/config.ini` under `[classifier]`
6. Document the new log source and its expected health baseline

---

### Updating Classification Keywords

When new error patterns are identified in production:

1. Note the exact keyword or phrase appearing in logs
2. Determine appropriate severity level
3. Add to `config/config.ini`:
```ini
   [classifier]
   critical_keywords = CRITICAL,FATAL,EXCEPTION,TRACEBACK,YOURNEWKEYWORD
```
4. Re-run the engine against recent logs to validate classification
5. Document the keyword addition and the reason for it

---

## Escalation Matrix

| Condition | Severity | Action |
|---|---|---|
| CRITICAL health status | HIGH | Investigate immediately, escalate within 15 min |
| DEGRADED health status, stable | MEDIUM | Investigate, monitor trend |
| DEGRADED health status, worsening | HIGH | Escalate immediately |
| HEALTHY with known benign errors | LOW | Document, no escalation |
| HEALTHY with unexpected errors | MEDIUM | Investigate error pattern |
| Parse rate below 80% | MEDIUM | Review log format, update parser |
| Engine fails to run | HIGH | See Troubleshooting, restore service |

---

## Post-Analysis Documentation

After every non-HEALTHY finding document the following:

- **Run timestamp** — When was the analysis performed
- **Log file analyzed** — Which file(s) were processed
- **Health status** — CRITICAL or DEGRADED
- **Error/Warning rate** — Exact percentages from report
- **Top issue patterns** — What errors/warnings dominated
- **Root cause** — If identified
- **Action taken** — Investigation steps and outcome
- **Follow-up** — Tickets raised, monitoring adjustments, keyword updates