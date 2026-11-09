# Repository security

The repository protects two things: the code on `main`, and the signing key that every Reticle installation trusts as a root certificate.

## Rulesets

**Protect main** (default branch):

- Every change goes through a pull request. Direct pushes are blocked, including yours.
- The `build` check from CI must pass, and the branch must be up to date with `main`.
- All review conversations must be resolved before merging.
- Pull requests merge by rebase only.
- Force pushes and deleting the branch are blocked.
- Nobody can bypass these rules.

**Protect release tags** (`refs/tags/v*`):

- Only repository admins can create, move or delete `v*` tags.
- Because of this, a published release can't be quietly pointed at different code.

To change either ruleset, go to **Settings → Rules → Rulesets**.

## Release environment

The `release` environment holds `SIGNING_CERT_PFX` and `SIGNING_CERT_PASSWORD`.

- Only runs from `v*` tags can use it.
- Each run waits for a required reviewer (the repository owner) to approve it.
- There are no repository-level secrets, so other workflows and branches can't read the key.

See [[Release Process|Release-Process]].

## GitHub Actions

| Setting | Value |
|---|---|
| Allowed actions | GitHub-owned actions only (`actions/*`) |
| SHA pinning | Required. Actions must be referenced by full commit SHA. |
| Default `GITHUB_TOKEN` permissions | Read-only. Workflows ask for more in their `permissions:` block. |
| Actions can approve pull requests | No |
| Workflow runs on fork pull requests | Need approval for all outside contributors |
| `actions/checkout` | `persist-credentials: false` |

Dependabot (`.github/dependabot.yml`) opens weekly grouped pull requests that update the pinned actions and NuGet packages.

## Code security

| Feature | Status |
|---|---|
| Dependabot alerts | On |
| Dependabot security updates | On |
| Secret scanning | On |
| Push protection | On. Pushes that contain known secret formats are blocked. |
| Private vulnerability reporting | On. See `SECURITY.md`. |

## Wiki

Only repository collaborators can edit the wiki (**Restrict editing to collaborators only**). Wiki edits go live immediately, without a pull request or review.

## Your account

Branch rules don't help if someone takes over the account that owns the repository. Make sure your GitHub account uses two-factor authentication, preferably a passkey or security key. You can check at **Settings → Password and authentication**.
