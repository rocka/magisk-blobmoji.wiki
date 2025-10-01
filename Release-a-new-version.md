How to release a new verison (example: https://github.com/rocka/magisk-blobmoji/commit/311ca5c73ebc628a8b069ed547f2af467742a622 )

- Update `TAG` and `SHA256` in build.sh, this is the upstream tag
- Update `version` and `versionCode` in module.prop
- Update `verison`, `versionCode` and `zipUrl` in update.json
- Write changelog in README.md
- `git commit`
- Make a signed tag
    git tag -a -s -m <msg> <tag_name>
- `git push` and `git push --tags`, then GitHub Actions will create the release