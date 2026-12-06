# Rule: Terraform

- A `*.example` file is sectioned, alphabetical, without comments, and holds invented values only.
- `required_version` is a floor with no upper bound, at or below both the Terraform CLI that CI runs and the one Dependabot's updater bundles.
- Every tunable value of a state lives in one settings file, each with a comment on what it controls and how it is computed; modules take it as an input with no default, and names and contacts are tfvars with no default.
