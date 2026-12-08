# Rule: Frontend

- Before writing or restyling UI, load `agent-skills:frontend-ui-engineering`, keep the component library's design tokens unless a stated reason such as AA contrast overrides one, and check the result in Chrome.
- Pages import UI only from the design system, and the linter refuses the component library anywhere else.
- The design system is the component library as it ships: its default theme, its own components re-exported, and a wrapper only where it adds behaviour.
- Style with the library's components, props, and documented hooks first; otherwise use a CSS module beside the component that uses the library's CSS variables and never targets its internal classes; inline style only for values computed while rendering.
- A new component or variant is built in the design system first, with stories on invented data, and verified in Storybook before a page uses it.
- After regenerating an API client, type-check it under the project's tsconfig before anything uses it. Where the generator's bundled runtime fails `exactOptionalPropertyTypes`, fix each error in the generated file with the smallest change, `| undefined` on the optional property the error names and `?? null` for a fetch `body` that `RequestInit` refuses as `undefined`, and repeat the fix after every regeneration. Never relax the flag, suppress the check, or patch the package.
