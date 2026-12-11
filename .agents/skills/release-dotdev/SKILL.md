---
name: release-dotdev
description: Release the dotdev website by confirming a version, committing and pushing its bump, publishing a tagged GitHub release with brief notes, and monitoring the Docker build and GHCR image. Fix release failures with incremental RC releases.
---

# Release dotdev

Run this from the dotdev checkout. A release request authorizes the selected release and the recovery loop below. Creating or editing this skill alone does not authorize a release.

## Inspect the release state

- Read `AGENTS.md`, `package.json`, the root entries in `package-lock.json`, `.github/workflows/publish.yaml`, and `Dockerfile`. Preserve the project's trailing slash rule for website URLs.
- Inspect the worktree, branch, upstream, remote default branch, recent commits, remote tags, and published GitHub releases. Fetch before choosing a version. Infer the repository from the remote rather than hardcoding an account.
- Use the developer's requested branch. Otherwise use the remote default branch. Do not release an unrelated feature branch or include uncommitted developer work without their direction. Do not reset, stash, or overwrite their edits. Resolve release-local changes separately when possible.
- Compare the package version with remote tags and releases. An untagged package bump is still relevant to the next version. Use the last published release reachable from the release commit as the release notes baseline. If none exists, summarize the initial release.

## Confirm the version

Suggest exactly one RC bump, one minor bump, and one major bump, computed from current state. This repository currently uses `MAJOR.MINOR-rcN` in both manifests and `vMAJOR.MINOR-rcN` for tags. Preserve the convention found at invocation time. Do not normalize it through `npm version`, which expects standard SemVer.

For example, with package version `5.7-rc2` and no newer occupied versions, offer:

- RC bump: `5.7-rc3`, recommended for another candidate of the same release.
- Minor bump: `5.8-rc1`, for the next feature release.
- Major bump: `6.0-rc1`, for a major release.

Check remote tags and releases for collisions. Advance an occupied candidate to the next unused RC in its series. When there is no RC suffix, start the RC option on the next minor base so it advances beyond the current stable version. Minor and major candidates start at `rc1` unless that series already has candidates. Explain the recommendation briefly using the changes since the baseline.

Use an available question tool, such as `request_user_input` or `request_user_input_async`, to present the three actual versions and permit a custom version. If the tool is unavailable in this mode, ask in chat. State that failed releases may require incremental RC retries. Wait for an explicit selection before editing manifests, committing, pushing, tagging, or publishing. A suggested or preselected answer is not confirmation. If the developer already explicitly confirmed the exact version for this release in the conversation, use it without asking again.

## Prepare and publish

1. Update only `package.json.version`, `package-lock.json.version`, and `package-lock.json.packages[""].version`. Preserve other lockfile data and formatting. Use a JSON-aware edit rather than a dependency update or an automatic version/tag command.
2. Run the dependency installation and build used by CI, currently `npm ci` and `npm run build`. Apply focused checks for any fixes. Inspect the diff and ensure all three version fields agree before committing. Fix release-related failures before publishing.
3. Write brief release notes from commit messages and relevant diffs between the baseline and the intended release commit. Summarize user-visible changes and material build fixes. Omit version-only commits and unsupported claims. Use a temporary notes file outside the checkout when passing multiline text to a CLI.
4. Commit the version bump, for example `Bump version from 5.7-rc2 to 5.7-rc3`, and push the release branch. Stage explicit paths. A rejected push requires inspecting the new remote state and rerunning affected checks, never force-pushing. Confirm the remote contains the intended commit.
5. Recheck that the selected tag and release do not exist. Create the new tag at the exact pushed commit and push that tag explicitly. Never move, delete, or reuse a published tag. If a matching tag already exists from this invocation, resume only after verifying its commit and release state.
6. Create and publish the GitHub release for that existing tag, with the prepared notes. Use supported release tools when available, otherwise `gh release create` with `--verify-tag`, `--title`, and `--notes-file`. Mark RC versions as prereleases and do not mark them latest. Mark a stable version according to the confirmed release intent. Verify the release is published and points to the expected tag and commit.

The current workflow listens to `release: types: [created]`, not branch or tag pushes. Create a published release directly. Do not create a draft and assume publishing it later will trigger this workflow. Reinspect this trigger if the workflow has changed.

## Watch the build and artifact

- Find the run of `.github/workflows/publish.yaml` associated with this release tag and commit. Follow that run through completion with available CI tools or bounded `gh run view` checks. Keep the developer informed while waiting. PR checks or an older successful workflow do not establish release success.
- If no matching run appears, inspect the release event, workflow trigger, and Actions state. The current workflow also permits `workflow_dispatch`; use it against the exact tag only after checking its checkout and image-tag behavior. Avoid duplicate builds. An event or workflow fix requiring changed code needs a fresh release tag.
- Inspect failed jobs and logs. This workflow requires the `POSTHOG_KEY` Actions secret and publishes to GHCR using the repository token. Do not expose secrets. Missing credentials, environment approval, or registry permissions may require developer intervention.
- Success requires the release build to finish successfully and the expected container image to exist in GHCR. Currently the `build-and-push-image` job publishes `linux/amd64` and `linux/arm64/v8`; this image is the release artifact, and an attached ZIP is not required.
- Derive the actual image references and digest from Docker metadata and build output. Do not assume the `v` prefix survives image-tag generation. Inspect the published manifest, for example with `docker buildx imagetools inspect`, and verify the expected platforms and digest against the run. Check any additional artifacts if the workflow now produces them. A successful job without artifact verification is incomplete.

## Recover with incremental RCs

For a transient runner or network failure, retry the same run once when no code change is needed. For a release defect, inspect the logs, fix the cause, run the relevant checks, and commit the fix. Keep fixes within the website's release scope.

After a code or workflow fix, increment the RC for the same release base, skipping every occupied tag or release. Update all three version fields, commit and push, create a fresh tag and published prerelease with brief corrective notes, and watch and verify it as above. Do not request another version confirmation for each incremental RC within the approved release series.

If the original choice was stable, use the next minor RC series for recovery unless the developer already specified a recovery series. State the new candidate before publishing it. Do not silently promote a successful RC to stable or deploy it to a server outside the release workflow.

Allow at most three new recovery RC releases per invocation. Stop sooner if progress requires unavailable access, a developer decision, or work beyond release repairs. Report the failure and what is needed. Never claim success while CI or artifact verification is pending. Keep failed releases and tags intact and identify the successful replacement in the final report.

Finish with the final version, linked GitHub release and workflow run, image reference and digest, verified platforms, and any unresolved blocker. Keep the report brief. Publishing a container alone does not prove the live website has deployed it.
