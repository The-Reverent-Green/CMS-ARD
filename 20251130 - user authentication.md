# User Authentication 
## Context and Problem Statement 
How do we make sure the users are who they claim to be? 

## Decision Drivers 
* Prevent fraudulent log ins 
* Protect user specific information 
* Prevent DoS 
* Financial, telecoms, transport organisations like to see that platforms & systems are regulated, and follow standards. 

## Considered Options 
* Enforce new account creation 
* Use client company's user accounts for authenticaion 
* Auth with user's device instead of credentials 
* A combination of the above

## Decision Outcome
Chosen option: Use client company user accounts as a form of verification.
This leverages identity providers that clients already manage, govern, and validate. It avoids duplicate identities and enables clients to track user activity across systems.

## Consequences
* Good, because less overhead for this system relying on clients' infrastructure. 
* Bad, because will need to manage multiple methods (OpenID Connect / OAuth2 and SAML2) of authentication which increases complexity. 
* Good, because this reduces the attack surface for the client; authenticating through their current system rather than adding another layer which could be exploited.

# Pros and Cons of the Options
### Enforce new account creation 
Create accounts for each user. Store identities locally. 
* Good, because gives the system full control over user account creation, deletion; thus can ensure data deletion. 
* Bad, because the system must now manage the user's identity internally and allign it with their external identity. 
* Bad, because it increases the attack surface for all clients. If our system has a vulnerability, it could (though unlikely) have security consequences for the clients too. 
* Bad, because it increases management overhead.

### Use clients' user accounts for authentication
* Good, because user id is preserved across platforms * Good, because reduced attack surface for security. 
* good, because it avoids mulitpple identities; ISO 27001:2022 Annex A 5.16 states that new identities should only be created when clearly necessary.

### Authenticate with user's device instead of credentials
* Good, because it raises assurance level when used in combination with other ID checks.
* Bad, because it only provides device level identification not person ID therefore is an inappropriate solution to the problem.
* Bad, because it adds complexity
* Bad, because it adds more friction for users who switch devices

# More Information
Organisations seeking funding or operating in regulated industries benefit from adhering to recognised frameworks such as ISO 27001:2022 Annex A 5.16 – Identity Management.
Auditors typically expect
* A written identity-management policy
* Evidence of account lifecycle processes (creation, deletion)
* Evidence of regular identity and access-rights reviews

## Relevant resources
https://iso27001.com/iso-27001-annex-a-5-16-identity-management
https://www.isms.online/iso-27001/annex-a-2022/5-16-identity-management-2022/

# References (APA style)
ISO 27001 Annex A 5.16 – Identity Management. (n.d.). https://iso27001.com/iso-27001-annex-a-5-16-identity-management
ISMS.online. (n.d.). ISO 27001:2022 Annex A 5.16 – Identity management. https://www.isms.online/iso-27001/annex-a-2022/5-16-identity-management-2022/