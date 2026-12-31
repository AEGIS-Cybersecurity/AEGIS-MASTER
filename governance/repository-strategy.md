# Repository strategy

AEGIS uses a central documentation repository and separate repositories for independently operable products.

## AEGIS-MASTER

AEGIS-MASTER contains ecosystem strategy, architecture, standards, product documentation, governance, integration contracts, decisions and workflows. It does not contain product application source code or product-specific deployment code.

## Product repositories

Each of the ten independent products will eventually have its own GitHub repository, local workspace folder and product-specific `AGENTS.md`. Product repositories own their implementation, product tests and product deployment details.

Products should operate independently and integrate through documented, versioned interfaces. AEGIS NEXUS is the final integration platform, not a reason for products to depend on AEGIS-MASTER at runtime.

## Change workflow

Codex works locally and reports exact changes and validation. The founder reviews, commits and pushes approved changes manually. Repository visibility, remotes, permissions and GitHub settings must not be changed without explicit approval.
