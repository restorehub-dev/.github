# .github

[![ci](https://github.com/{{GH_ORG}}/.github/actions/workflows/ci.yml/badge.svg)](https://github.com/{{GH_ORG}}/.github/actions/workflows/ci.yml)

Organization defaults for Restore Hub:

- `profile/README.md`: the org profile page.
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`: used by every repo that lacks its own.
- `.github/ISSUE_TEMPLATE`, `.github/pull_request_template.md`: default issue and PR forms.
- Reusable workflows: `reusable-node-ci.yml`, `reusable-python-ci.yml`, `reusable-secret-scan.yml`.

```yaml
jobs:
  ci:
    uses: {{GH_ORG}}/.github/.github/workflows/reusable-node-ci.yml@main
    with: { node-version: "20", run: "npm test" }
```

Replace `{{GH_ORG}}` with the GitHub organization name before publishing.
