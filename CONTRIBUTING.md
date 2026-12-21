# Branching and releases

| Branch | Purpose |
|---|---|
| `master` | Live game (GitHub Pages). Only UAT-approved code. Every release is tagged `vX.Y.Z`. |
| `release/vX.Y.Z` | Integration and UAT branch for one version. |
| `feature/<name>` | One feature. Cut from the release branch. |
| `fix/<name>` | Bug found during UAT. Cut from the release branch. |
| `hotfix/<name>` | Urgent fix for the live game. Cut from `master`, merge into `master` and back into the release branch. |

## Flow

1. Cut `release/vX.Y.Z` from `master`.
2. Cut `feature/<name>` from the release branch. Build and test it locally.
3. Open a pull request into the release branch. Merge it.
4. When the release is ready, run UAT from the release branch:
   `python3 -m http.server 8001`, then open `http://<your-mac-ip>:8001` on a phone on the same Wi-Fi.
5. After UAT passes, open a pull request from the release branch into `master`. Merge it.
6. Tag the merge commit `vX.Y.Z` and push the tag. GitHub Pages updates from `master`.

`master` accepts changes through pull requests only. Never commit to it directly.

Versions: `MAJOR.MINOR.PATCH`. New feature = MINOR. Fix only = PATCH. Big redesign = MAJOR.

`v1.0.0` is the baseline: portrait phone game with the man-as-bird sprite and a smaller hit box.
