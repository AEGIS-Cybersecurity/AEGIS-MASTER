# API versioning

HTTP API contracts should be documented with OpenAPI and must identify their owning product, compatibility expectations and version. A contract change must be reviewed for consumers before it is described as compatible.

Initial conventions:

- Treat a published contract version as an interface promise.
- Make breaking changes explicit and require a migration or a new compatible version.
- Keep deprecated versions documented until their removal is approved and communicated.
- Record authentication, authorisation, error and sensitive-data behaviour in the approved contract rather than relying on tribal knowledge.

The exact URL, header or package versioning mechanism is a product and contract design decision; this document does not silently choose one.
