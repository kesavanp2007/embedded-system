# Virtual Sensor Interface Specification (Task 01)

- Source schema: `data/raw/data-dictionary.csv`
- Practice input: `data/raw/practice-data.csv` & `data/raw/mock-input.json` (24 records, 6 fields)

| Field | Type | Format / Allowed Values | Units / Meaning | Validation & Fault Rule |
| :--- | :--- | :--- | :--- | :--- |
| `sample_id` | string | `^SAMPLE-\d{4,}$` | Text ID (preserve as text) | Required, unique, non-null |
| `timestamp` | string | ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SSZ`) | UTC event time | Required, valid date-time |
| `sensor` | enum | `voltage`, `current`, `temperature` | Virtual sensor channel | Reject unknown values |
| `value` | number | Finite float/int | Assumed: V, A, °C | Required; no silent NaN fill |
| `threshold` | number | Finite float/int | Same unit as `value` | Required; alert limit |
| `status` | enum | `open`, `closed`, `pending` | `pending` = awaiting review/action | Reject unknown states |

- **Unit assumption:** `data-dictionary.csv` omits units; `voltage` = V, `current` = A, `temperature` = °C for this fictional practice case.
- **Threshold rule:** Flag `value >= threshold` as an exceedance (13/24 rows in practice data).
- **Missing data:** Never silently replace missing or malformed fields.
-
