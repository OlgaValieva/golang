# Local exercise security

This historical training repository is not intended for deployment. Previously committed training keys and credentials were removed from the current revision; Git history was intentionally preserved. Rotate or revoke any credential that was ever used outside a disposable lab.

Day04: generate a new local CA and client/server certificates (for example with minica) in each exercise's certs directory, replacing the existing public certificates. Never commit generated keys. See the assignment README for details.

Day06: set DB_NAME, DB_USER and DB_PASSWORD for a disposable database. Create templates/admin_credentials.txt locally with a disposable username on line one and password on line two. The historical login implementation is not production authentication.
