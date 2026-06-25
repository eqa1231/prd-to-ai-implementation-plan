# PRD AI Workflow

PRD AI Workflow is a personal Codex plugin that turns PRDs, requirement documents, delivery lists, and module scopes into AI-executable implementation plans.

It is designed for teams that want an AI agent to **ask the right engineering questions first**, lock the answers, and only then generate implementation plans and coding task cards.

## What It Does

The plugin provides one main skill:

- `$prd-to-ai-implementation-plan`

The workflow is:

```text
Read PRD sources
-> Extract requirements with traceability
-> Audit implementation gaps
-> Ask blocking engineering questions
-> Lock confirmed answers
-> Split full-stack work packages
-> Produce backend/service design
-> Produce frontend/client design
-> Generate AI coding task cards
-> Run quality gates
```

## Key Feature: Question Gate Before Implementation

If the PRD has issues that affect implementation, the skill stops and asks for confirmation before producing coding tasks.

Examples of blocking questions:

- What are the exact status transitions?
- Which roles can see or trigger this action?
- Is this included in the current release scope?
- What is the unique key or idempotency rule?
- What should happen when an approval, payment, sync, import, or external callback fails?

The skill asks in this format:

```text
Q-01=...
Q-02=...
```

After the caller answers, the skill locks the confirmed decisions and continues.

## Supported PRD Languages

The plugin can work with PRDs written in common natural languages, including:

- Chinese
- English
- Japanese
- Korean
- Mixed bilingual documents

The output language follows the user request or the dominant language of the source PRD.

## Supported Technology Stacks

The task-card format is language-agnostic and supports common implementation languages and frameworks:

| Area | Supported examples |
| --- | --- |
| Backend | Java/Spring Boot, Node.js/TypeScript, Python, Go, C#/.NET, PHP, Ruby, Rust, Kotlin |
| Frontend | Vue/TypeScript, Vuexy/Vuetify, React/Next.js, Angular |
| Mobile/client | Swift/iOS, Kotlin/Android, cross-platform clients |
| Data | MySQL, PostgreSQL, SQL Server, Redis, message queues, migrations |
| Architecture | DDD, layered architecture, use-case driven services, repository/persistence adapters |

For Java/Spring DDD projects, it defaults to:

```text
Controller -> Application/Use Case -> Domain -> Repository/Persistence
```

For other languages, it maps the same responsibilities to the project's existing architecture.

## Installation

Install this plugin from the GitHub repository or add it to a Codex marketplace that points to this repository.

For local development, the plugin layout is:

```text
prd-ai-workflow/
  .codex-plugin/
    plugin.json
  skills/
    prd-to-ai-implementation-plan/
      SKILL.md
      references/
        task-card-template.md
        quality-gates.md
```

## Usage

In Codex, ask:

```text
Use $prd-to-ai-implementation-plan to turn ./docs/prd into AI-executable implementation task cards.
```

Or:

```text
把 ./flagship/flagship-prd/7财务管理（p0）整理成 AI 可执行实施计划。
```

## Output

When all blocking questions are resolved, the skill produces:

- implementation scope
- source document inventory
- requirement extraction
- implementation gaps
- confirmed decisions
- full-stack work packages
- backend/service design
- frontend/client design
- AI coding task cards
- dependency and parallelization suggestions
- quality gate report

## Quality Gates

The workflow checks:

- source completeness
- requirement completeness
- engineering question confirmation
- architecture compliance
- frontend/client compliance
- AI task-card executability

If a blocking issue remains unresolved, the skill does not generate coding tasks.

## License

MIT
