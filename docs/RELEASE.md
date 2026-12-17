# Releasing tsd 1.1.0

Linear: TIN-9251, under TIN-8889.

A release has three parts. The tag `v1.1.0` on `xoxd-ai/tsd`. The GitHub
release of that tag, with one asset, `tsd-1.1.0.tar.gz`. The module entry
`tsd` 1.1.0 in `xoxd-ai/bazel-registry`, whose `source.json` names that asset.

Steps marked **owner** need write access to `xoxd-ai/tsd` or
`xoxd-ai/bazel-registry`. The registry's `AGENTS.md` also reserves GitHub
release publication for an explicit operator go. Anyone can do the other
steps, from a fork.

`MODULE.bazel` is the only version site. `package.json`, the `npm_package`
in `BUILD.bazel` and `test/version.test.ts` already say 1.1.0.

## 1. Check the commit to tag

1. **Owner.** Merge the pull request that adds this file. Tag the commit it
   lands as on `main`. Call that commit `<sha>` below.
2. Read the GloriousFlywheel check runs on `<sha>`: `test` and `build`, from
   the `gf-xoxd-ai` App. Both must pass.

   ```sh
   gh api repos/xoxd-ai/tsd/commits/<sha>/check-runs \
     --jq '.check_runs[] | [.name, .conclusion] | @tsv'
   ```

3. Run the same targets locally from a clean checkout of `<sha>`:

   ```sh
   pnpm install --frozen-lockfile
   bazel --max_idle_secs=120 test //...
   bazel --max_idle_secs=120 shutdown
   ```

## 2. Tag

**Owner.** Sign the tag with the fleet key and push it to `xoxd-ai/tsd`:

```sh
git tag -s v1.1.0 <sha> -m "tsd 1.1.0 (TIN-8889)"
git push origin v1.1.0
```

A shipped tag is never moved. A fix ships as 1.1.1.

## 3. Build the release asset

The asset is `git archive` of the tag, without `archive/v0`. Two runs of
this command on one host gave the same bytes. Another gzip build may give
different bytes, so a rebuild elsewhere proves nothing alone. The download
compare in step 4 is the guard: the uploaded asset must match the file built
here.

```sh
git archive --format=tar --prefix=tsd-1.1.0/ v1.1.0 -- . ':(exclude)archive' \
  | gzip -n -9 > tsd-1.1.0.tar.gz
sha256sum tsd-1.1.0.tar.gz
echo "sha256-$(openssl dgst -sha256 -binary tsd-1.1.0.tar.gz | base64)"
```

The second line is the hex digest. The third is the SRI `integrity` for
`source.json`. `dist/cli/main.js` keeps its execute bit in the archive.

Before upload, build the archive as an external module. Make a scratch
registry that holds `modules/tsd/1.1.0/` as in step 5, with a `file://` URL
in `source.json`. Then, in an empty workspace whose `MODULE.bazel` holds only
`bazel_dep(name = "tsd", version = "1.1.0")`:

```sh
bazel --ignore_all_rc_files --max_idle_secs=120 build \
  --registry=file://<scratch registry> --registry=https://bcr.bazel.build \
  @tsd//:pkg
bazel --ignore_all_rc_files --max_idle_secs=120 test \
  --registry=file://<scratch registry> --registry=https://bcr.bazel.build \
  @tsd//:test @tsd//:dist_test @tsd//:pkg_test @tsd//:core_pkg_test
bazel --ignore_all_rc_files --max_idle_secs=120 shutdown
```

Use the registry's `.bazelversion`, 9.2.0, which is also tsd's. The
registry's consumer check runs Bazel the same way, with no rc file and no
flag. A consumer needs no rules_ts flag,
because `//:lib` names its transpiler.

## 4. Publish the GitHub release

**Owner.** Create the release on the pushed tag and attach the asset:

```sh
gh release create v1.1.0 tsd-1.1.0.tar.gz --repo xoxd-ai/tsd \
  --verify-tag --title "tsd 1.1.0" --notes-file <notes>
```

