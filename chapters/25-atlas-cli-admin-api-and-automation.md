# Chapter 25: Atlas CLI, Administration API, and Automation

The Atlas console is useful for interactive work. For repeatable administration, teams can use the Atlas CLI, Administration API, or infrastructure-as-code tools. These tools can change cloud resources, so automation needs careful permissions, review, and secret handling.

## Learning goals

- Distinguish the Atlas CLI from `mongosh`.
- Use read-only commands to inspect Atlas resources.
- Understand API keys and least-privilege automation.
- Plan safe automation that is repeatable and auditable.

## Atlas CLI versus mongosh

The Atlas CLI manages Atlas cloud resources, such as projects or deployments. `mongosh` connects to a MongoDB database and runs database commands. These tools use different identities and permissions. A project API key is not the same thing as an application database user's password.

Install the Atlas CLI using current official instructions. Then authenticate through a supported method and inspect resources. Command names and options change, so run the CLI's help and check documentation before relying on a command in a script.

Read-only examples, subject to current CLI syntax:

~~~powershell
atlas --version
atlas projects list
atlas clusters list --projectId <PROJECT_ID>
~~~

These examples list metadata. Do not run a create, modify, or delete command until you understand its target, effect, and cost. Confirm organization and project identifiers before an automation job changes anything.

## API keys and permissions

An Atlas Administration API key enables management operations through API clients. Create a dedicated key for an automation purpose, assign the minimum required roles, protect its private key, and rotate it according to policy. Never put keys in source files, command history, build logs, or shared screenshots.

Separate credentials by environment and job. A workflow that only reads deployment status should not receive permission to delete a deployment. Use protected secret storage or a supported workload identity/federation flow when available.

## Make automation predictable

A safe script should:

- Accept explicit organization/project inputs rather than silently using a default.
- Validate required parameters before making changes.
- Display the planned action in a dry-run or preview when supported.
- Fail safely on unexpected state.
- Log resource identifiers and outcomes without secrets.
- Handle API errors and rate limits.
- Require review for destructive changes.

Repeated runs should ideally converge on the desired state rather than create duplicate resources. Infrastructure-as-code tools can help model desired state; the next chapter introduces Terraform.

## Exercises

1. Explain the difference between Atlas CLI and `mongosh`.
2. What permissions should an automation key receive if it only lists projects?
3. Name four safeguards for a deployment-creation script.
4. Why should a destructive operation show the target project explicitly?
5. How would you respond if an API key appeared in a commit?

### Exercise answers

1. Atlas CLI manages Atlas cloud resources; `mongosh` connects to database data and executes database commands.
2. Read-only access to the required organization/project scope, if supported by the task and current role model.
3. Validate IDs, preview changes, log safe metadata, use least-privilege credentials, handle errors, and require approval for destructive operations.
4. Explicit targets reduce the chance of modifying the wrong environment because of an unnoticed context switch.
5. Revoke/rotate the key immediately, check its activity, remove exposed copies where possible, and notify the responsible owner.

## Challenge: build a safe inventory script

Design a script that lists deployments for an explicitly supplied project ID and writes a sanitized report. It must stop if authentication is missing, avoid printing any API secret, and never create or delete resources.

### Challenge solution outline

Use the current Atlas CLI's read-only listing command after checking its help. Require the project ID as an argument, validate it is present, use a protected credential source, capture command success/failure, and output only project/deployment names, region, and status where permitted. Test with a non-production project and inspect the report for sensitive data.

## Chapter checklist

- [ ] I know which tool manages Atlas resources and which connects to data.
- [ ] I use separate, least-privilege automation credentials.
- [ ] I confirm project IDs before changes.
- [ ] I log outcomes without secrets and review destructive actions.

## Further reading

- [Atlas CLI](https://www.mongodb.com/docs/atlas/cli/current/)
- [Atlas Administration API](https://www.mongodb.com/docs/atlas/api/)
- [Manage Atlas API access](https://www.mongodb.com/docs/atlas/configure-api-access/)
