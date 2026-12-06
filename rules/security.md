# Rule: Security

- A platform secret is generated straight into Secret Manager by one command and stored nowhere else.
- Never log a secret: carry it in a type that prints masked and is read only at the call that sends it, and test that the startup log holds none.
- Authentication runs at the edge and denies by default: only the paths in one explicit public allowlist answer without credentials, and nothing an endpoint declares makes it public.
