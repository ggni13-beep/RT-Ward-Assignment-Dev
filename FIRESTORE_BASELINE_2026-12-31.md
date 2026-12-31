# Firestore areas baseline — 2026-12-31

## Verification source

User-exported read-only JSON from the live Firebase project:
- Project ID: rt-ward-assignment
- Collection: areas
- Documents individually read: W1, W2, W3, W4
- Export errors: none

This snapshot is a point-in-time baseline. It does not establish the state of other collections.

## Verified documents

| Document ID | area_name | floors | staff_codes |
|---|---|---|---|
| W1 | W1 | ["14F"] | [] |
| W2 | W2 | ["7F", "8F", "9F"] | [] |
| W3 | W3 | ["5F", "6F", "11F", "13F"] | [] |
| W4 | W4 | ["西址", "12F", "15F"] | [] |

## Verified schema

- area_name: string
- floors: string array
- staff_codes: string array
- No additional fields were present in the exported documents.
- All four documents were successfully read; errors object was empty.

## Migration safeguards

1. Do not delete or recreate the existing W1–W4 documents.
2. Preserve the current floors arrays exactly when introducing a separate floors collection.
3. The current staff_codes arrays are empty in this snapshot. New implementation must still preserve any staff_codes subsequently added; never assume they remain empty.
4. Do not publish new Firestore Rules or change live Firestore data as part of a GitHub-only commit.
5. Treat W1–W4 document IDs as stable identifiers for the initial migration. Display area codes may later change in fields without renaming document IDs.
6. This snapshot does not verify admins, auditLogs, or any other collection.

## Next implementation stage

Implement a backward-compatible development-branch UI and data model:
- Read existing W1–W4 documents individually to remain compatible with current Firestore Rules.
- Display legacy floors arrays when no separate floor records are available.
- Separate area, floor, schedule, and exception management in the application model.
- Use atomic writes for data changes and audit records.
- Keep all changes on development/dynamic-wards-rounds until reviewed.
