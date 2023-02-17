# Security

## Manager Login

The OAIO manager plugin is free to implement any kind of authentication it likes. However, this would naturally block the host application whilst it occurs. 

We need to consider not just the initial log-in, but also expiring tokens that may require another log-in mid session.

## Plugin Signing

Verifying the source of a plugin is crucial in preventing supply-chain attacks.

# C API

Following on from developing a C API prototype as part of a Sprint 100 (the README of which can be found [here](https://github.com/feltech/OpenAssetIO/tree/prototype/sprint100CAPI/src/openassetio-core-c)), documented below are a couple of design considerations that came up during that work.

* C99 does not have a native `bool` type, we must `#include <stdbool.h>`. This is not obvious if all unit tests are compiled by a C++ compiler. Similarly, global `const` variables are not considered valid when defining the values within an `enum` declaration - they must be actual hardcoded integer constants. Again, not flagged when using a C++ compiler.
* When binding functions that return a handle to an object held by a `shared_ptr`, be sure to check the `shared_ptr` is initialised (and have some error handling if it is not). E.g. `Context::locale` can legitimately be uninitialized. Returning a handle to an uninitialized object is a recipe for segfaults.
* Exception-safety.  This affects the complexity of the C API wrapping potentially-throwing C++ functions (since C doesn't have exceptions). There are three broad categories: 
   - Functions that can throw exceptions as part of normal program flow. We just have to handle this through some mechanism - currently an error code and message..
   - Functions explicitly or implicitly `noexcept`, which are guaranteed not to throw and so much more trivial to wrap in C functions.
   -  More interestingly, functions that can _technically_ throw exceptions, but we may convince ourselves are essentially `noexcept`. For example, for many standard library functions the only potential exception is `std::bad_alloc`, i.e. when memory has run out, which could be seen as catastrophic enough to treat as `noexcept`.
* Error messages. Currently the client of the API provides fixed size storage that can be stuffed with any error message. A fixed size makes binding much more straightforward, but obviously limits the length of error messages. We should perhaps find an alternative.
* `const`-correctness. A handy feature of the C opaque handle pattern we use is that two handles can point to the same (incomplete, ignored) C type, with the only difference being `const`. That then allows us to enforce const-correctness, such that non-const handles can be passed to const functions, but not vice-versa.
* Out-parameter location in C function signatures. Currently we have a pattern of `ErrorCode (*)(ErrorMessage*, Out*, Handle, Param1, Param2, ...)`.  The ambiguity here is that `Out` may be a pre-existing object to be mutated, or empty storage where a new object should be placed. We should probably distinguish between those two cases and decide what the function signature should look like.
* For functions that do not return an error code, we may be tempted to use the return type for the output of a C function, rather than out-parameters. One idea is that any object that must be explicitly destroyed by the caller should be fed as an out-parameter. If we have such a pattern and stick to it, then devs can see at-a-glance when they need to explicitly destroy an object "returned" by a function.





