---
name: architecture-validation
description: Evaluate module ownership, dependency direction, and structural maintainability before structural changes or during architecture review in this web repository.
---

# Architecture Validation

Assess the design of the proposed or implemented change in this repository. Read [Structure guidelines](references/structure.md) to check module placement and dependency boundaries. Create folders only when needed.

- Identify the affected modules and their responsibilities. Check ownership boundaries, dependency direction, and whether the structure keeps responsibilities understandable and maintainable.
- Require proposed and implemented changes to apply the SOLID principles where relevant: Single Responsibility (cohesive responsibilities with one reason to change), Open/Closed (support needed extensions without repeatedly modifying stable logic), Liskov Substitution (implementations preserve the contracts of the abstractions they replace), Interface Segregation (clients depend only on the capabilities they need), and Dependency Inversion (high-level policy depends on abstractions rather than low-level details).
- Assess SOLID in the context of the project's language and design. Recommend concrete changes for applicable violations; avoid speculative abstractions or inheritance introduced solely to satisfy a principle. Explain any principle that is not applicable when it matters to the assessment.
- Ground findings in these SOLID requirements, documented conventions, or consistent codebase patterns. Where none establishes a requirement, label a recommendation as a proposal.
- Keep findings focused on structural concerns. Assess acceptance-criteria coverage separately from structural findings. Automated test results and manual verification are separate evidence; neither follows from directory layout.

**Output.** Findings with a code reference (or proposed module for an unimplemented design), supporting convention or design concern, and practical impact. State when no structural issues were found and identify any limits to the review.
