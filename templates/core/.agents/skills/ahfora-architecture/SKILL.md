---
name: ahfora-architecture
description: "Selects and records proportionate architecture, boundaries and design tradeoffs. Use during bootstrap, technical design, or an explicitly proposed architecture change."
license: MIT
metadata:
  author: Deiver
  version: "1.0.0"
---

# Architecture and planning

## Critical patterns

Architecture organizes responsibilities and change boundaries. SDD organizes the
development workflow. SOLID guides design decisions. Do not conflate them.

During [bootstrap](../../../.ahfora/workflow.md) the orchestrator uses the goal and
available evidence to compare viable styles, explain tradeoffs and confirm the first
architecture in the constitution and Engram. No spec is required for that discussion.
Prefer the least complexity that meets the need. Reuse the agreement in planning.

## Planning procedure

Only after spec approval, follow [planner dialogue](../../../.ahfora/planning-dialogue.md).
Ask directly only through a verified user-visible channel; otherwise send questions
through the orchestrator. Ask blocking choices immediately; group independent
confirmations at the end of the draft. Once asked, stop and wait.

1. Read the approved spec, current code, constitution and relevant memory.
2. Identify drivers: domain complexity, team size, integration boundaries, change
   frequency, runtime constraints, reliability, and testability.
3. Compare plausible [architecture profiles](references/profiles.md), including a
   simple option. Explain costs of boundaries and abstractions as well as benefits.
4. Ask about unresolved choices or material changes. Stop for the answer.
   Record inherited choices, decision IDs and actual responses in the plan register;
   do not resolve open choices by presenting a finished plan without asking.
   Request the orchestrator to record the approved decision and its review triggers.
5. Define modules, responsibilities, interfaces, dependency arrows and data ownership.
   Separate business policies from volatile I/O where that separation has value.
6. Apply `ahfora-solid` proportionally. Do not write production code in planning.
7. Design error/compatibility/migration behavior and verification strategy for the
   actual requirements. Unknown provider behavior requires current documentation.
8. Produce the [plan](../../../.ahfora/templates/plan.md) and
   [tasks](../../../.ahfora/templates/tasks.md) with ownership and acceptance evidence.

## Decision record

Record context, options, selected choice, why, consequences, owner, approval reference
and reconsideration triggers. Estimates are labeled; vendor costs include source/date.
Changes to architecture invalidate affected plans and require explicit review.

## Commands

Inspect through approved project tools. This skill selects neither a framework nor
a build/test command. Ask before installing tools or changing configuration.

## Resources

- [Architecture profiles](references/profiles.md)
- [Project constitution](../../../docs/constitution.md)
- [Plan template](../../../.ahfora/templates/plan.md)
