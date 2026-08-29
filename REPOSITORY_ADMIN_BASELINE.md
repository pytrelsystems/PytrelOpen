# Repository Administration Baseline

This checklist is for Pytrel Systems LLC repository administrators. It describes the GitHub controls that should accompany the public documentation release.

## Main branch

- Protect `main` from direct pushes.
- Require a pull request for changes to public material.
- Require at least one maintainer review before merge.
- Require conversation resolution before merge.
- Limit bypass authority to designated release maintainers.

## Public surfaces

- Keep Issue forms enabled and blank issues disabled.
- Review whether Wiki and Projects should remain enabled during the documentation-only phase.
- Do not enable Pages, package publication, or automated release publishing without a documented public-release scope.

## Security and privacy

- Enable private vulnerability reporting before the first Code Release.
- Enable GitHub secret scanning and push protection when code or configuration files are released.
- Review repository collaborators and organization teams at each public release.

## Code Release Gate

Before any technical material is released, confirm the requirements in [PUBLIC_RELEASE_POLICY.md](PUBLIC_RELEASE_POLICY.md), record the release decision, and update [RELEASE_STATUS.md](RELEASE_STATUS.md).

This checklist does not itself authorize a technical release.
