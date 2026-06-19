# ArtifactOS

**Governance-driven AI orchestration for the Software Development Lifecycle**

> Stop generating more artifacts. Start generating aligned ones.

[![Status: Research Preview](https://img.shields.io/badge/Status-Research%20Preview-orange.svg)]()
[![Medium Article](https://img.shields.io/badge/Read-Medium%20Article-black.svg)](https://medium.com/@harshil_kansagara/ai-driven-sdlc-beyond-code-generation-to-delivery-orchestration-bd87740f749b)

---

## The problem

Most AI-assisted development workflows treat the SDLC as a collection of disconnected prompt sessions. The result is artifact drift — outputs that look complete in isolation but are fundamentally misaligned with each other.

A pivot in system architecture never updates the API contracts. Frontend assumptions silently diverge from backend data models. Database schemas evolve out of sync with event-driven message shapes.

**AI doesn't cause this problem. Treating AI as a series of isolated prompts does.**

And the faster you generate, the faster the inconsistency compounds.

---

## The approach

ArtifactOS connects every delivery artifact into a **governed dependency chain**:

```
Business Requirements
        ↓
System Architecture     ←── Governance Layer
        ↓                    (Engineering Standards
Data Architecture             Architecture Policies
        ↓                      Validation Rules
Event Architecture             Org Conventions)
        ↓
API Contracts
        ↓
Implementation Plans
        ↓
Backend / Frontend Implementation
```

Each artifact is a governed input to the next. Upstream changes propagate downstream. Governance is enforced at the **Skill layer** — not buried in fragile prompts.

---

## Core architecture: Prompt → Agent → Skill

The framework separates AI orchestration into three distinct, decoupled layers:

```
User Intent
    ↓
[PROMPT]  ──  Entry point only. Captures intent, lightweight and declarative.
    ↓
[AGENT]   ──  Orchestrator. Determines which Skills to invoke, applies
              runtime governance, refines outputs before passing downstream.
    ↓
[SKILL]   ──  Reusable execution block. Schema-validated. Contains
              domain governance rules, validation schemas, and
              organizational conventions. Cannot be bypassed.
    ↓
Governed Artifact
```

### Why this separation matters

| Concern | Without this model | With this model |
|---|---|---|
| Governance | Buried in prompts, easily forgotten | Hardcoded in Skills, always enforced |
| Reusability | Copy-paste prompts across projects | Skills consumed by any Agent, zero duplication |
| Evolution | Rewrite entire prompt library for one change | Update one Skill, all Agents inherit it |
| Consistency | LLM drift across long chat sessions | Schema validation gates prevent non-compliant output |

---

## What this is not

- **Not a code generator.** ArtifactOS is an alignment engine. The output is governed specifications that make code generation — human or AI — unambiguous.
- **Not MetaGPT or Atoms.dev.** Those tools solve speed for greenfield projects. ArtifactOS solves governance for existing enterprise engineering organizations with legacy constraints, compliance requirements, and defined architectural standards.
- **Not fully autonomous.** Human approval gates are non-negotiable between every pipeline node. The framework accelerates decision-making. It does not replace engineering judgment.

---

## Key findings from the experiment

After building and running this framework end-to-end:

**What worked**
- Alignment scaled exponentially better than generation — contradictory assumptions dropped to near-zero across the artifact chain
- Reusable Skills outlasted reusable prompts — Skills remained stable across projects while prompts churned constantly
- Context generation outperformed code generation — a governed spec produced better engineering outcomes than raw AI code output every single time
- Full architectural traceability from business requirement to implementation line

**What failed honestly**
- Over-orchestrating everything — not every workflow needs an agent loop
- Prompt bloat as a substitute for real architecture
- Severely underestimating token costs at scale — differential update scopes are essential
- Full pipeline autonomy is a dangerous goal — human gates are non-negotiable

---

## Artifact types currently supported

| Artifact | Description |
|---|---|
| System Architecture | Module boundaries, communication patterns, technology constraints |
| Data Architecture | Entity models, relationships, primary key standards |
| Event Architecture | Event schemas, message shapes, async communication contracts |
| API Contracts | OpenAPI specs, request/response payloads, auth patterns |
| Implementation Plans | Executable development tasks with full upstream lineage |
| Screen Context Artifacts | Frontend implementation specs from Figma assets |

---

## Governance layer

At each pipeline stage, the active Agent is constrained by:

- Hard architectural constraints (e.g. "every service communicates asynchronously via events")
- Global engineering standards (e.g. "all primary keys must be UUIDv7")
- Pre-defined validation schemas and organizational conventions
- Domain-specific compliance rules (security, cryptographic standards, naming conventions)

These are not prompt instructions. They are schema-validated Skill inputs that the LLM cannot bypass.

---
## Background reading

The full experiment write-up — including the complete framework architecture, frontend design extraction, backend implementation with a real IAM module, honest retrospective, and where this goes next:

📄 [AI-Driven SDLC: Moving Beyond Code Generation to Delivery Orchestration](https://medium.com/@harshil_kansagara/ai-driven-sdlc-beyond-code-generation-to-delivery-orchestration-bd87740f749b)

---
## Author

**Harshil Kansagara** — Backend Lead, Google Cloud Generative AI Leader  
Building at the intersection of .NET / GCP / AI orchestration

[LinkedIn](https://www.linkedin.com/in/harshilkansagara) · [Medium](https://medium.com/@harshil_kansagara) · [GitHub](https://github.com/Harshil-Kansagara)

---

*If this resonates with a problem your team is living — star the repo and join the waitlist. Every signal helps shape what gets built next.*
