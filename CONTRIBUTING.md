# Contributing

Build, test and project layout are in the README's [Development](README.md#development) section.

## Branches and commits

Branch off `main` and open the pull request back into `main`. Name the branch
`<type>/<short-description>`, with a type from the commit list below and the description in
lowercase kebab-case:

```
feat/login-reset-hint
fix/health-expired-cert
docs/catalog-status
ci/fix-snyk
chore/local-test-script
```

Security fixes use `fix/` too (`fix/update-standard-library-vuln`). A branch that collects a whole
release is named for the version, like `feat/1.1.0`. Small related changes can share a branch, but
split unrelated work so each pull request is easy to review and to revert.

Commits follow [Conventional Commits](https://www.conventionalcommits.org/) on a single line:
`type(scope): summary`, with the summary in lowercase and the imperative, as in
`fix(preview): bound RTF unicode escapes to 16 bits`. The types are `feat`, `fix`, `docs`,
`refactor`, `perf`, `test`, `build`, `ci`, `chore`, `style` and `revert`. The scope is optional and
names the area touched, such as `ui`, `upload`, `preview`, `auth` or `deps`. The commitlint check
lints every commit in a pull request and rejects a line over 100 characters. Pull requests are
merged with a merge commit, so each commit reaches `main` as written. Give the pull request a title
in the same format; the title GitHub suggests from the branch name doesn't fit.

If `main` moves on while a branch is open, merge it in with `git merge origin/main` instead of
rebasing a branch that's already pushed. Delete the branch after it merges. Releases are cut by
pushing a `v*.*.*` tag on `main`, which builds, signs and publishes the image.

## Testing a branch

`scripts/local.sh` builds the image from whatever is checked out and runs it in Docker with the
same restrictions as a real install (read-only, non-root, no capabilities), at
`https://localhost:8443`. Files live in `~/strata-local`, so your passphrase and test files carry
over between branches.

```bash
git switch some-branch
./scripts/local.sh          # build and (re)start; prints the setup code on first run
./scripts/local.sh logs     # follow the logs
./scripts/local.sh down     # stop it
./scripts/local.sh reset    # delete ~/strata-local and start fresh
```

The startup log line names the branch and commit it was built from. `STRATA_LOCAL_PORT` and
`STRATA_LOCAL_DIR` change the port and the folder.

## Updating dependencies

Both halves pin exact versions, so nothing changes until someone updates it on purpose. CI's
govulncheck job runs on every pull request, and a newly published advisory can fail a pull request
that touched nothing related. The log names the module or Go release that fixes each finding. Snyk
checks `go.mod` and the npm lockfile on pull requests and every Monday.

### Go modules

In `backend/`:

```bash
go list -m -u all                    # list modules with updates
go get golang.org/x/net@latest       # update one module
go get -u ./...                      # or update everything to its newest minor/patch release
go mod tidy
go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...
go test -race ./...
```

Commit `go.mod` and `go.sum` together. `go get -u` never crosses a major version, because a new
major has its own import path (`.../v3`); that move means editing imports.

### Go itself

A finding in the standard library (`net/http`, `encoding/json` and so on) is fixed by a newer Go
release, not by `go get` on a module. The Go version lives in two places that have to match:

```bash
cd backend && go get toolchain@go1.27.5                              # CI reads this from go.mod
docker buildx imagetools inspect golang:1.27.5-alpine | grep -m1 Digest
```

Put the new tag and digest on the `FROM golang:...` line of the Dockerfile. The image builds with
`GOTOOLCHAIN=local`, so it uses whichever Go the base image ships: if only `go.mod` changes, CI goes
green but the released image still has the old Go. Leave the `go 1.26.9` line alone; it is the
oldest Go that can build Strata, not the one it is built with. The node and distroless images are
pinned the same way and update with the same `imagetools` command.

### npm packages

In `frontend/`:

```bash
npm outdated
npm install --save-exact dompurify@3.5.0
npm test && npm run build
```

`--save-exact` keeps `package.json` free of `^` ranges, like the rest of the file. Commit
`package.json` and `package-lock.json` together: CI and the Dockerfile install with `npm ci`, which
fails when the two disagree.
