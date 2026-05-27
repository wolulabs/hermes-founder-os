# Frontend Workflow

Use this workflow to build the MVP interface quickly without expanding scope.

## Inputs

- `PRD.md`
- `USER_FLOW.md`
- Design constraints or existing UI patterns
- Component library, if any

## Checklist

- [ ] Identify required MVP screens.
- [ ] Map screens to user flow.
- [ ] Build app shell and navigation.
- [ ] Build forms and input validation.
- [ ] Build mock-data version first when backend is not ready.
- [ ] Add loading states.
- [ ] Add empty states.
- [ ] Add error states.
- [ ] Add success states.
- [ ] Check responsive layout.
- [ ] Remove placeholder copy before deploy.

## Screen Plan Format

```text
Screen:
Purpose:
User action:
Data needed:
States:
- Empty:
- Loading:
- Error:
- Success:
Acceptance:
```

## MVP Frontend Guardrails

- Do not build settings pages unless required.
- Do not build dashboards before core workflow works.
- Do not add advanced filters unless required.
- Do not add team collaboration unless required.
- Prefer clear forms and direct feedback over decorative UI.
