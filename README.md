# PQC Migration Governance Copilot

Expert governance advisor for post-quantum cryptography (PQC) migration. Helps boards, CISOs, and risk committees assess readiness, design crypto inventories, evaluate vendors, model costs, and produce board-ready materials. Based on NIST standards and the 2025–2035 Migration Playbook.

---

Table of contents
- About
- Who this is for
- Key capabilities
- How it works (conceptual)
- Quick start (edit with your repo-specific commands)
- Example workflows and prompts
- Outputs & deliverables
- Security & privacy considerations
- Contributing
- Roadmap
- Credits & references
- License (placeholder)

---

About
This repository contains the assets, templates, and assistant logic (Copilot-style advisor) used to support organizational governance activities for migrating to post-quantum-safe cryptography. The project is designed to translate technical migration requirements into governance-ready assessments, risk profiles, vendor evaluations, cost models, and board-level communications — aligned to NIST guidance and a 2025–2035 migration playbook.

Who this is for
- Boards of Directors and audit/risk committees
- Chief Information Security Officers (CISOs) and security leadership
- Enterprise architecture and crypto teams
- Risk & compliance teams planning PQC migration programs
- Consultants and assessors supporting organizations through PQC migration

Key capabilities
- Governance-focused PQC readiness assessment templates
- Crypto inventory schema and intake templates for discovery
- Vendor evaluation frameworks and scoring rubrics (classical & PQC readiness)
- Cost modeling templates and scenario analysis (transition, dual-stack, replacement)
- Board-ready deliverables: executive summaries, slide decks, decision memos, timelines
- Mapping to NIST publications and migration playbook guidance (references included)
- Prompt templates and assistant flows to generate consistent, auditable outputs

How it works (conceptual)
1. Inputs
   - Crypto inventory: systems, protocols, keys, algorithms, lifetime requirements
   - Business constraints: data retention, regulatory requirements, critical timelines
   - Vendor data: readiness, roadmap, supported algorithms, migration offerings
   - Risk appetite and business impact categorizations

2. Processing
   - Normalizes inventory into a canonical schema
   - Applies policy rules derived from the migration playbook and NIST guidance
   - Runs vendor scoring and cost-scenario computations
   - Produces governance artifacts (executive summary, action plan, board slide deck)

3. Outputs
   - Prioritized remediation list, replacement/dual-stack plan, recommended timelines
   - Cost projections per scenario with assumptions & sensitivity analysis
   - Board-ready one-pager + slide templates + talking points
   - Audit trail of assumptions, inputs, and decision rationale

Quick start (placeholder — update with repository-specific commands)
This section should be customized to match the repository contents. Example skeleton:

Prerequisites
- Python 3.10+ (if the project includes Python)
- Node 16+ (if the project includes front-end tooling)
- API keys: (LLM provider) — set securely as environment variables

Install
- Example: pip install -r requirements.txt

Run (examples)
- Example: python run_assistant.py --inventory path/to/inventory.csv --output reports/
- Example: node ./app/start.js

Notes
- Replace the placeholders above with the actual entrypoints, package manager commands, and environment variables present in this repository.

Example workflows & prompt templates
- Governance readiness prompt:
  "You are an expert governance advisor. Given the following inventory and business constraints, produce a one-page executive summary with a recommended migration priority list and a proposed roadmap for the next 36 months."

- Vendor evaluation prompt:
  "Score vendor X across readiness categories: crypto agility, PQC roadmap, interoperability, performance impact, support model. Provide a short justification for each score and recommended negotiation points."

- Cost modeling prompt:
  "Create three cost scenarios (low, baseline, high) for migrating TLS endpoints in scope N, including labor, vendor fees, and testing. List assumptions and confidence levels."

Outputs & deliverables (examples)
- Executive summary (1 page)
- Board slide deck (10–15 slides) with visuals and recommended decisions
- Detailed migration backlog & timeline per system
- Cost scenario workbook (spreadsheet-compatible)
- Vendor scorecards and recommended contract clauses
- Compliance mapping to relevant standards (NIST SP 800-131 revisions, etc.)

Security & privacy considerations
- Treat all inventories and vendor data as sensitive. Do not commit secrets to the repository.
- Use provided templates to collect anonymized metadata where possible.
- If the assistant uses an external LLM, ensure provider terms and data handling meet your organization’s policy; prefer on-prem or private model deployments when handling confidential inventories.
- Maintain an audit log of inputs and generated outputs for traceability and risk assessment.

Limitations & disclaimers
- This repository provides governance guidance and templates, not legal or regulatory advice.
- Outputs are only as accurate as the inputs and assumptions provided. Review and domain expert validation are required.
- PQC standards and recommendations evolve: keep references and rules updated as NIST or other authorities publish new guidance.

Contributing
- Please open an issue or pull request for improvements.
- Contribute new templates, vendor rubrics, or updated mappings to the latest NIST publications.
- Include tests or example data for new templates to show expected behavior.

Roadmap (examples to customize)
- Add automated inventory ingestion connectors (CMDB, asset management systems)
- Add interactive cost modeling UI and scenario comparison tool
- Add formal unit tests and CI for template generation
- Integrate private LLM orchestration for on-prem deployments

References & acknowledgements
- NIST publications on post-quantum cryptography (see official NIST site)
- Migration Playbook (2025–2035) — organizational playbook that informed templates
- Contributors and domain experts (add names/institutions here)

License
- (Please add a LICENSE file or choose an open source license. Recommended: Apache-2.0 or MIT depending on governance preferences.)

Contact
- Repo owner: @TanyaMatanda
- For governance methodology questions, open an issue or add a discussion.