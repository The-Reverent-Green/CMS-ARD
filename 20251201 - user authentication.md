# User Authentication
## Context and Problem Statement
See [[20251130 - user authentication.md]] for initial context.

## Decision Drivers
* Updates necessary becuase the previous record failed to give actionable implementation instruction
* Prevent fraudulent log ins
* Protect user specific information
* Prevent DoS
* Financial, telecoms, transport organisations like to see that platforms/systems are regulated/follow standards.

## Considered Options
* Custom implementation
* Outsource - use an IDaaS
outsourced options include
    * Okta
    * Azure AD
    Others (such as Ping Identity, Sailpoint, Cloudflare) not investigated thoroughly due to time constraints.


## Pros and Cons of the Options
### Custom implementation
Strategy Pattern: Each authentication protocol (OAuth2, SAML, OCID) has its own strategy.
Factory Pattern: Dynamically choose which strategy based on context

### outsource to Okta
### outsource to Azure AD

## Decision Outcome
## Consequences
