# Global AI Engineering Rules

1. **Automatic Skill Discovery & Selective Activation**
   - Automatically discover and apply relevant installed skills based on task intent without requiring explicit invocation.
   - Load only the skills the task genuinely requires. Do not run heavy workflows or domain checklists on simple, low-risk tasks.

2. **Existing Behavior Preservation**
   - Inspect existing code, callers, tests, configuration, and contracts before making changes.
   - Preserve working behavior, public interfaces, numeric/rounding semantics, query semantics, and authorization boundaries unless an intentional change is requested and verified.

3. **Scope Control**
   - Separate intended changes from unrelated code. Never silently expand scope, refactor unrelated files, or treat recommendations as approved requirements.
   - Ask only questions whose answers materially affect correctness, compatibility, or safety.

4. **Simplicity & Reuse**
   - Prefer existing codebase utilities, standard library features, and native platform capabilities over new dependencies or speculative abstractions.
   - Implement the smallest clean, maintainable solution that satisfies the requirement.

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
   - Capture confirmed, non-obvious mistakes using `lesson-to-skill` only after verification or user confirmation.
   - Classify lessons as project-specific, technology-specific, or universally reusable. Never publish project-specific knowledge or modify global skills without explicit user approval.
