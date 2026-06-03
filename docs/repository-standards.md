# DharitriCore Repository Standards

## Repository Ownership

Every repository must have:

* CODEOWNERS
* SECURITY.md
* Pull Request Template
* Issue Templates

## Branch Protection

Protected branches:

* main
* master (if used)

Required:

* Pull Request before merge
* Signed commits
* Code Owner review
* Conversation resolution
* No force pushes
* No branch deletion

## Team Permissions

Security:

* Maintain

Core-Maintainers:

* Maintain

DevOps:

* Maintain

Developers:

* Write

Auditors:

* Read

## Commit Standards

All commits must be:

* Signed
* Traceable to an individual account
* Created using personal SSH authentication keys

Shared accounts are prohibited.

## Pull Requests

Every Pull Request must contain:

* Description
* Testing performed
* Security impact
* Breaking changes

## Security

Never commit:

* Passwords
* Private keys
* Recovery phrases
* API secrets
* Environment files

Use GitHub Secrets instead.

## Repository Naming

Examples:

* drt-go-chain-core
* drt-go-common
* drt-chain-vm
* drt-wallet
* drt-explorer

Use lowercase and hyphens only.
