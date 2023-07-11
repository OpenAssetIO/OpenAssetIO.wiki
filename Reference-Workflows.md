## Context access usages

### kRead
- [API] "I am resolving a reference and intend to consume the resulting data".
- [UI] "Let the user pick an entity reference that points to a single entity of the specified trait set".

### kReadMultiple
- [UI] "Let the user pick multiple entity references that each point to a single entity of the specified trait set".

### kWrite
- [API] "I am resolving a reference and intend to use the resulting data to inform a write/generation process".
- [UI] "Let the user pick (or derive) an entity reference that can be used to generate a single entity of the specified trait set" This may be an existing entity (to create a new version), or something entirely new".

### kWriteMultiple
- [UI] "Let the user pick (or derive) an entity reference that can be used to register multiple new entities of the specified trait set".


