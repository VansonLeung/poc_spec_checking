# [PROJECT_NAME] Constitution
<!-- Example: Spec Constitution, TaskFlow Constitution, etc. -->

## Core Principles

### [PRINCIPLE_1_NAME]
<!-- Example: I. Library-First -->
[PRINCIPLE_1_DESCRIPTION]
<!-- Example: Every feature starts as a standalone library; Libraries must be self-contained, independently testable, documented; Clear purpose required - no organizational-only libraries -->

### [PRINCIPLE_2_NAME]
<!-- Example: II. CLI Interface -->
[PRINCIPLE_2_DESCRIPTION]
<!-- Example: Every library exposes functionality via CLI; Text in/out protocol: stdin/args → stdout, errors → stderr; Support JSON + human-readable formats -->

### [PRINCIPLE_3_NAME]
<!-- Example: III. Test-First (NON-NEGOTIABLE) -->
[PRINCIPLE_3_DESCRIPTION]
<!-- Example: TDD mandatory: Tests written → User approved → Tests fail → Then implement; Red-Green-Refactor cycle strictly enforced -->

### [PRINCIPLE_4_NAME]
<!-- Example: IV. Integration Testing -->
[PRINCIPLE_4_DESCRIPTION]
<!-- Example: Focus areas requiring integration tests: New library contract tests, Contract changes, Inter-service communication, Shared schemas -->

### [PRINCIPLE_5_NAME]
<!-- Example: V. Observability, VI. Versioning & Breaking Changes, VII. Simplicity -->
[PRINCIPLE_5_DESCRIPTION]
<!-- Example: Text I/O ensures debuggability; Structured logging required; Or: MAJOR.MINOR.BUILD format; Or: Start simple, YAGNI principles -->

## [SECTION_2_NAME]
<!-- Example: Additional Constraints, Security Requirements, Performance Standards, etc. -->

[SECTION_2_CONTENT]
<!-- Example: Technology stack requirements, compliance standards, deployment policies, etc. -->

## [SECTION_3_NAME]
<!-- Example: Development Workflow, Review Process, Quality Gates, etc. -->

[SECTION_3_CONTENT]
<!-- Example: Code review requirements, testing gates, deployment approval process, etc. -->

## Governance

### Amendment Process

This constitution supersedes all other development practices and guidelines.

**To amend this constitution:**
1. Propose change with rationale and impact analysis
2. Update affected templates and documentation
3. Increment version according to semantic versioning:
   - **MAJOR**: Breaking changes to principles (e.g., removing a MUST requirement)
   - **MINOR**: New principles or significant additions
   - **PATCH**: Clarifications, wording improvements, non-semantic fixes
4. Update LAST_AMENDED_DATE to date of ratification

### Compliance & Enforcement

- All pull requests MUST verify compliance with applicable principles
- Violations of NON-NEGOTIABLE principles MUST be justified with explicit approval or rejected
- Complexity that violates simplicity principles MUST be documented with rationale in plan.md
- Regular constitution reviews SHOULD occur quarterly to assess effectiveness

### Living Documentation

- Templates in `.specify/templates/` MUST align with constitution principles
- Command prompts in `.github/prompts/` MUST reference constitution for consistency checks
- Agent-specific guidance files MUST be kept in sync with constitutional requirements

**Version**: 1.1.0 | **Ratified**: 2025-01-05 | **Last Amended**: 2025-01-05
