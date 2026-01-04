<!--
Sync Impact Report:
- Version change: 1.0.0 -> 1.1.0
- List of modified principles:
  - Translated all existing principles to Chinese.
  - Added VI. 中文注释 (Chinese Comments)
  - Added VII. 中文交流 (Chinese Communication)
- Added sections: None (Translated existing)
- Templates requiring updates:
  - .specify/templates/plan-template.md (✅ compatible)
  - .specify/templates/spec-template.md (✅ compatible)
  - .specify/templates/tasks-template.md (✅ compatible)
- Follow-up TODOs: None
-->
# Holiday Navigator Constitution
<!-- Example: Spec Constitution, TaskFlow Constitution, etc. -->

## Core Principles

### I. 规格先行 (Specification-First)
<!-- Example: I. Library-First -->
在编写代码之前，必须先有清晰且经过批准的规格说明 (`spec.md`) 和实施计划 (`plan.md`)。研究和设计要在实施之前完成。
<!-- Example: Every feature starts as a standalone library; Libraries must be self-contained, independently testable, documented; Clear purpose required - no organizational-only libraries -->

### II. 测试驱动质量 (Test-Driven Quality)
<!-- Example: II. CLI Interface -->
测试在规格说明（用户故事）中定义，并且必须在功能代码通过之前先实施并确保失败。期望高覆盖率。
<!-- Example: Every library exposes functionality via CLI; Text in/out protocol: stdin/args → stdout, errors → stderr; Support JSON + human-readable formats -->

### III. 模块化与独立性 (Modular & Independent)
<!-- Example: III. Test-First (NON-NEGOTIABLE) -->
组件之间应松耦合。用户故事应尽可能独立地实施和测试。
<!-- Example: TDD mandatory: Tests written → User approved → Tests fail → Then implement; Red-Green-Refactor cycle strictly enforced -->

### IV. 增量交付 (Incremental Delivery)
<!-- Example: IV. Integration Testing -->
功能被分解为小的、可交付的单元（用户故事）。优先考虑 MVP（最小可行性产品）。
<!-- Example: Focus areas requiring integration tests: New library contract tests, Contract changes, Inter-service communication, Shared schemas -->

### V. 文档即代码 (Documentation as Code)
<!-- Example: V. Observability, VI. Versioning & Breaking Changes, VII. Simplicity -->
文档（specs, plans, `docs/`）应受到与源代码同等的严格对待，并保持同步。
<!-- Example: Text I/O ensures debuggability; Structured logging required; Or: MAJOR.MINOR.BUILD format; Or: Start simple, YAGNI principles -->

### VI. 中文注释 (Chinese Comments)
项目中的所有代码注释、文档说明必须使用简单易懂的中文。

### VII. 中文交流 (Chinese Communication)
所有与 AI 的交互、生成的问题回答及交流必须使用中文。

## 技术标准 (Technical Standards)
<!-- Example: Additional Constraints, Security Requirements, Performance Standards, etc. -->

代码必须遵循项目的 linter/formatter 规则。绝不能提交机密信息。依赖项应被锁定并经过审查。
<!-- Example: Technology stack requirements, compliance standards, deployment policies, etc. -->

## 开发工作流 (Development Workflow)
<!-- Example: Development Workflow, Review Process, Quality Gates, etc. -->

所有更改都需要计划审查和代码审查。`constitution.md` 合规性是每个功能计划中的强制检查项。
<!-- Example: Code review requirements, testing gates, deployment approval process, etc. -->

## 治理 (Governance)
<!-- Example: Constitution supersedes all other practices; Amendments require documentation, approval, migration plan -->

对本宪法的修订需要进行主要或次要版本升级，并获得团队共识。所有 PR/审查必须验证合规性。
<!-- Example: All PRs/reviews must verify compliance; Complexity must be justified; Use [GUIDANCE_FILE] for runtime development guidance -->

**Version**: 1.1.0 | **Ratified**: 2026-01-04 | **Last Amended**: 2026-01-04
<!-- Example: Version: 2.1.1 | Ratified: 2025-06-13 | Last Amended: 2025-07-16 -->
