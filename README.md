# Data Analysis Toolbox — Data Sanitization Demonstration

A small Python example showing DataFrame cleanup and basic masking/removal of selected sensitive columns with Pandas and regular expressions.

## Current implementation

The main implementation is `data_security_core.py`, which defines `DataSecurityShield`:

- Drops columns with exact names from a short restricted-column list (for example, password- or API-key-like column names).
- Applies a simple regular-expression transformation to values in an `email` column.
- Logs whether the sanitization function completed or failed.
- Includes a tiny in-file sample DataFrame when run directly.

## Requirements and run

Python 3.9+ is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python data_security_core.py
```

## Important limitations

This implementation is a learning demonstration, not a production anonymization or compliance framework:

- Column removal is based on exact column names and does not detect all sensitive fields.
- The email regular expression is simplistic and does not provide robust pseudonymization or anonymization.
- The exception path returns the input DataFrame, which means failed sanitization must not be treated as successful protection.
- No automated tests, schema policy, data lineage, reversible-token service, or formal privacy assessment are currently included.

Do not use this code as the sole protection for personal, financial, health, or regulated data. Add schema-aware validation, tested redaction rules, failure-closed behavior, and a documented privacy threat model before any real deployment.

## License

No license file is currently present.