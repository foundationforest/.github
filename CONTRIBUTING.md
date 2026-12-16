# Contributing to Forest

Forest is a test network for now. Everything can still change, and that is the point: read it, try it, and tell us where it breaks. The map of all of Forest is on [the front page](https://github.com/foundationforest).

## Found a hole, or something unclear?

Open an issue on the repo the part lives in:

| Repo | What lives there |
|---|---|
| [standards](https://github.com/foundationforest/standards) | The rules every app and service shares |
| [shapes](https://github.com/foundationforest/shapes) | What a listing and a review hold in each market |
| [services](https://github.com/foundationforest/services) | The host, the verifier and the index we run |
| [app](https://github.com/foundationforest/app) | The app, and the connector for AI apps |
| [site](https://github.com/foundationforest/site) | The landing page |

Not sure which one? Pick the closest. No GitHub account? Write to support@forest.foundation.

A good issue says what you expected, what you found instead, and how to see it. "This sentence confused me" is a good issue too.

If what you found could expose someone's data or keys, see [SECURITY.md](SECURITY.md) first.

## Want to change something?

Open a pull request on the same repo. One change, said in plain words, is easiest to read.

- **A new market:** the [shapes README](https://github.com/foundationforest/shapes#propose) says how to propose one.
- **A promise:** each README has a Promises list, what that part guarantees to anyone building on it. A pull request never changes a promise as a side effect: open an issue first.
- **Checks:** each repo's own checks run on your pull request.

The Forest Foundation reviews every pull request in the open.

## Licenses

Your contribution is published under the license of the repo it goes to: Apache-2.0, and CC0 for shapes.
