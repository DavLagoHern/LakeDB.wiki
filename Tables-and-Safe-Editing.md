# Tables and Safe Editing

The table viewer provides server-side pagination, multi-column sorting, parameterized filters, search, column metadata, indexes, foreign keys and DDL.

## Buffered changes

Edit, insert, duplicate or mark rows for deletion. Changes stay in a local buffer until you select **Apply**, so you can inspect the summary and generated SQL or discard the whole batch.

## Safe row identity

Editing is enabled only when LakeDB can identify exactly one row through a primary key or a complete `UNIQUE` index without nullable columns. Otherwise the table remains read-only.

## Conflict detection and rollback

LakeDB starts a transaction, locks each target row and compares its original values. If another user changed it, or a mutation affects anything other than one row, the complete batch is rolled back and the local buffer remains available for review.

Read-only connections block writes and DDL. Dangerous production changes require typing `PRODUCTION` (legacy Spanish installations also accept `PRODUCCION`).
