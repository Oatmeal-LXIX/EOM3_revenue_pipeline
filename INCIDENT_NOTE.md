# Incident note: store revenue pipeline

**Your name: Nasir Shakur**
**Date: 03/12/2026**

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

## Faults found

Copy the block below once for every fault you fixed.

### Fault 1

- **Symptom:** After timing out, rerunning the pipeline would add new records to the existing table instead of replacing the old ones.
- **Root cause:** load.py function 'load_table' would append if the table exists instead of replace
- **Fix:** changed the if_exists parameter from 'append' to 'replace'
- **Prevention:** Compare the loaded row count against the transformed DataFrame. This would help detect duplicate records before incorrect figures reach the Streamlit dashboard.

### Fault 2

- **Symptom:** Finance supplied targets for both stores for February, March and April, but none appeared in the report.
- **Root cause:** The clean_targets() function in transform.py had two transformation faults. The store ID extraction was case-sensitive and did not handle hyphens, 
while the date conversion interpreted UK dates incorrectly, causing all target months to become January.
- **Fix:** Standardised store names to uppercase and updated the regular expression to support spaces and hyphens. Added dayfirst=True to the date conversion.
- **Prevention:** Introduce unit tests covering inconsistent store naming formats and UK date formats. Also validate that every expected store/month combination has a matching target before loading the report.

### Fault 3

- **Symptom:** The current function cleans the store names and dates, but it doesn't handle duplicate targets.
- **Root cause:** transform.py clean_targets().
- **Fix:** Sort targets by submission date and use drop_duplicates() on store_id and month, keeping the latest submission.
- **Prevention:** pytest created test_clean_targets_keeps_only_the_latest_submission()

### Fault 4

- **Symptom:** what someone saw, and which message it explains.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 5

- **Symptom:** what someone saw, and which message it explains.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.




## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
(paste here)
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
