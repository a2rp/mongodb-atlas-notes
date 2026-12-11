# Chapter 09: Connection Strings, TLS, and App Configuration

A MongoDB connection string tells a client how to locate a deployment and which connection options to use. An Atlas-provided URI commonly uses the `mongodb+srv` scheme, which relies on DNS SRV records to discover hosts. Treat a URI containing credentials as a secret.

## Learning goals

- Recognize common parts of an Atlas URI.
- Store a connection URI outside committed source files.
- Understand why TLS protects data in transit.
- Diagnose URI, DNS, credential, and certificate problems.

## URI anatomy

A URI often follows this general form:

~~~text
mongodb+srv://<username>:<password>@<cluster-host>/<database>?retryWrites=true&w=majority
~~~

- Scheme: `mongodb+srv` or another supported scheme.
- Credentials: database username and password, if included in the URI.
- Host: deployment hostname from Atlas.
- Database path: optional default database name.
- Query options: connection behavior, which should match current driver guidance.

This is only a schematic example. Copy connection details from the current Atlas connection flow and the driver's official documentation. Do not paste the real URI into source control, screenshots, issue trackers, or public chat.

Reserved characters in credentials may need percent-encoding when embedded in a URI. A safer beginner workflow is to use the driver's supported credential prompt/configuration or a secret store rather than hand-building a URI with a complex password.

## Keep configuration outside source

For a local Node.js example, an application may read a URI from an environment variable. The variable should be supplied by your local environment or secret-management tool, not hard-coded in tracked code.

~~~javascript
const uri = process.env.MONGODB_URI;

if (!uri) {
  throw new Error("MONGODB_URI is not configured");
}
~~~

Do not print the URI when troubleshooting. Log a safe message and an error category instead. If using a local `.env` file, ensure it is excluded from Git, restrict access, and use a committed `.env.example` containing placeholders only. A project-specific secret manager may be preferable.

## TLS and certificates

TLS encrypts the connection between the client and server and helps authenticate the server endpoint. Current MongoDB drivers normally negotiate TLS appropriately for Atlas connection strings. Keep certificate verification enabled. A certificate error should lead you to check system time, trusted certificates, driver/runtime versions, hostname, and network interception—not to permanently disable TLS validation.

Never use options that allow invalid certificates in production. An encrypted connection without certificate validation can still connect to an impostor endpoint.

## Connection URI hygiene

- Use the exact hostname and options for the selected deployment.
- Encode reserved characters correctly if credentials are included.
- Select a database user with the correct, limited role.
- Avoid logging credentials or full URIs.
- Rotate credentials if they have been exposed.
- Use separate configuration for development, staging, and production.

## Exercises

1. Label scheme, username placeholder, host, database, and options in the sample URI.
2. Why should a connection URI not be committed to a public repository?
3. Name three checks for a TLS certificate error.
4. Write a safe startup check for a missing environment variable without displaying its value.
5. Explain why disabling certificate validation is dangerous.

### Exercise answers

1. Scheme is `mongodb+srv`; the user and password are placeholders; the host is `<cluster-host>`; the database is `<database>`; the options follow `?`.
2. It may grant direct access to data. Anyone who obtains it can attempt to connect within the configured network and role limits.
3. Check system date/time, hostname, trusted certificate chain, current driver/runtime, and whether a proxy is intercepting TLS.
4. Check whether the variable exists and stop with a clear message such as “MONGODB_URI is not configured”; never include the secret value in the message.
5. Without certificate validation, the client may accept an impostor endpoint and send credentials or data to it.

## Challenge: configuration review

Review a sample application configuration. Identify any hard-coded credential, full URI in logs, shared dev/prod value, or insecure TLS setting. Replace it with a secret reference and add a safe startup error for missing configuration.

### Challenge solution outline

Move the secret to an approved local/deployment secret store, read it at startup, and never log it. Keep only placeholder keys in example files. Remove insecure certificate bypasses, separate environment values, and rotate any real exposed credential. Test the application with the variable missing and with a valid secret supplied securely.

## Chapter checklist

- [ ] I understand the pieces of an Atlas connection URI.
- [ ] I keep real connection details outside Git.
- [ ] I keep TLS certificate verification enabled.
- [ ] I avoid printing secrets during troubleshooting.

## Further reading

- [Atlas connection strings](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/)
- [Connection string formats](https://www.mongodb.com/docs/manual/reference/connection-string/)
- [MongoDB TLS configuration](https://www.mongodb.com/docs/manual/core/security-transport-encryption/)
