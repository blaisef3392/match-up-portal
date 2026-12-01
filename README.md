# Match Up Portal

Frontend application for Match Up, providing the interface for organizing games and configuring their rules.

## Current status

This repository currently contains agent instructions and architecture/acceptance guidelines. Application source code, dependency manifests, runtime commands, automated tests, and CI/CD pipelines have not been implemented yet.

Vue is the intended framework, and Playwright is selected for end-to-end testing. Vue 3, TypeScript, Vite, and Vitest with Vue Test Utils remain proposed supporting choices until established by implementation decisions.

## Working locally

Open this repository in its own VS Code window. From its root:

```bash
code --new-window .
```

Read [AGENTS.md](AGENTS.md) before implementation. Local guidance is self-contained; a parent coordination repository or multi-root workspace is not required. Cross-application tasks may also be assigned by the Match Up coordinator, which supplies scope, acceptance criteria, and integration contracts.

Before bootstrapping, establish the remaining stack decisions. Once implemented, document prerequisites, dependency installation, environment configuration, startup commands, and verification commands here. No runnable setup or test commands are available yet.

## Architecture and agent workflows

- [Architecture validation](.agents/skills/architecture-validation/SKILL.md) checks responsibilities, dependency boundaries, and applicable SOLID principles.
- [Structure guidelines](.agents/skills/architecture-validation/references/structure.md) describe the proposed directory layout and module ownership. Create directories only when needed.
- [Sanity check](.agents/skills/sanity-check/SKILL.md) maps acceptance criteria to implementation and verification evidence. Delegated work preserves the coordinator's criteria; direct work establishes criteria from the request.

The proposed request flow is **view → composable or store → service → API client → backend**. Components own presentation; services expose typed API operations; the API client owns transport details. Use only layers that serve a concrete purpose.

Implement against the supplied or documented backend contract. This repository owns its Playwright scenarios and fixtures. Automated results remain separate from manual QA observations.

## Verification and CI/CD

This repository owns its verification scripts and future `.github/workflows/` pipelines. The coordinator's pipeline does not validate or deploy this application.

Run configured checks appropriate to each change and report passed, failed, or unavailable results. Missing services, access, browser tools, or test data block the affected verification. Do not treat automated tests as completed manual verification.

## Git ownership

This application has its own Git history, commits, and remote configuration. Run Git commands from this repository:

```bash
git status
```

Committing or pushing the coordination repository does not include changes here. Keep application code, local agent guidance, and CI/CD changes in this repository.
