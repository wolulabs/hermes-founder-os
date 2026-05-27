# User Flow Template

Use this for `USER_FLOW.md`.

```markdown
# USER_FLOW.md

## Primary Flow

1. Entry point:
2. User intent:
3. Required input:
4. System action:
5. User review:
6. Output:
7. Success state:

## Alternate Flows

### Empty State
- Trigger:
- User sees:
- User can:

### Error State
- Trigger:
- User sees:
- Recovery action:

### Manual Review State
- Trigger:
- Human/system action:
- User sees:

## Flow Diagram

```text
[Start] -> [Step] -> [Decision] -> [Success]
```

## Friction Points

- [potential friction]

## Instrumentation

- Event:
- Property:
- Success metric:
```

## Flow Rules

- Map the shortest path to value.
- Include empty, error, and recovery states.
- Do not design flows for future features unless they affect MVP.
- Make the activation moment visible.
