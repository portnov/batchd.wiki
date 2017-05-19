# No security
The simplest mode, useful for localhost. In this case you need to write `auth: disable` in batchd.yaml and that's all. Any user will have access to batchd, and all users will be superusers.

# Logins and passwords
The most classic security model. Users are authenticated by passwords by using HTTP basic auth. HTTP basic auth transfers passwords in clear text; so, if the network is not trusted, it is required to secure the channel by HTTPS (TLS). It can be done by setting up nginx, for example.

## How passwords are stored
User passwords are stored in database as salted hashes. More exactly:
* `salt` column of `User` table stores randomly generated salt for this user.
* `static_salt` parameter in batchd.yaml defines the static part of salt (also known as local parameter or shared secret).
* `hash` column of `User` table is SHA256(password + salt + static_salt).

So obvious recommendations for this security model are:
* At setup stage, set `static_salt` to some random string.
* Never change `static_salt` after users were created. Otherwise all passwords will become invalid.
* The most obvious: you must have strong passwords policy.

# HTTPS with client certificate check
This model is probably the most comfortable for end users, since it does not make them to remember some passwords or smth like that.
* batchd manager is only available via HTTPS, enabled by nginx.
* nginx is set up to always ask for client certificate and verify that it was signed by trusted CA.
* nginx is also set up to extract user name from `OU` field from client certificate (or any other field if you wish) and put it to `X-Auth-User:` HTTP header.
* In batchd.yaml, header auth is enabled by `auth {header: true}`.
* Administrator issues client certificates for all users.
* On client computers, paths to certificates are specified in client.yaml. Certificate files must be protected by OS permissions (`chmod 0400 client.pem client.key`).