# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.12 | 0.08 | 1.00 | 947 | 14468 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1918 | 13706 | live |
| base-sql-few | sql | few | 0.26 | 0.15 | 0.67 | 471 | 1971 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.95 | 1.00 | 1055 | 3450 | live |
| adapted-sql-few | sql | few | 0.43 | 0.40 | 1.00 | 471 | 1181 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.95
 },
 "tokens_per_solved": {
  "base_best": 13706,
  "adapted": 3450
 },
 "regression": {
  "contract": "sql",
  "base": 0.15,
  "adapted": 0.4,
  "delta": 0.25
 }
}
```
