# Simple case

In the simplest case, or components are run on one computer (localhost):
* batch client
* batchd manager & dispatcher
* all jobs are executed on local host too
* we have only one user, which is the computer owner

In this case it is better to put `disable_auth: true` into batchd.yaml file and `disable_auth: true` into client.yaml. So client utility will not ask for password, and user will be treated as superuser.

# Complex case

* batch client can be run at any computer. Each user has to have his own TLS client certificate and key (.pem and .key files). Paths to them are written in client.yaml file. User does not have to enter username or password, the system accepts his credentials from certificate and already knows his rights.
* batchd manager and dispatcher can be run on one computer or on different computers. In batchd.yaml, we have `enable_header_auth: true`, `enable_basic_auth: false`.
* there is nginx running on the same computer with batchd manager. nginx wraps batchd REST API into HTTPS and checks client certificates. It is also configured to extract the OU field from client certificate and put the value to X-Auth-User: HTTP header.
* users can also monitor what is going on, and create jobs via web client - they just need to go to https://manager in browser.
* jobs are executed on several different machines.
* There are one or two administrator users, which can set up queues and schedules; and probably many users who can only create jobs and view their status and results.