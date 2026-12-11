# Chapter 08: Network Access and IP Access Lists

Before a client can authenticate, its network traffic must be able to reach the Atlas deployment. Atlas network access controls help limit which source addresses may attempt to connect. A network rule is not a database user and does not grant permission to read data.

## Learning goals

- Explain IP access lists and network paths.
- Add a narrow, temporary rule for a trusted development address.
- Diagnose a timeout separately from an authentication failure.
- Avoid broad allow rules and clean up temporary entries.

## What an IP access list does

An IP access list is a project-level network filter for database connections. If the client's source address is not allowed, the client may time out before database authentication occurs. If the address is allowed, the client still needs valid database authentication and suitable authorization.

~~~text
Client source address -> network path/firewall -> Atlas IP rule -> database authentication -> database role check
~~~

A public IP can change, especially on home or mobile networks. If a connection that worked yesterday now times out, verify the current source address and rule rather than immediately opening access to everyone.

## Add a development rule safely

In the correct Atlas project, open its network access settings and add the current trusted source address using the provided interface. Set an expiration for temporary access where the interface supports it. Confirm the rule appears in the intended project and that it is as narrow as practical.

A broad range such as `0.0.0.0/0` allows connections from any IPv4 address that can reach the endpoint. It is not a good permanent default for a database exposed to the internet. Avoid it unless a tightly controlled, short-lived lab specifically requires it and your policy allows it; remove it immediately afterward and use strong, limited credentials. Prefer private networking for production when appropriate.

## Troubleshoot by symptom

- **Timeout:** inspect IP allowlist, source public IP, routing, firewall, DNS, and deployment status.
- **Authentication failed:** the network path likely reached the database; check username, password, authentication mechanism, and database user configuration.
- **Permission denied:** the identity authenticated, but its role may not permit the operation.
- **DNS error:** confirm the hostname from the current Atlas connection flow and that the local network can resolve it.

These categories help narrow the investigation; exact client error messages can vary.

## Network safety checklist

- Use the narrowest practical source range.
- Expire temporary rules and remove them after practice.
- Do not expose database credentials in a browser app or public repository.
- For production, review private endpoints, peering, firewall rules, and the organization's approved network architecture.
- Re-check which project the rule belongs to before saving.

## Exercises

1. Explain why an IP rule does not replace a database password.
2. A client times out before login. Name four checks to perform.
3. What does allowing all IPv4 sources imply for exposure?
4. A teammate can connect but cannot insert. Is changing the IP rule the first fix?
5. Design a cleanup step for temporary development access.

### Exercise answers

1. The IP rule decides which sources may attempt a network connection; authentication proves the database identity and roles authorize operations.
2. Check the current source address, project rule, firewall/routing, DNS, and deployment status.
3. Any internet-reachable IPv4 source can attempt a connection, so strong authentication and least privilege are still essential and the exposure is broader than needed.
4. No. If the teammate connects, check database role scope and the selected database/collection. Network access is probably already passing.
5. Set an expiration when possible, record the rule owner, remove it after the exercise, and verify it no longer appears in the project.

## Challenge: diagnose three connection failures

For each case, identify the likely layer: (A) connection times out, (B) authentication rejected, (C) query denied after connection. Give one verification step for each.

### Challenge answer

- **A:** network reachability or IP rule; verify the client's current public source address is allowed and check firewall/DNS/deployment status.
- **B:** authentication configuration; verify the database username and credential without printing the password.
- **C:** authorization; inspect the database user's roles and resource scope.

## Chapter checklist

- [ ] I know network access and database authentication are separate.
- [ ] I use narrow rules and expire temporary access.
- [ ] I understand why an allow-all rule creates broader exposure.
- [ ] I classify timeout, authentication, and authorization errors separately.

## Further reading

- [Configure IP access lists](https://www.mongodb.com/docs/atlas/security/ip-access-list/)
- [Atlas network security](https://www.mongodb.com/docs/atlas/security/network-access/)
- [Atlas security guidance](https://www.mongodb.com/docs/atlas/security/)
