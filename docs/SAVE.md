# Save Data and Migration

Runtime storage and save data are separate models. Pools, sparse indices,
entity generations, asset handles, render targets and backend resources are
runtime details and must never be serialized.

## Plain-data document

Define explicit save runes (DTOs) containing only values: numbers, text,
booleans, vectors of DTOs and plain omens when their shape is stable. The
reference `tests/support/reference/save_model.pengu` defines `BuildingRecord` and
`WorldDocument`. A document has a schema version, gameplay fields and
collections; it has no `EntityId`, pool or handle.

Editing goes through CRUD functions returning `bool` or descriptive results:
`create_building`, `update_building`, `delete_building`,
`select_building` and `find_building`. Validation is separate from editing so
callers can test records and whole documents with the same rule set.
`validate_document` returns an empty string for valid data or a message for
the first violation. It checks versions, non-negative wallet, selection
references, positive unique ids, non-empty names and level bounds.

## Versioned JSON envelope

The save envelope stores an explicit integer `version`. The current format is
version 2:

```json
{
  "version": 2,
  "wallet": 750,
  "selected_id": 11,
  "buildings": [
    {"id": 11, "name": "Mine", "x": 3.5, "y": -2.25, "level": 4, "enabled": true}
  ]
}
```

`encode_document` writes the current envelope using `std/json`.
`load_document_text` parses the text, reads the version and dispatches to a
version-specific decoder. It rejects malformed JSON, a missing or non-integer
version and unknown versions rather than guessing.

## Migration

Migrations are explicit decoder functions, not field-name heuristics.
`decode_version_one` accepts the legacy version-1 shape without `wallet`,
`selected_id`, `level` or `enabled`. It applies documented defaults:

- `wallet = 0`;
- `selected_id = 0`;
- `level = 1`;
- `enabled = true`;
- migrated `schema_version = 2`.

After decoding or migration, the document is validated before being returned.
A failed result has `succeeded = false` and an `error_message`; it never
returns a partially accepted document as successful. Migrated saves can be
encoded again in the current format and reloaded. `tests/save_migration.test.pengu`
covers round trips, CRUD, version-1 migration, future versions, malformed JSON,
duplicate ids, invalid selection, negative wallet and missing fields.

## Runtime scene handoff

When loading a save into a live scene, validate the document first, then
reconstruct runtime objects through normal spawn functions. Do not reuse old
`EntityId` values or attempt to map serialized ids directly to registry slots.
Keep gameplay ids in DTOs separate from runtime identities. Deferred runtime
release is handled by the asset table and pool lifecycle contracts, not by
save decoding.
