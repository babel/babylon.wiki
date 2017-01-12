## Node Environment Support

PR [#282](https://github.com/babel/babylon/issues/282)

Babylon 7 dropped support for Node version `<4.2`. Ensure you have at least version `4.2` installed. We prefer to always use the latest LTS version (currently `6.9.x`) of Node.

## AST changes

* flow variance TBD

## Parsing changes

Trailing commas after a rest-spread are not allowed by spec, and will now throw an error.
> This has previously not been released as the ESLint rule `comma-dangle` was enforcing exactly the opposite up to version `3.7` of ESLint. To make Babylon 7 work successfully together with ESLint and `comma-dangle` on your codebase, ensure ESLint has been updated to at least `3.8.0`.