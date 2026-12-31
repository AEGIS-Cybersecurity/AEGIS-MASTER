# Contract versioning

Contracts are versioned interfaces between independently operable products. A version must be traceable to the owning product, the documented schema and the decision or review that approved its use.

Initial compatibility principles:

- Treat published contract versions as promises to consumers.
- Prefer additive and backward-compatible changes.
- Treat removed fields, incompatible type changes and changed meanings as breaking changes.
- Document deprecation and migration expectations before removing a contract version.
- Validate consumer compatibility with reproducible tests.
- Record security, ownership and lifecycle assumptions in the contract documentation.

The exact release, URL, header or package versioning mechanism remains a product and contract design decision. No real contract is accepted by this guidance alone.
