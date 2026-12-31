# AEGIS-MASTER

Central architecture, engineering standards, documentation, integration contracts and project coordination for the AEGIS Cybersecurity Technology Ecosystem.

## Purpose

AEGIS-MASTER is the central documentation and engineering-governance repository for AEGIS. It records the ecosystem blueprint, shared architecture, standards, product documentation, integration contracts, decisions and workflows.

AEGIS-MASTER is not a product application repository. Product source code, product-specific tests and product deployment code belong in the separate repositories created for each independent AEGIS product.

## Portfolio

The initial portfolio contains ten independent products:

1. [AEGIS SENTINEL](products/sentinel/README.md) - endpoint protection.
2. [AEGIS WATCHTOWER](products/watchtower/README.md) - network security and network detection and response.
3. [AEGIS VULNERA](products/vulnera/README.md) - vulnerability assessment and management.
4. [AEGIS BREACHLAB](products/breachlab/README.md) - authorised penetration testing.
5. [AEGIS CLOUDGUARD](products/cloudguard/README.md) - AWS and Azure security.
6. [AEGIS APTSHIELD](products/aptshield/README.md) - web application and API security.
7. [AEGIS NEXUS CORE](products/nexus-core/README.md) - SIEM and security event correlation.
8. [AEGIS THREAT INTEL](products/threat-intel/README.md) - threat intelligence.
9. [AEGIS RESPOND](products/respond/README.md) - incident response and SOAR.
10. [AEGIS GOVERN](products/govern/README.md) - governance, risk and compliance.

AEGIS NEXUS is the final integrated platform. It is not an additional independent product in the initial portfolio. Its current documentation belongs in the shared architecture and integration documentation, not in a separate product implementation directory.

## Documentation navigation

- [Governance](governance/README.md) - authority, status, milestones and repository strategy.
- [Strategy](strategy/README.md) - mission, blueprint, portfolio and indicative roadmap.
- [Architecture](architecture/README.md) - ecosystem boundaries, integration principles and AEGIS NEXUS.
- [Products](products/README.md) - initial documentation for the ten independent products.
- [Standards](standards/README.md) - engineering, security, testing and naming conventions.
- [Integration contracts](integration-contracts/README.md) - API, event and schema contract guidance.
- [Decisions](decisions/README.md) - Architecture Decision Records.
- [Workflows](workflows/README.md) - AEGIS_SYNC and documentation review workflows.
- [Templates](templates/) - reusable documentation and product-agent templates.

## Working model

The founder retains final decision authority. ChatGPT supports architecture, research, education and review. Codex performs approved local implementation, validation and documentation maintenance. The founder manually reviews, commits and pushes approved changes.

All material claims in this repository must distinguish planned, proposed, implemented and tested work. The repository currently contains documentation foundations only; it does not claim that any product capability has been implemented.
