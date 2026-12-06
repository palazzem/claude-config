# Rule: Security

- A platform secret is generated straight into Secret Manager by one command and stored nowhere else.
- Never log a secret: carry it in a type that prints masked and is read only at the call that sends it, and test that the startup log holds none.
