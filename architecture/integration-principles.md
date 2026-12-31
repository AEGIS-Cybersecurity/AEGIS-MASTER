# Integration principles

1. Integrate products through documented, versioned contracts.
2. Prefer stable APIs and event definitions over direct access to another product's internal storage.
3. Keep contracts explicit about ownership, compatibility and error behaviour.
4. Preserve independent product operation; AEGIS-MASTER must not be a runtime dependency.
5. Use mature standards and libraries rather than inventing cryptography or infrastructure primitives.
6. Start with the simplest architecture that supports the approved requirements; do not introduce microservices or platform infrastructure prematurely.
7. Treat authentication, authorisation, sensitive data handling and auditability as contract concerns that require product-specific design and founder approval.
8. Validate compatibility with reproducible tests and record the evidence.

These are initial ecosystem principles. They do not define a real product contract or approve a specific deployment architecture.
