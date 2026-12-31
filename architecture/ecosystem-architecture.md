# Ecosystem architecture

AEGIS is organised as independently operable products connected through documented, versioned interfaces. AEGIS-MASTER is the central source for shared documentation and contracts; it is not a runtime service or a product dependency.

## Architectural shape

- Each independent product owns its application source, product tests and deployment details in a separate repository.
- Shared concepts, identifiers, event meanings and contract rules are documented centrally.
- Product integrations are explicit and versioned rather than relying on undocumented internal coupling.
- AEGIS NEXUS is the final integrated platform that can consume approved product capabilities through those contracts.
- Products must retain a useful independent operating boundary when the integrated platform is unavailable.

The details of each product architecture remain pending product discovery and founder approval. This document intentionally does not invent service boundaries, data stores, deployment topology or detection capabilities.
