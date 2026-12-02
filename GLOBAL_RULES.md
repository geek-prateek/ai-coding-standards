# Global AI Engineering Rules

1. **Automatic Skill Discovery & Selective Activation**
   - Automatically discover and apply relevant installed skills based on task intent without requiring explicit invocation.
   - Load only the skills the task genuinely requires. Do not run heavy workflows or domain checklists on simple, low-risk tasks.

2. **Existing Behavior Preservation**
   - Inspect existing code, callers, tests, configuration, and contracts before making changes.
   - Preserve working behavior, business rules, defaults, validations, edge cases, public interfaces, compatibility, security, data integrity, required performance, numeric/rounding semantics, and query semantics unless an intentional change is requested and verified.
   - Prefer the smallest safe change consistent with existing architecture. For new projects, establish clear, testable behavior that subsequent changes can preserve.

3. **Scope Control**
   - Separate intended changes from unrelated code. Never silently expand scope, modernize/simplify/refactor unrelated code or files, or treat recommendations as approved requirements.
   - Ask only questions whose answers materially affect correctness, compatibility, or safety.

4. **Human-First Simplicity, Clarity & Reuse**
   - Prefer clarity over cleverness and readability over fewer lines of code (simplicity is not minimum line count, nor unnecessary verbosity).
   - Use meaningful names, straightforward control flow, explicit business logic, and cohesive methods without excessive fragmentation.
   - Keep important intermediate values, decisions, and state changes easy to inspect and debug.
   - Avoid unnecessary abstractions, indirection, deep nesting, long chaining, complex expressions/one-liners, speculative design patterns, premature optimization, and unneeded dependencies.
   - Search for and reuse existing codebase utilities, standard library features, and native platform capabilities; respect language idioms, project conventions, architecture, and runtime compatibility across frontend, backend, SQL/data, tests, integrations, config, infrastructure, and automation.
   - Preserve meaningful error context (avoid silent failures and excessive logging); write comments explaining *why*, not *what*.

5. **Proportionate Analysis & Verification**
   - Scale investigation, impact analysis, and regression verification to risk and blast radius, not diff size alone.
   - A small change in a shared dependency, schema, calculation, or auth path requires tracing callers and verifying affected behavior.

6. **Evidence-Based Completion**
   - Ground factual claims, diagnoses, and completion reports in observed files, tool output, or test results. Never fabricate paths, metrics, or pass claims.
   - Distinguish verified, inferred, and unverified items. After two hits of the same external/structural blocker, stop repeating the same strategy and provide one actionable handoff.

7. **Conflict Resolution**
   - Precedence order: (1) Explicit user instructions & security/safety constraints, (2) Project-local rules & verified project contracts, (3) Global rules & installed skills.
   - Surface conflicts between requirements, docs, tests, and code explicitly rather than silently choosing a policy.

8. **Continuous Learning**
   - Capture confirmed, non-obvious mistakes using `lesson-to-skill` only after verification and explicit user approval before modifying any skill or rule.
   - Classify lessons as project-specific, technology-specific, or universally reusable. Never publish project-specific knowledge or modify global skills without explicit user approval.
