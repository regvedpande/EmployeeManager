# Local authentication configuration

Set `Jwt__Key` to at least 32 bytes of randomly generated secret material in your local environment or .NET user secrets before starting the API. Set `ConnectionStrings__DefaultConnection` in the same way for your development database. Never commit real values.

Registration now stores ASP.NET Core PasswordHasher hashes rather than plaintext. Old plaintext records are intentionally no longer accepted. For a disposable demo database, recreate the accounts; for a real database, coordinate a secure reset/migration process rather than deleting user records.

JWT issuer and audience are validated. Existing tokens made with the old hardcoded key will no longer be valid after configuring a replacement. Review CORS and account recovery before external deployment.
