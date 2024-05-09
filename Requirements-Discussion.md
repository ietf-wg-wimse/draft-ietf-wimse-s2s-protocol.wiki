1. What is a workload Identity?
- used primarily for authorization, maybe also for audit/accounting (not trying to solve complex audit problems)
- Identity primarily identifies workload "type" within a domain/namespace 
- May also provide instance identifier, but this is not a primary focus 
- "string" with hierachy (at least including namespace)  over "object" for now 
- URI over JSON 

2. Binding of workload identity
- Binding to a cryptographic key (not bearer tokens)
- Binding to key over binding to identity bound to a key
- Decision point: cnf claim in token carry key vs. claim that points to a key
- Binding is not forgeable (cryptographically signed by authority) - probably public key based 
- Binding credential is issued by central authority, does not necessarily issue a key 
- Key is at least scoped to workload identity, key may be more narrowly scoped (per instance)
- Decision point: symmetric vs. asymmetric (choose one approach to begin with)

3. Verification of workload identity
- Accepting/verification credential require some proof of possession
- Resilience to replay of verification(?) - replay of an observed exchange by an attacker to gain advantage
- Resilience to loss of key


4. Credential Bootstrapping 
- Protocol for getting binding credential is out of scope (this is handled by something like SPIFFE)
- 
