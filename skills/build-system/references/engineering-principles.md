# Engineering Principles

- Build the smallest thing that validates the requirement.
- Prefer existing patterns in the repository.
- Optimize for clarity before cleverness.
- Keep user-facing behavior stable unless intentionally changed.
- Avoid premature scaling.
- Avoid speculative abstractions.
- Make risky behavior testable.
- Keep configuration explicit.
- Document only non-obvious decisions.

## Anti-Overengineering Rules

Do not introduce:

- Microservices for an MVP.
- Complex state machines for simple flows.
- Generic frameworks for one use case.
- New dependencies for trivial helpers.
- Deep inheritance or plugin systems.
- Background jobs unless user experience or reliability requires them.
- Enterprise permission systems before enterprise users exist.

## Good MVP Engineering

- Simple data model.
- Clear API boundary.
- Minimal UI state.
- Direct error handling.
- Manual fallback where practical.
- Basic logging for important failures.
- Tests for core flows and regression-prone logic.
