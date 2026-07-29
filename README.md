# Fettl Action Consumer

This repository is an external compatibility harness for the public,
source-free
[`hardmodelabs/fettl-action`](https://github.com/hardmodelabs/fettl-action)
distribution.

It exists to prove two things from a separate public repository:

- the immutable corrective ref resolves and runs on GitHub-hosted runners
- the moving `v0` alias can be promoted only after the immutable ref is proven

The workflow is intentionally manual-only. It does not run on push,
pull request, or schedule triggers.

Targets:

- `immutable` — runs
  `hardmodelabs/fettl-action@v0.19.23-action.1`
- `alias` — runs `hardmodelabs/fettl-action@v0`

This repository must remain source-free. It is not a mirror of the private
Fettl source repository.
