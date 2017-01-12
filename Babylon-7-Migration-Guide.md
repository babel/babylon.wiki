## AST changes

* flow variance TBD

## Parsing changes

* Trailing commas after a rest-spread are not allowed by spec, and will now throw an error.
  This has previously not been released as the ESLint rule `comma-dangle` was enforcing exactly the opposite up to version `3.7`. To make babylon 7 work successfully together with ESLint on your codebase, ensure ESLint has been updated to at least `3.8.0`.