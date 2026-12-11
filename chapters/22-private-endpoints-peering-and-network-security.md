# Chapter 22: Private Endpoints, Peering, and Network Security

Private networking can keep application-to-database traffic on a cloud provider's private network path instead of relying solely on public internet routing. Atlas supports different private connectivity options depending on cloud provider, deployment type, network architecture, and current product availability. Each option has setup and cost considerations.

## Learning goals

- Understand why production teams consider private connectivity.
- Distinguish private endpoint connectivity from network peering at a high level.
- Identify DNS, routing, and access-list checks in a private connection.
- Plan a change with network and database owners.

## Concepts

- **VPC/VNet:** a logically isolated network in a cloud provider.
- **Peering:** a private network connection between supported networks, with routing and non-overlapping address-range considerations.
- **Private endpoint:** a provider-managed private access path to a service, such as through PrivateLink or an equivalent cloud feature.
- **Public IP access list:** a rule that permits selected public source addresses to attempt a database connection.

These are not interchangeable. The suitable option depends on the organization’s network topology, provider, routing policy, isolation requirements, and supported Atlas deployment. Consult current provider and Atlas docs before configuring any path.

## Plan before changing networking

Ask the cloud/network team:

1. Which cloud provider and network hosts the application?
2. Are address ranges compatible and non-overlapping where required?
3. Which DNS records and routes must resolve?
4. What firewall rules permit only the intended traffic?
5. Does the Atlas project need a corresponding access-list rule or endpoint configuration?
6. What are the costs and failover implications?
7. How will the connection be tested and rolled back?

Changing routes or endpoints can interrupt traffic. Test in a non-production project and coordinate the change window.

## Troubleshoot private connections

If a private-path connection fails, verify the endpoint/peering is active, DNS resolves to the expected private address, routes exist in both directions as required, firewalls allow the destination port, and the application uses the correct Atlas hostname. Also verify database authentication and roles; private connectivity does not bypass them.

Do not replace a broken private route with a permanent broad public access rule. Diagnose the routing and DNS issue instead.

## Exercises

1. Explain why a private network path does not replace database authentication.
2. Name three network details to confirm before creating peering.
3. What does private DNS resolution help the client find?
4. A connection works from a developer laptop but fails from an app subnet. Name four checks.
5. Why is a broad public IP rule a poor workaround for a broken private route?

### Exercise answers

1. Private connectivity controls network reachability; the database still authenticates the client and authorizes operations.
2. Provider, VPC/VNet identifiers, CIDR overlap, route tables, DNS, firewall policy, and supported Atlas configuration are relevant.
3. It directs the service hostname to the expected endpoint/network path for the client environment.
4. Check endpoint state, DNS, route tables, firewall/security groups, source access rules, port, and app URI.
5. It widens exposure and hides the actual routing defect; a specific secure fix is easier to audit.

## Challenge: private access change plan

Write a staged plan to move a service from a public IP allowlist to private connectivity. Include test, DNS, route/firewall verification, monitoring, rollback, and secret handling. Do not include actual network identifiers or credentials in public notes.

### Challenge solution outline

Build a test path in a non-production project and verify the application resolves the service privately and can authenticate. Coordinate routes, endpoint configuration, DNS, firewall, and Atlas access rules with the network owner. Roll out gradually, monitor failed connections and latency, retain the previous restricted path only for an agreed transition, and remove it when verified. Define rollback before the cutover and protect connection secrets throughout.

## Chapter checklist

- [ ] I know private endpoints and peering are distinct approaches.
- [ ] I confirm provider, routing, DNS, and firewall requirements.
- [ ] I preserve database authentication and least privilege.
- [ ] I test and plan rollback before production networking changes.

## Further reading

- [Atlas network security](https://www.mongodb.com/docs/atlas/security-networking/)
- [Atlas VPC peering](https://www.mongodb.com/docs/atlas/security-vpc-peering/)
- [Atlas private endpoints](https://www.mongodb.com/docs/atlas/security-private-endpoint/)
