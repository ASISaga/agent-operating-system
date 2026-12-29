# Agent Operating System

This repository is the logical home for the ASISaga ecosystem's generic
repositories. It coordinates repository-level documentation and structural
validation; it is not a functional component.

It contains no application, service, image, or Azure/Foundry deployment
workflow. Member repositories own their contracts, interfaces, and behavior.

## Repository scope

- [Ecosystem Possibility](.github/specs/ecosystem.md) — binding statement of
  this repository's role and requirements.
- [Repository What's So](.github/specs/repository.md) — current generic
  repository inventory, repository structure, and audit disposition.
- [Agent system specifications](.github/specs/README.md) — reusable Copilot
  agent, instruction, prompt, skill, and SDD standards.
- [CI](.github/workflows/ci.yml) — checks repository structure and the
  no-runtime/no-deployment invariant.
- [Archived migration plan](docs/archive/implementations/REPOSITORY-SPLIT-PLAN.md)
  — historical record only; not a current architecture or contract.

## License

Apache License 2.0 — see [LICENSE](LICENSE)
