## Data model diff

0 entities added, 0 entities removed, 0 attributes added, 0 attributes removed, 1 attributes modified, 0 relationships changed.

<details><summary>Warnings</summary>

- duplicate key ('', '') in Table Name,Column Name -- kept last occurrence
- duplicate key ('CLAIM_TRANSACTION', 'LOSS_DT') in Table Name,Column Name -- kept last occurrence

</details>

### Diagram

```mermaid
erDiagram
    CLAIM_DETAIL["🟠 CLAIM_DETAIL"] {
        BIGINT CLAIM_DETAIL_KEY PK
        STRING_100 CLAIM_DETAIL_CODE "🟠 MODIFIED Column Data Type: STRING(80) → STRING(100)"
    }
```

### Changes

| Entity | Attribute | Change type | Old | New |
|---|---|---|---|---|
| CLAIM_DETAIL | CLAIM_DETAIL_CODE | 🟠 MODIFIED — Column Data Type | STRING(80) | STRING(100) |
