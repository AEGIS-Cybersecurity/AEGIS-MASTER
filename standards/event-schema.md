# Event schema evolution

Asynchronous events should be described with AsyncAPI and their JSON payloads with JSON Schema. Event documentation should identify the producer, consumers, purpose, schema version and compatibility expectations.

Initial conventions:

- Prefer additive, backward-compatible changes where consumers can safely ignore new fields.
- Treat removal, semantic change and incompatible type changes as breaking changes.
- Keep event names, identifiers, timestamps and correlation information consistent with the approved identity conventions.
- Validate representative payloads against the published schema.
- Do not create event channels or payloads here before product requirements and ownership are approved.

No real AEGIS product event schema is defined by this foundation.
