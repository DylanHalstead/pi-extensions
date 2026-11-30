# Contributing

I maintain these extensions for my own setup. Bug reports and fixes are welcome.
For bug reports, include your Pi version and steps to reproduce the problem.

Use the Node and pnpm versions in `.tool-versions`. From the repository root:

```sh
pnpm install --frozen-lockfile
pnpm format
pnpm verify
```

Keep changes focused and add a regression test when practical. Try the changed
behavior in Pi before opening a PR; automated checks don't cover terminal
interaction or authentication.

## Release one extension

1. Bump the extension's `package.json` version and add a matching `## <version>`
   entry to its `CHANGELOG.md`.
2. Run `pnpm verify` and land the commit on `main`.
3. Tag that commit as `pi-<extension>-v<version>` and push only that tag.

```sh
git tag pi-inline-skills-v0.1.3
git push origin refs/tags/pi-inline-skills-v0.1.3
```

If the npm download check fails, rerun Publish on the same tag.
