# Troubleshooting

> Common issues, error messages, and their resolutions for `log-intelligence-engine`.

---

## Installation Issues

### `pip install` fails with permission error

**Error:**
```
ERROR: Could not install packages due to an OSError
```

**Resolution:**
Ensure your virtual environment is activated before installing:
```bash
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
```

---

## Runtime Issues

### Engine runs but produces no output

**Symptoms:** Terminal returns to prompt immediately with no pipeline output

**Resolution:**
1. Verify you are running from the project root directory:
```bash
   cd log-intelligence-engine
   python main.py
```
2. Verify `main.py` contains the correct entry point code
3. Verify the `if __name__ == "__main__":` block is present in `main.py`

> This is a common issue when code is accidentally pasted into the wrong file during setup. Verify `main.py` contains only import statements and the pipeline orchestration block.

---

### No log files found in logs/input/

**Symptoms:**
```
No log files found in logs/input/
```

**Resolution:**
1. Verify log files exist in `logs/input/`
2. Verify file extensions match `supported_formats` in `config.ini`:
```ini
   supported_formats = .log,.txt
```
3. Verify you are running from the project root — relative paths depend on it

---

### Low parse rate

**Symptoms:**
```
Parsing: custom-app.log
  → 3200/10000 lines parsed
```

**Resolution:**
A low parse rate indicates the log format doesn't match the engine's regex pattern. This is expected for highly custom log formats.

Options:
1. Review the log format and compare against the regex in `parser.py`
2. Extend the regex pattern to support the new format
3. Pre-process the log file to normalize it before ingestion

> A parse rate above 80% is generally acceptable for production use.

---

### All entries classified as INFO or UNKNOWN

**Symptoms:** Level breakdown shows only INFO/UNKNOWN despite known errors in logs

**Resolution:**
1. Verify classification keywords in `config.ini` match your log format:
```ini
   [classifier]
   critical_keywords = CRITICAL,FATAL,EXCEPTION,TRACEBACK
   error_keywords = ERROR,FAILURE,FAILED
```
2. Check if your log format uses different severity indicators — add them to the appropriate keyword list
3. Verify keywords are uppercase in config — classifier converts entries to uppercase before scanning

---

### `ModuleNotFoundError`

**Error:**
```
ModuleNotFoundError: No module named 'engine.classifier'
```

**Resolution:**
This is typically caused by a filename typo. Verify all files in the `engine/` folder are named correctly:
```bash
dir engine
```

Expected files:
- `__init__.py`
- `parser.py`
- `classifier.py` ← common typo: `classifer.py`
- `analyzer.py`
- `reporter.py`

If a file is misnamed, rename it:
```bash
ren engine\classifer.py engine\classifier.py
```

---

### `ImportError: cannot import name`

**Error:**
```
ImportError: cannot import name 'parse_all_logs' from 'engine.parser'
```

**Resolution:**
The named function doesn't exist in the module. Common causes:

1. **Wrong code in the file** — Verify `parser.py` contains the `parse_all_logs` function
2. **Code pasted into wrong file** — Check that each module contains only its own code
3. **Syntax error in module** — Run the module directly to check for errors:
```bash
   python -c "from engine.parser import parse_all_logs; print('OK')"
```

---

### Report not generated

**Symptoms:** Engine completes but `logs/output/report.json` is missing

**Resolution:**
1. Verify `logs/output/` directory exists:
```bash
   dir logs
```
2. If missing, create it:
```bash
   mkdir logs\output
```
3. Verify `report_output` path in `config.ini` matches the directory structure

---

### Health status always HEALTHY despite high error count

**Symptoms:** Report shows many errors but health status is HEALTHY

**Resolution:**
Lower the error rate threshold in `config.ini`:
```ini
[thresholds]
error_rate_percent = 5
```

The default threshold of 10% means error rates below 10% score as HEALTHY. Adjust based on your system's expected baseline.

---

## Git & GitHub Issues

### `git push` prompts for password and fails

**Resolution:**
GitHub no longer accepts account passwords over HTTPS. Use a Personal Access Token:
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with `repo` scope
3. Use this token as your password when prompted by git

> ⚠️ Never share your Personal Access Token in chat, email, or any public forum.

---

### Merge conflict after `git pull`

**Resolution:**
```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```