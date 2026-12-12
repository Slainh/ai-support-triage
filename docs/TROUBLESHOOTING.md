# Troubleshooting guide

Use the fictional sample tickets when reproducing an issue. Record the Python version, command, expected result and actual result; redact any sensitive information before sharing logs.

| Symptom | Diagnostic step | Expected resolution |
| --- | --- | --- |
| CSV rejected | Check the header for ticket_id, subject, message and nonempty ticket IDs | Correct the CSV and rerun |
| Ollama unavailable | Verify the local service and model; use the default rules engine to isolate the issue | Rules mode works without network access |
| Ollama URL rejected | Use an explicit HTTP loopback origin with a port, such as http://127.0.0.1:11434 | Do not use remote hosts, credentials, paths, redirects or proxies |
| Second import processes zero tickets | Compare the input with the previous run | Unchanged tickets are intentionally skipped |
| Review count seems high | The pending_review summary counts all unreviewed records; requires_review flags sensitive decisions | Inspect exported records before marking them reviewed |
| Database permission error | Use a writable project-local runs directory | Rerun with a fresh demo database |
 
## Regression procedure

1. Run python -m unittest discover -s tests -v.
2. Run the synthetic CSV twice with a fresh database.
3. Confirm six records remain and the second import skips all six.
4. Generate the HTML report and JSONL export.
5. Check that no messages are sent and sensitive requests remain flagged.

This is a local portfolio demonstration, not a production support system.
