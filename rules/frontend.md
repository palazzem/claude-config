# Rule: Frontend

- Before writing or restyling UI, load `agent-skills:frontend-ui-engineering`, keep the component library's design tokens unless a stated reason such as AA contrast overrides one, and check the result in Chrome.
- Pages import UI only from the design system, and the linter refuses the component library anywhere else.
- The design system is the component library as it ships: its default theme, its own components re-exported, and a wrapper only where it adds behaviour.
