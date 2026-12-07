# Rule: Code Quality

- Never disable a lint rule or add a suppression or exception. Exceptions are mine to grant, with an owner and an expiry.
- Warnings are findings. Fix the cause of compiler, linter, test-runner, build, and deprecation warnings; promote warnings to errors project-wide where feasible.
- Existing code is not the quality bar. When it violates best practice, improve the pattern and migrate its neighbors — or file that migration — never introduce a third way.
- Name and place a module for the role it holds in the green-field design, never for what it holds today.
- Name a dependency by the interface the component consumes, never by what the other side does with it.
- For a feature not yet deployed, design no transition: no compatibility fields, no defaults for an older peer, no deploy-order text.
- Pin everything CI or an artifact build installs exactly: actions by commit SHA labelled with its release tag, toolchains by exact version, images by tag plus digest.
- A `*.example` file is sectioned, alphabetical within each section, and holds invented values only. A comment goes wherever the reader needs to know what to set, where the value comes from, or a constraint it must meet — never one that restates the key.
- `required_version` is a floor with no upper bound, at or below both the Terraform CLI that CI runs and the one Dependabot's updater bundles.
- Every tunable value of a state lives in one settings file, each with a comment on what it controls and how it is computed; modules take it as an input with no default, and names and contacts are tfvars with no default.
