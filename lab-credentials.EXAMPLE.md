# Lab credentials (EXAMPLE — placeholders only)

Intentionally weak · lab-only · isolated network · never reused elsewhere.
Copy this to `docs/lab-credentials.md` (git-ignored) and fill in real values there.

| Host / Account | User | Password | Notes |
|---|---|---|---|
| DC01 local admin | Administrator | `<set>` | pre-promotion local admin |
| Domain admin | `NORTHWIND\Administrator` | `<set>` | |
| DSRM | (recovery) | `<set>` | Directory Services Restore Mode |
| Service account (SPN) | `NORTHWIND\svc_sql` | `<weak>` | Kerberoast target |
| AS-REP user | `NORTHWIND\j.roast` | `<weak>` | pre-auth disabled |
| Spray target | `NORTHWIND\t.user` | `<weak>` | password-spray target |
