# Contributing

Thanks for helping. This file is the default for every Restore Hub repo that has no CONTRIBUTING of its own.

1. Open an issue first for anything bigger than a typo, so we can agree on the approach.
2. Fork, branch from `main`, keep the change focused.
3. Run the repo's checks before you push (see its README; usually `npm test` or `pytest`).
4. Never commit API keys (`rh_...`), webhook secrets or `.env` files. Use `.env.example` for new variables.
5. Open a pull request using the template. CI must pass.

API behaviour questions belong in [support](SUPPORT.md), not in an SDK issue.
By contributing you agree your work is released under the repo's MIT license.
