# Password Reset

The repository includes `reset-password.js`, a command-line password reset tool.

## Preconditions

The script requires that at least one system admin user has already been created through `/dashboard/setup`.

It opens the configured database path using `DB_PATH`, falling back to `data/tourbine.db`.

## Behavior

The script lists users, asks for a selected user, reads a new password twice, and writes a bcrypt hash using 12 rounds. It increments `session_version` for the selected user, invalidating sessions with the old version.

The script rejects passwords shorter than eight characters and mismatched confirmation values.

## Run

From the application directory:

```bash
node reset-password.js
```

The dashboard login page also points administrators to this command when they forget a password.

## Source evidence

- `reset-password.js`
- `views/dashboard/login.ejs`
- `src/auth.js`
