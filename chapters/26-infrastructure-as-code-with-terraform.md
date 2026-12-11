# Chapter 26: Infrastructure as Code with Terraform

Terraform lets a team describe cloud resources as configuration and review proposed changes before applying them. The MongoDB Atlas Terraform provider can manage many Atlas resources. Provider versions and resource schemas evolve, so use the current official documentation and provider registry before copying a configuration.

## Learning goals

- Explain desired-state infrastructure configuration.
- Understand init, validate, plan, and apply at a high level.
- Protect Atlas API credentials.
- Review the impact before creating or changing billable resources.

## What Terraform does

Terraform reads configuration, compares it with the state it manages, and proposes actions to reach the declared state. The plan is important: it shows whether resources will be created, changed, or destroyed. A Terraform state file can contain sensitive values and resource metadata. Store it in an approved protected backend for team use; do not commit a real state file to a public repository.

## Provider setup example

This minimal example configures the MongoDB Atlas provider and declares an Atlas project. The provider version below is an example based on the official setup guide checked while writing these notes; verify and pin a currently supported version before using it. Supply credentials through the provider's supported environment variables or another approved secret mechanism, never by committing them.

~~~hcl
terraform {
  required_version = ">= 1.0"
  required_providers {
    mongodbatlas = {
      source  = "mongodb/mongodbatlas"
      version = "~> 2.2"
    }
  }
}

variable "org_id" {
  type        = string
  description = "Atlas organization ID for this project"
}

resource "mongodbatlas_project" "learning" {
  name   = "atlas-learning-terraform"
  org_id = var.org_id
}

output "project_id" {
  value = mongodbatlas_project.learning.id
}
~~~

Use a non-production project for practice. Creating a project is less risky than creating a database deployment, but it still changes cloud state. A cluster resource can incur charges, so only add one after reviewing current provider documentation, region, tier, backup, and scaling settings.

## Safe workflow

~~~powershell
terraform init
terraform fmt -check
terraform validate
terraform plan -var="org_id=<YOUR_ORG_ID>"
~~~

The organization identifier is not a secret, but API credentials are. Review the plan carefully. Do not run `terraform apply` on a production workspace or any configuration you do not understand. For learning, use a dedicated project and explicitly review creation, update, and destroy actions.

## State and collaboration

State tracks resource identities and may include sensitive metadata. Use a remote backend with access controls, encryption, locking, backups, and team procedures when multiple people manage infrastructure. Keep state and local secret files out of Git. Commit the `.terraform.lock.hcl` file when appropriate so provider selection is reproducible; follow Terraform and provider guidance for your project.

Avoid editing state by hand. If state and the real Atlas environment drift, inspect the plan and use documented import or refresh workflows rather than deleting state blindly.

## Exercises

1. Explain the difference between configuration and Terraform state.
2. Run `terraform fmt`, `validate`, and `plan` on a safe sample without applying it.
3. What does a plan showing `destroy` mean, and what should you do?
4. Name four protections for shared Terraform state.
5. Why should provider and resource versions be checked before using an older tutorial?

### Exercise answers

1. Configuration expresses desired resources; state tracks Terraform's relationship to resources it manages.
2. Formatting checks style, validation checks configuration structure, and plan previews actions. The exact output depends on the current provider and credentials.
3. Terraform proposes removing a resource. Stop and inspect why, confirm the target workspace and configuration, and do not apply until the action is understood and approved.
4. Access control, encryption, state locking, backups, audit history, and secret redaction are useful safeguards.
5. Provider schemas and Atlas features change, and older examples may use deprecated resources or settings.

## Challenge: project plan review

Prepare Terraform configuration for one dedicated practice project using a variable for the organization ID. Run init, format, validation, and plan. Save a sanitized summary of the plan, then explain why you did not apply it automatically. Do not commit credentials or state.

### Challenge solution outline

Keep the provider source/version pinned to a currently supported release, supply org ID as an input, and use protected credentials. Confirm the plan targets the intended organization and only the expected project is created. Store local state safely for a single-user exercise or use a protected backend for shared work. Apply only after reviewing the plan and cost/security impact; destroy only after confirming no data or resources need to remain.

## Chapter checklist

- [ ] I understand configuration, plan, and state.
- [ ] I keep provider credentials and state out of public Git.
- [ ] I inspect all planned create/update/destroy actions.
- [ ] I check the current Atlas provider docs before using resource examples.

## Further reading

- [Get started with Terraform and the Atlas provider](https://www.mongodb.com/docs/atlas/terraform/)
- [MongoDB Atlas Terraform provider](https://registry.terraform.io/providers/mongodb/mongodbatlas/latest/docs)
- [Terraform state](https://developer.hashicorp.com/terraform/language/state)
