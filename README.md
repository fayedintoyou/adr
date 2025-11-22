# ADR Generation System

A two-stage LLM pipeline for extracting architectural decisions from codebases and generating Architecture Decision Records (ADRs).

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Stage 1: Decision Graph Extraction](#stage-1-decision-graph-extraction)
  - [Core Prompt Template](#core-prompt-template)
  - [Decision Graph JSON Schema](#decision-graph-json-schema)
- [Stage 2: ADR Generation](#stage-2-adr-generation)
  - [ADR Generator Prompt](#adr-generator-prompt)
  - [Output Format](#output-format)
- [Repository Profiles](#repository-profiles)
- [Usage Guide](#usage-guide)
- [Examples](#examples)

---

## Overview

This system enables you to:

1. **Analyze any codebase** using AI coding assistants (Cursor, Windsurf, GitHub Copilot, etc.)
2. **Extract architectural decisions** into a standardized "Decision Graph" format
3. **Generate formal ADRs** from the Decision Graph using any LLM

### Key Benefits

- **Tech-agnostic**: Works with any programming language or framework
- **Consistent format**: Standardized intermediate representation
- **Composable**: Mix and match profiles for complex scenarios
- **Traceable**: Links decisions to actual code files
- **Maintainable**: Update ADRs by re-analyzing specific decisions
- **Relationship-aware**: Captures dependencies between decisions

---

## System Architecture

```
┌─────────────┐
│  Codebase   │
└──────┬──────┘
       │
       ├─→ Analysis Prompts (Stage 1)
       │   + Repository Profiles
       ↓
┌─────────────────┐
│ Decision Graph  │ ← Standardized JSON/YAML
│   (Intermediate) │
└────────┬────────┘
         │
         ├─→ ADR Generator (Stage 2)
         ↓
   ┌──────────┐
   │   ADRs   │
   └──────────┘
```

---

## Stage 1: Decision Graph Extraction

### Core Prompt Template

Use this prompt in your AI coding assistant (Cursor, Windsurf, etc.) to analyze codebases:

```markdown
# Architectural Decision Extraction

Analyze this codebase to build a "Decision Graph" - a structured representation 
of architectural choices and their rationale.

## For Each Major Component/Pattern You Find:

### 1. IDENTITY
- **Component Name**: [clear identifier]
- **Primary Purpose**: [one-line description]
- **Scope**: [which parts of system does this affect]
- **File References**: [key files/directories]

### 2. THE DECISION
- **What was chosen**: [the actual implementation approach]
- **Problem it solves**: [what need drove this decision]
- **Key characteristics**: [how it actually works]

### 3. CONTEXT
- **Constraints that existed**: [technical, business, team, time]
- **Requirements met**: [functional and non-functional]
- **Dependencies**: [what other decisions does this rely on]
- **Timing indicators**: [when was this likely decided - git history, comments, tech versions]

### 4. ALTERNATIVES
- **What else was possible**: [other approaches that could have worked]
- **Why not chosen**: [apparent reasons for rejection]
- **Tradeoff comparison**: [pros/cons vs chosen approach]

### 5. CONSEQUENCES
- **Positive outcomes**: [benefits realized]
- **Negative outcomes**: [costs, limitations, tech debt]
- **Downstream effects**: [what other decisions did this enable/constrain]
- **Risk factors**: [what could go wrong, maintenance concerns]

### 6. RELATIONSHIPS
- **Depends on**: [other decisions this builds upon]
- **Enables**: [decisions made possible by this]
- **Conflicts with**: [tensions with other parts of system]
- **Complements**: [works well with what other decisions]
```

### Decision Graph JSON Schema

The output from Stage 1 should conform to this schema:

```json
{
  "codebase_metadata": {
    "name": "string",
    "primary_languages": ["string"],
    "architecture_style": "string",
    "analyzed_date": "ISO-8601"
  },
  "decisions": [
    {
      "id": "decision-001",
      "category": "rendering|data|deployment|architecture|integration|...",
      "identity": {
        "name": "string",
        "purpose": "string",
        "scope": ["string"],
        "file_references": ["string"]
      },
      "decision": {
        "chosen_approach": "string",
        "problem_solved": "string",
        "implementation_summary": "string"
      },
      "context": {
        "constraints": ["string"],
        "requirements": ["string"],
        "dependencies": ["string"],
        "timing_indicators": ["string"]
      },
      "alternatives": [
        {
          "approach": "string",
          "rejection_reason": "string",
          "tradeoffs": "string"
        }
      ],
      "consequences": {
        "positive": ["string"],
        "negative": ["string"],
        "downstream_effects": ["string"],
        "risks": ["string"]
      },
      "relationships": {
        "depends_on": ["decision-id"],
        "enables": ["decision-id"],
        "conflicts_with": ["decision-id"],
        "complements": ["decision-id"]
      }
    }
  ]
}
```

---

## Stage 2: ADR Generation

### ADR Generator Prompt

Use this prompt with any LLM (Claude, GPT-4, etc.) to generate ADRs from your Decision Graph:

```markdown
# Generate Architecture Decision Records

You are an expert technical architect. Given this Decision Graph from a codebase 
analysis, generate formal ADRs following the standard format.

## Input Decision Graph:
[paste JSON here]

## Instructions:

For each decision in the graph, create an ADR following this structure:

### ADR Format:
```
# ADR-{number}: {Title derived from decision name}

## Status
{Accepted|Deprecated|Superseded}

## Context
- Synthesize the problem space from `context` and `decision.problem_solved`
- Include relevant constraints and requirements
- Reference related decisions using their IDs
- Set the technical and business scene

## Decision
- State the chosen approach clearly from `decision.chosen_approach`
- Explain the implementation strategy from `decision.implementation_summary`
- Reference key files/components from `file_references`

## Alternatives Considered
- For each alternative, explain:
  - What it was
  - Why it wasn't chosen
  - Key tradeoffs vs chosen approach

## Consequences

### Positive
- List from `consequences.positive`

### Negative
- List from `consequences.negative`

### Neutral/Ongoing
- List from `consequences.downstream_effects`
- Note any `consequences.risks`

## Related Decisions
- Link to decisions from `relationships` section
- Explain the nature of relationship (depends/enables/conflicts/complements)

## Notes
- Add any timing indicators
- Flag uncertainties or assumptions
```

### ADR Prioritization Rules:
1. **High Priority**: Decisions with many relationships (central to architecture)
2. **Medium Priority**: Decisions with significant consequences
3. **Low Priority**: Localized decisions with few dependencies

### Numbering Scheme:
- Use topological sort based on `relationships.depends_on`
- Foundational decisions get lower numbers
- Dependent decisions get higher numbers

### Quality Checks:
- [ ] Each ADR is standalone readable
- [ ] Context explains "why" not just "what"
- [ ] Alternatives show critical thinking occurred
- [ ] Consequences are honest about tradeoffs
- [ ] Relationships are bidirectional (if A depends on B, B enables A)
```

### Output Format

Each generated ADR should follow this template:

```markdown
# ADR-001: [Decision Title]

**Status:** Accepted | Deprecated | Superseded by ADR-XXX

**Date:** YYYY-MM-DD

## Context

[Description of the problem space, constraints, and requirements that led to this decision]

## Decision

[Clear statement of the architectural decision and how it works]

## Alternatives Considered

### Alternative 1: [Name]
- **Description:** [What it was]
- **Pros:** [Benefits]
- **Cons:** [Drawbacks]
- **Why Not Chosen:** [Reason for rejection]

### Alternative 2: [Name]
- **Description:** [What it was]
- **Pros:** [Benefits]
- **Cons:** [Drawbacks]
- **Why Not Chosen:** [Reason for rejection]

## Consequences

### Positive
- [Benefit 1]
- [Benefit 2]

### Negative
- [Cost/Limitation 1]
- [Cost/Limitation 2]

### Neutral
- [Ongoing consideration 1]
- [Risk factor 1]

## Related Decisions
- **Depends on:** ADR-XXX (Foundation decision)
- **Enables:** ADR-YYY (Subsequent decision)
- **Conflicts with:** ADR-ZZZ (Tension point)

## Notes
- [Implementation file references]
- [Timing indicators]
- [Assumptions or uncertainties]
```

---

## Repository Profiles

Profiles help focus the analysis on relevant architectural aspects for different types of codebases.

### Generic Profile

```yaml
name: generic
description: Base profile for any codebase

focus_areas:
  - architecture_patterns
  - data_flow
  - external_integrations
  - deployment_strategy
  - state_management

questions:
  - "What are the major system boundaries?"
  - "How does data move through the system?"
  - "What external systems are integrated and how?"
  - "What are the deployment artifacts and targets?"
  - "What patterns handle state/configuration?"
```

### Monorepo Profile

```yaml
name: monorepo
description: For monorepo codebases
extends: generic

additional_focus:
  - package_organization
  - shared_code_strategy
  - build_orchestration
  - inter_package_dependencies

additional_questions:
  - "How is the monorepo structured (apps/libs/packages)?"
  - "What code is shared and how?"
  - "How are builds coordinated?"
  - "What dependency management strategies exist?"
  - "How are versioning and publishing handled?"
```

### SSR/CSR Application Profile

```yaml
name: ssr-csr-app
description: For applications with server and client rendering
extends: generic

additional_focus:
  - rendering_boundaries
  - hydration_strategy
  - data_fetching_patterns
  - route_configuration

additional_questions:
  - "Where are SSR vs CSR boundaries?"
  - "How is state transferred from server to client?"
  - "What content is rendered where and why?"
  - "How are routes configured for different rendering?"
  - "What is the hydration strategy?"
```

### CMS Integration Profile

```yaml
name: cms-integration
description: For applications integrated with CMS
extends: generic

additional_focus:
  - content_modeling
  - data_synchronization
  - preview_mechanisms
  - content_delivery

additional_questions:
  - "How is CMS content structured?"
  - "When and how is content fetched?"
  - "How does preview/draft content work?"
  - "What's the content publishing workflow?"
  - "How is content cached?"
```

### Microservices Profile

```yaml
name: microservices
description: For microservices architectures
extends: generic

additional_focus:
  - service_boundaries
  - inter_service_communication
  - data_consistency
  - service_discovery
  - failure_handling

additional_questions:
  - "How are services discovered?"
  - "What communication patterns exist (sync/async)?"
  - "How is data consistency maintained?"
  - "What failure modes are handled?"
  - "How are distributed transactions managed?"
```

---

## Usage Guide

### Step 1: Prepare Analysis

1. Identify your codebase type(s)
2. Select relevant profile(s)
3. Combine the base extraction prompt with profile questions

**Example: Combining Multiple Profiles**

```markdown
# Decision Graph Extraction for MyApp

[Base extraction prompt]

## Repository-Specific Context:
- **Type**: Multi-service backend
- **Primary Tech**: Go, Python, Node.js
- **Special Characteristics**: Event-driven architecture, distributed tracing

## Additional Focus Areas:
[Questions from: microservices + generic profiles]

## Expected Decision Categories:
- Service boundaries
- Inter-service communication
- Data consistency patterns
- Observability strategy
- Deployment orchestration
```

### Step 2: Analyze Codebase

1. Open your codebase in Cursor/Windsurf/etc.
2. Paste the customized extraction prompt
3. Let the AI analyze the codebase
4. Review and refine the output
5. Export as JSON (Decision Graph)

**Tips:**
- Start broad, then drill into specific areas
- Ask follow-up questions for unclear decisions
- Request file references for each decision
- Use git history to understand timing

### Step 3: Generate ADRs

1. Take the Decision Graph JSON
2. Use the ADR Generator prompt with any LLM
3. Paste the Decision Graph
4. Generate ADRs
5. Review and refine

**Tips:**
- Generate in batches (by category or priority)
- Review for accuracy and completeness
- Add human context that code can't reveal
- Update relationships as you understand dependencies

### Step 4: Maintain

**When code changes:**
1. Re-run extraction for affected areas
2. Update relevant Decision Graph entries
3. Regenerate affected ADRs
4. Mark superseded ADRs with new references

---

## Examples

### Example 1: Complete Workflow

**Scenario:** Analyzing a Next.js app with Prisma ORM

**Step 1 - Extraction Prompt:**
```markdown
# Decision Graph Extraction for NextShop

Analyze this Next.js e-commerce codebase and extract architectural decisions.

Focus areas:
- SSR/CSR rendering decisions
- Data fetching patterns (Prisma usage)
- API route organization
- State management approach
- Authentication strategy

Expected decisions to find:
- Why Next.js over alternatives?
- Why Prisma for data access?
- How is auth implemented?
- What rendering strategy for product pages?
- How are API routes organized?
```

**Step 2 - Sample Decision Graph Entry:**
```json
{
  "id": "decision-003",
  "category": "data-access",
  "identity": {
    "name": "Prisma ORM for Database Access",
    "purpose": "Type-safe database queries with migration management",
    "scope": ["api-routes", "server-components", "database-layer"],
    "file_references": [
      "prisma/schema.prisma",
      "lib/prisma.ts",
      "app/api/**/*.ts"
    ]
  },
  "decision": {
    "chosen_approach": "Prisma ORM with PostgreSQL",
    "problem_solved": "Need type-safe database access with good DX and migration tooling",
    "implementation_summary": "Prisma schema defines models, generates TypeScript types, provides query builder"
  },
  "context": {
    "constraints": [
      "Team familiar with TypeScript",
      "Need strong typing for reliability",
      "PostgreSQL already chosen"
    ],
    "requirements": [
      "Type safety",
      "Migration management",
      "Good developer experience"
    ],
    "dependencies": ["decision-001: PostgreSQL database choice"],
    "timing_indicators": ["Prisma 4.x in package.json, circa 2023"]
  },
  "alternatives": [
    {
      "approach": "TypeORM",
      "rejection_reason": "More complex, decorator-heavy, less intuitive API",
      "tradeoffs": "More features but steeper learning curve"
    },
    {
      "approach": "Raw SQL with pg driver",
      "rejection_reason": "No type safety, manual migrations",
      "tradeoffs": "More control but more boilerplate and risk"
    }
  ],
  "consequences": {
    "positive": [
      "Excellent TypeScript integration",
      "Intuitive query API",
      "Built-in migration tooling",
      "Auto-generated types from schema"
    ],
    "negative": [
      "Vendor lock-in to Prisma ecosystem",
      "Less control over raw queries",
      "Learning curve for Prisma-specific patterns"
    ],
    "downstream_effects": [
      "Enables decision-005: Server component data fetching",
      "Requires Prisma Client in all data access layers"
    ],
    "risks": [
      "Prisma version upgrades may require schema changes",
      "Performance optimization limited by Prisma's query builder"
    ]
  },
  "relationships": {
    "depends_on": ["decision-001"],
    "enables": ["decision-005", "decision-007"],
    "conflicts_with": [],
    "complements": ["decision-004: Server-side rendering"]
  }
}
```

**Step 3 - Generated ADR:**
```markdown
# ADR-003: Use Prisma ORM for Database Access

**Status:** Accepted

**Date:** 2023-Q2 (estimated)

## Context

Our Next.js e-commerce application requires reliable, type-safe database access 
with PostgreSQL. The team is experienced with TypeScript and values strong typing 
to catch errors at compile time. We need migration tooling that integrates well 
with our development workflow.

Previous decision ADR-001 established PostgreSQL as our database, creating the 
foundation for this data access layer decision.

## Decision

We will use Prisma ORM as our database access layer. Prisma provides:
- A schema-first approach with `prisma/schema.prisma` defining our data models
- Auto-generated TypeScript types from our schema
- An intuitive query builder API
- Built-in migration management via Prisma Migrate
- A single Prisma Client instance shared across the application

Implementation is centralized in `lib/prisma.ts` and used throughout API routes 
and server components in `app/api/**/*.ts`.

## Alternatives Considered

### Alternative 1: TypeORM
- **Description:** Mature TypeScript ORM using decorators and Active Record pattern
- **Pros:** Feature-rich, supports multiple databases, established ecosystem
- **Cons:** Decorator-heavy syntax, steeper learning curve, less intuitive query API
- **Why Not Chosen:** Team preferred Prisma's simpler, more functional API and schema-first approach

### Alternative 2: Raw SQL with node-postgres (pg)
- **Description:** Direct SQL queries using the pg driver
- **Pros:** Complete control, no abstraction layer, maximum performance optimization
- **Cons:** No type safety, manual migration management, more boilerplate, higher error risk
- **Why Not Chosen:** Lacks the type safety and DX improvements that benefit our TypeScript-first team

## Consequences

### Positive
- Excellent TypeScript integration catches database-related errors at compile time
- Intuitive, functional query API reduces cognitive load
- Built-in Prisma Migrate handles schema changes reliably
- Auto-generated types eliminate manual type definitions for models
- Strong developer experience with Prisma Studio for database exploration

### Negative
- Vendor lock-in to Prisma ecosystem and patterns
- Less control over raw SQL query optimization
- Learning curve for team members unfamiliar with Prisma's approach
- Additional dependency in the stack

### Neutral
- Prisma version upgrades may occasionally require schema changes
- Query performance is generally good but complex optimizations may require custom SQL
- Prisma's roadmap evolution could affect long-term architecture

## Related Decisions
- **Depends on:** ADR-001 (PostgreSQL database selection)
- **Enables:** ADR-005 (Server component data fetching patterns)
- **Enables:** ADR-007 (API route organization)
- **Complements:** ADR-004 (Server-side rendering strategy)

## Notes
- Prisma 4.x adopted based on package.json timestamps (Q2 2023)
- Prisma Client singleton pattern in `lib/prisma.ts` prevents connection pool exhaustion
- Team completed Prisma training to ensure consistent usage patterns
```

### Example 2: Monorepo Package Organization

**Decision Graph Entry:**
```json
{
  "id": "decision-010",
  "category": "architecture",
  "identity": {
    "name": "Monorepo Package Structure",
    "purpose": "Organize code into reusable packages with clear boundaries",
    "scope": ["entire-codebase"],
    "file_references": ["package.json", "packages/*/package.json", "nx.json"]
  },
  "decision": {
    "chosen_approach": "Nx monorepo with apps/ and libs/ separation",
    "problem_solved": "Need to share code across multiple applications while maintaining boundaries",
    "implementation_summary": "Apps in apps/, reusable libs in libs/, Nx handles dependency graph"
  },
  "alternatives": [
    {
      "approach": "Yarn workspaces without Nx",
      "rejection_reason": "Lacks build orchestration and dependency graph tools",
      "tradeoffs": "Simpler but less powerful"
    }
  ]
}
```

---

## Advanced Tips

### Iterative Refinement

**First Pass:** High-level decisions
```markdown
Extract only major architectural decisions:
- Framework choices
- Database selection
- Deployment strategy
- Top-level structure
```

**Second Pass:** Deep dives
```markdown
For [specific area from first pass], extract detailed decisions:
- Implementation patterns
- Configuration choices
- Integration approaches
```

### Handling Uncertainty

When the code doesn't clearly indicate why a decision was made:

```json
{
  "context": {
    "constraints": ["INFERRED: Team size appears to be small (< 5 devs)"],
    "timing_indicators": ["UNCERTAIN: Could be initial decision or refactor"]
  }
}
```

### Git Archaeology

Enhance extraction with git history:

```markdown
For each major decision, check:
1. When were key files first introduced?
2. Are there relevant commit messages?
3. Were there refactors that indicate alternative approaches were tried?
```

### Maintaining ADRs

**Superseding Pattern:**
```markdown
# ADR-015: Use React Query for Data Fetching

**Status:** Superseded by ADR-023

**Date:** 2023-03-15

**Superseded:** 2024-01-10

**Superseded By:** ADR-023 (Moved to TanStack Query v5 with new patterns)

[Original content remains for historical reference]
```

---

## Contributing

This is a living document. Suggested improvements:
- Additional repository profiles
- Real-world examples
- Profile customizations for specific frameworks
- Alternative schemas or formats

---

## License

MIT License - Feel free to adapt this system for your needs.

---

## Credits

Created as a framework-agnostic approach to documenting architectural decisions 
through LLM-powered codebase analysis.
