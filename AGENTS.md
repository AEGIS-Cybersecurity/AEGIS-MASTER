# AEGIS-MASTER agent instructions

## Scope

These instructions apply to work performed in AEGIS-MASTER. This repository contains central documentation, architecture, standards, governance, integration contracts and workflows. It must not contain product application source code.

## Decision authority

The founder is the final decision maker for AEGIS. An AI recommendation, draft document or implementation proposal is not founder approval. Do not silently turn a proposal into an accepted architectural, product, security, technology or budget decision.

ChatGPT is responsible for research, education, architecture and technical review. Codex is responsible for approved local implementation, testing, debugging and documentation maintenance. The founder manually reviews, commits and pushes approved changes.

## Before changing files

1. Read this file and the root README.
2. Read the relevant documentation, standards, contracts and decisions.
3. Inspect the current repository state and existing files.
4. Identify whether a material founder decision is missing.
5. State assumptions and proposed decisions explicitly.

If a material decision is missing, explain the alternatives and stop before implementing the decision.

## Repository boundaries

- Keep product application source code, product tests and deployment code in product repositories.
- Keep shared interfaces and schemas in `integration-contracts/` only when their purpose and ownership are documented.
- Do not create product repositories or change GitHub settings from this repository task.
- Do not add paid services or cloud resources without explicit founder approval.

## Security and integrity

- Never store secrets, credentials, tokens or confidential employer or customer information.
- Do not invent security capabilities, product functionality, milestones or test results.
- Use mature libraries and standards; do not invent cryptography.
- Keep security testing authorised and controlled.
- Treat public documentation as potentially visible outside the project.

## Documentation and validation

Documentation must identify whether a statement is confirmed, proposed, assumed, blocked, implemented or tested where that distinction matters. Update affected documentation with an implementation change. Check relative links, directory boundaries, product counts and contradictions before reporting completion.

Report exact files changed, commands executed, actual results, limitations and remaining work. Do not claim a test, build, sync or review occurred unless it actually occurred.

Run [AEGIS_SYNC](workflows/aegis-sync.md) when requested or when a milestone requires reconciliation. AEGIS_SYNC is a deliberate workflow, not an automatic background process.
