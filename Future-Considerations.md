# Security

## Manager Login

The OAIO manager plugin is free to implement any kind of authentication it likes. However, this would naturally block the host application whilst it occurs. 

We need to consider not just the initial log-in, but also expiring tokens that may require another log-in mid session.

## Plugin Signing

Verifying the source of a plugin is crucial in preventing supply-chain attacks.


