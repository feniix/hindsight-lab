# Hindsight Memory Lab

A browser-only visual explainer whose Hindsight memory operations are simulated,
not API-backed.

## Design rules

- Keep the app static and free of client-side UI frameworks unless the task
  explicitly requires a UI framework, backend, persistence, or network access.
- Scenario changes must keep command controls, parsing/help/suggestions,
  reducer/rendered output, and the `<noscript>` walkthrough semantically aligned.
- Preserve keyboard operation, semantic controls, live regions, reduced-motion
  support, responsive layouts, and light/dark themes.

## Validation

- Before completion, `pnpm check` and `pnpm build` must pass.
- For interaction changes, manually exercise the four-command scenario, reset,
  inspector controls, free-form command input, and the `<noscript>` outcome.
