# Security and privacy

JAKEN STUDIO is a documentation-only catalog. It does not operate an application endpoint or accept credentials.

## Publication policy

Never commit live tokens, API keys, webhook URLs containing secrets, private keys, account identifiers, personal logs, database exports, real patient data or uncleared institutional materials. Use placeholders in future example configuration. Rotate credentials suspected of exposure at the originating provider; removing them from files is insufficient.

Before application release, check authorization boundaries, input validation, dependency risks, error handling and data retention. Public demos should use synthetic data and safe integrations. Do not expose administrative endpoints until access controls are verified.

## Reporting

If a security or privacy concern is discovered, contact the repository owner privately through their established contact channel. Do not include sensitive values in a public issue.
