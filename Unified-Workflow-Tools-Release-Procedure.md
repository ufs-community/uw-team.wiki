## For software releases, which may include documentation updates:

1. Create a release branch named for the new `<major>.<minor>.<patch>` version (e.g. `2.1.0`) in the `ufs-community/uwtools` repository. Create the branch directly from `main` for major- or minor-version releases, or from a previous release branch for bug-fix releases (e.g. bug-fix release branch `2.1.1` created from previous release branch `2.1.0`). This step must be performed by a repo admin, as creation of new branches is restricted.
2. If the newly created branch is correct for release as-is, skip to step 4. Otherwise, target it with a PR from a fork and perform any of the following tasks that are appropriate:
     1. Update the version number using the _Update the version number_ procedure, below.
     2. Apply any required updates (e.g. bug fixes). This might include [cherry picking](https://git-scm.com/docs/git-cherry-pick) or otherwise selectively applying diffs from other branches.
     3. For updates to old releases, consider whether CI logic under `.github` needs to be updated. This should be uncommon: If the package built in CI previously it should do so again. But certain changes to the repository configuration (e.g. names of repository secrets used in CI workflows) might require updates.
     4. As a meta-procedure, consider whether similar bug fixes etc. should be applied to other releases. For example, it may be appropriate to accompany a `2.1.0`-to-`2.1.1` bug-fix release with a `2.2.0`-to-`2.2.1` release fixing the same bug for the `2.2.x` series.
3. Merge the PR to the new release branch.
4. Run the _Release_ CI workflow against the new release branch via the GitHub web interface:
     1. On the _Actions_ page, click **Release** under _All workflows_ in the left pane.
     2. Click the **Run workflow** pull-down, select the new release branch, then click the green **Run workflow** button.
     3. Wait for the workflow to complete, then confirm publication of the new package on [anaconda.org](https://anaconda.org/ufs-community/uwtools/files) and [PyPI](https://pypi.org/project/unified-workflow-tools/).
5. Create a GitHub release for the new version via the GitHub web interface:
     1. Click **Releases**, then **Draft a new release**.
     2. Set **Target** to the new release branch.
     3. Click **Choose a tag**, then enter the version number with a "v" prefix, e.g. `v2.1.0` for version `2.1.0`. This ensures that the tag name is distinct from the release branch name. Click **+** below the text-entry field to create the new tag when the release is published.
     4. Set the _Previous tag_ appropriately. For major- or minor-version updates, the previous release is the latest minor release. For patch-version updates, the previous release is the latest patch release.
     5. Enter the _Release title_ to match the tag (e.g. `v2.1.0`).
     6. Click **Generate release notes** to pre-populate the release-description text box.
     7. Edit the pre-populated notes.
          1. Edit the `What's Changed` section to provide a synopsis of the release's high points. Use the list of PRs/commits as a guide, but summarize.
          2. Remove the `New Contributors` section, if present.
          3. Retain the `Full Changelog` section as generated.
     8. Ensure that _Set as the latest release_ is selected if this is the very latest `uwtools` version (but not if it is, say, a bug-fix release for an older version).
     9. Click the green **Publish release** button.
6. On `main`, follow the _Update the version number_ procedure, below, to set the version number for the **next expected** `major.minor.0` release.

Read the Docs will build and publish documentation for the new release due to having been notified about it by a webhook on the GitHub repository. As an RtD admin, visit [the versions page](https://readthedocs.org/projects/uwtools/versions/) and

1. Click _+ Add version_, enter the new release's `<major>.<minor>.<patch>` branch name in the search box, click the branch name (not the `v`-prefixed tag) when it appears, **enable** _Active_ and **disable** _Hidden_, then click _Update version_.
2. From the main _Versions_ page, if any `v`-prefixed tags appear in the list, click its `...` menu, select _Configure version_, **disable** _Active_, **enable** _Hidden_, then click _Update version_.

## For documentation-only updates to existing releases:

- Target the appropriate release branch with a PR updating content under `docs/`.
- Only content under `docs/` may change.
- Merge the PR.
- Read the Docs will be notified of commits to monitored branches and will rebuild and publish the updated docs under the existing version.
- Update the out-of-date tag (see procedure below).

## Update an out-of-date tag after a documentation-only update

In a fresh or up-to-date clone of the main repo (not a fork):

- Check out the branch: `git checkout <major>.<minor>.<patch>`.
- Confirm that the `v<major>.<minor>.<patch>` tag points to a non-`HEAD` commit in the output of `git log`.
- Update the tag locally: `git tag v<major>.<minor>.<patch> --force`.
- Confirm that the `v<major>.<minor>.<patch>` tag now points to  the `HEAD` commit in the output of `git log`.
- Push the tag: `git push origin tag v<major>.<minor>.<patch> --force`.

This step must be performed by a repo admin.

## Update the version

Update the `info.json` resource file, setting `version` to the required version. Then, in a base conda environment with the `condev` package installed (i.e. not in a development shell), run `make meta`, which will update `recipe/meta.json` based on the updated `recipe/meta.yaml` and `info.json`.