The notes say what 1.1.0 changed: the entry `@tinyland/tsd/core`, whose
import graph holds no svelte and no Kit, and the optional `@sveltejs/kit`
peer that 1.0.0 declared, now dropped. See the README.

Then anyone checks that the uploaded bytes are the ones built:

```sh
curl -fsSL -o check.tar.gz \
  https://github.com/xoxd-ai/tsd/releases/download/v1.1.0/tsd-1.1.0.tar.gz
sha256sum check.tar.gz tsd-1.1.0.tar.gz
```

## 5. Open the registry entry

Anyone opens the pull request to `xoxd-ai/bazel-registry`, from a fork
branch. Read that repository's `AGENTS.md` and `README.md` first. The entry
is three new files. No existing file changes.

`modules/tsd/metadata.json`:

```json
{
  "homepage": "https://github.com/xoxd-ai/tsd",
  "maintainers": [
    {
      "name": "tinyland",
      "email": "tinyland@tinyland.dev"
    }
  ],
  "versions": [
    "1.1.0"
  ],
  "yanked_versions": {}
}
```

`modules/tsd/1.1.0/MODULE.bazel`: a byte copy of `MODULE.bazel` at the tag.

```sh
git show v1.1.0:MODULE.bazel > modules/tsd/1.1.0/MODULE.bazel
```

`modules/tsd/1.1.0/source.json`, with the integrity from step 3:

```json
{
  "url": "https://github.com/xoxd-ai/tsd/releases/download/v1.1.0/tsd-1.1.0.tar.gz",
  "strip_prefix": "tsd-1.1.0",
  "integrity": "sha256-<base64 digest from step 3>",
  "archive_type": "tar.gz"
}
```

The URL is a versioned release asset, one of the source shapes that
`scripts/validate-registry.mjs` allows. The checks on that pull request:

| Check | Where it runs | What it proves for tsd |
| --- | --- | --- |
| `validate` | GF row, every pushed head, fork heads included | SRI integrity, an allowed source host, `metadata.json` and `MODULE.bazel` agree on name and version |
| `immutability-gate` | GF row, every pushed head | the change adds a version directory and edits no shipped one |
| `trusted-private-consumers` | Actions job, on `main` and on a pull request whose branch is in the registry repository | builds `@tsd//:pkg` in an empty consumer, the newest listed version of each touched module |

`trusted-private-consumers` never runs for a fork pull request. A fork entry
is first built by that job on the `main` push after merge. **Owner:** to see
it before merge, push the same branch to `xoxd-ai/bazel-registry` itself. Its
`touched-modules.mjs` builds `//:pkg` by default, so tsd needs no override
there.

A developer runs the two GF rows with `just check` and `just
immutability-gate` after `gf-reapi-credhelper login https://gf.xoxd.ai`.
`node scripts/validate-registry.mjs` runs the static checks with no login.

**Owner.** Merge the registry pull request. The registry's ruleset on
`main` has no bypass, and only the owner can change it (TIN-9251 comment
`6dd28d48`). So the merge is the owner's. Nobody weakens the ruleset to land
this entry. No step here adds a hosted runner or an npm publish.

## 6. After the registry merge

1. Move each consumer to the tag. latranslate and xoxd.ai take tsd as a
   pnpm git dependency, `github:xoxd-ai/tsd#<sha>`, not as a `bazel_dep`.
   Each changes `<sha>` in its `package.json` to the full commit of
   `v1.1.0` and runs `pnpm install` to relock. xoxd.ai's
   `scripts/check-bazel-npm-pin-parity.mjs` requires that specifier and
   forbids Bazel from also linking tsd, so no Bazel change goes with it.
2. Point the README's "Build and test" section at the registry for a future
   Bazel consumer. That consumer pins the registry to a commit in its
   `.bazelrc` and writes `bazel_dep(name = "tsd", version = "1.1.0")` with no
   `git_override`.
3. Post the tag, the asset digest and the registry pull request on TIN-9251.
