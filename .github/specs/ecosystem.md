# agent-operating-system · The ecosystem's home (`boardroom/0.4`)

Repository: **agent-operating-system**. Possibility, cascaded from the whitepaper (ASISaga/architect-agent `whitepaper/boardroom-whitepaper.md`, §7.1); only the Architect changes it, by a `proposal` issue in ASISaga/architect-agent. This file is complete without the whitepaper, which this repository's Copilot cannot open.

This file defines what agent-operating-system is in Boardroom 5.0: since agents run on Microsoft Foundry, it is the logical home of the generic ecosystem repositories, not a functional component (Shabeer, 2026-12-29; DEC-057).

Binding decisions: DEC-057. Retired: the central dispatcher of the Azure Functions architecture, `aos-dispatcher` (whitepaper §7.1).

---

## 1. Requirements

| Req | Requirement |
|---|---|
| AOS5-1 | The repository runs nothing and deploys nothing of its own: no function app, service, image or workflow that deploys to Azure or Foundry. |
| AOS5-2 | It names each generic ecosystem repository by its current GitHub name, with its role in one line. A generic repository is one not specific to one company, one seat or the Boardroom application; aos-infra, aos-kernel and aos-intelligence are generic. |
| AOS5-3 | It names no retired repository as a member, and no repository by an old name. `aos-dispatcher` is retired. |
| AOS5-4 | It defines no contract, interface or behaviour: each member repository's own specs do. Where this repository describes a member, that member's specs win. |

## 2. Vectors

| ID | Given | Expected |
|---|---|---|
| V-AOS-1 | A reader looks for what runs the Boardroom's turns | Directed to the member that owns it (aos-kernel, through boardroom-orchestration), not to code here (AOS5-4) |
| V-AOS-2 | A member is renamed on GitHub | This repository names the new name (AOS5-2, AOS5-3) |
