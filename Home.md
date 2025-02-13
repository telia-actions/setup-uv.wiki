## Syncing release tags

This is a short guide to manually updating tags from the original repository.

```sh
# Fetch remote tags.
# NOTE: `--force` is required to replace existing tags, e.g. point v5 to the latest semver.
git fetch --tags --prune --force https://github.com/astral-sh/setup-uv.git

# Push the tags to this forked repository.
# NOTE: `--force` is again needed to replace existing tags that point to old semvers.
git push --tags --force
```