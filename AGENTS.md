# Working in the Papyria fork of pandoc

This is [Papyria](https://github.com/papyria)'s fork of
[jgm/pandoc](https://github.com/jgm/pandoc). Read this before you change anything
here, whether you are a person or an agent. Most of it is about git: which branch a
change goes on, and where it must never go.

We build our own pandoc because we depend on fixes that no pandoc release has yet. We do not want a fork that drifts
away from upstream. Every patch we carry is on its way upstream, and we drop it as
soon as a pandoc release includes it.

## The rules

1. **Every patch is on its own `fix-<topic>` branch**, branched from `upstream/main`.
   One logical change, one commit if possible.
2. **Every patch has a test**: a `test/command/<issue>.md` command test that fails
   without the fix. Run the whole suite before pushing (see [Build and test](#build-and-test)).
3. **Never merge a patch into `main`.** `main` mirrors `upstream/main`. The only
   commits on it that jgm/pandoc does not have are the ones that touch `AGENTS.md`.
   A pull request into this fork's `main` is always wrong, whatever it changes
   besides this file, with one exception: a patch's
   [draft PR](#the-draft-pr), which stays a draft and is never merged.
4. **We build from an integration branch, `X.Y-papyria`**: the pandoc release tag
   `X.Y` with every patch that release lacks cherry-picked onto it (`-x`). Never
   from `upstream/main`, which ships unreleased changes we have not asked for.
5. **Every patch goes upstream**, as an issue and a pull request on jgm/pandoc that
   follows pandoc's own conventions (below). First it bakes on the integration branch
   while we try it on real documents. We open the upstream issue only once we have
   learned that the patch is good. A patch we never intend to send upstream is not
   allowed. While it bakes, it has a row in
   [Carried patches](#carried-patches) and an open Papyria Linear issue that stays open
   until the upstream PR exists.
6. **Before you write a patch, check upstream.** Search jgm/pandoc's issues, pull
   requests and the commits on `main` since the last release. If upstream has already
   fixed it, carry upstream's commit instead (see
   [A fix upstream has merged](#a-fix-upstream-has-merged-but-not-released)).

## Branches

| Branch | What it is | Who changes it |
|---|---|---|
| `main` | `upstream/main`, plus `AGENTS.md`. | Syncing with upstream, and edits to this file. |
| `fix-<topic>` | One patch, on `upstream/main`. The head branch of its upstream PR. | The patch author. Rebased on `upstream/main` regularly. |
| `X.Y-papyria` | Release tag `X.Y` plus every patch it lacks, cherry-picked with `-x`. What we build. | Whoever adds a patch or moves to a new release. |

```mermaid
gitGraph
    commit id: "3.13" tag: "3.13"
    branch 3.13-papyria
    checkout main
    commit id: "upstream 1"
    branch fix-topic
    commit id: "fix + test"
    checkout main
    commit id: "upstream 2"
    checkout 3.13-papyria
    cherry-pick id: "fix + test"
```

`main` keeps following upstream. A patch starts from `main` and is cherry-picked
onto the integration branch, never merged into `main`. The integration branch starts
from a release tag and never takes anything from `main` except a cherry-picked patch.

## Workflow

### A new patch

1. Check upstream first (rule 6).
2. Write down a minimal, reproducible example: the smallest input, the command, what
   pandoc writes and what it should write. Never a customer's document. It becomes
   the test now and the upstream issue later.
3. `git fetch upstream && git switch -c fix-<topic> upstream/main`.
4. Make one logical commit with a test under `test/command/<topic>.md`. Follow
   upstream's [CONTRIBUTING.md](CONTRIBUTING.md): a first line of about 50
   characters (the writer or reader it touches, then what it does:
   `Docx reader: read w:fldSimple fields.`), a blank line, then the why. Keep every
   line of the message at 78 characters or less; upstream CI checks it. No
   `Co-Authored-By` or session trailers. Code is `-Wall` clean and wrapped at 80
   columns.
5. Build and run the full test suite, plus the `pandoc-lua-engine` suite
   ([Build and test](#build-and-test)).
6. Push the branch to this fork.
7. Open the patch's [draft PR](#the-draft-pr) in this fork, with the upstream issue
   and PR written out while the patch is fresh.
8. Bring every other open `fix-*` branch current with `upstream/main`
   ([Keeping a patch current](#keeping-a-patch-current)). Do this each time a patch
   is added to the integration branch.
9. Cherry-pick the commit with `-x` onto the current `X.Y-papyria`. If it does not
   apply, resolve the conflicts on `X.Y-papyria`
   ([When a cherry-pick does not apply](#when-a-cherry-pick-does-not-apply)). Run the
   tests there too, and push.
10. Our build pins an `X.Y-papyria` commit by its SHA, so moving the branch ships
    nothing by itself: move the pin to the new head.
11. Add the patch to [Carried patches](#carried-patches), on `main`, as **Baking**,
    with its Linear issue and its draft PR.
12. Let it bake. Use it on real documents until we have learned that it is good.
    Keep the draft current when the patch changes, and add what baking taught us.
13. Open an issue on jgm/pandoc from the draft's **Issue** section.
14. Open the upstream PR from `fix-<topic>` against `jgm/pandoc:main` from its
    **Pull request** section, saying `Closes #<issue>`. Rename the test to
    `test/command/<issue>.md` if upstream's convention asks for it, close the draft
    PR with a link to the upstream one, and update the row.

### The draft PR

A patch that bakes keeps its upstream text in a draft pull request in this fork,
from `fix-<topic>` into `main`, so the text is written while we still remember why
and is ready when baking ends. Its diff is the patch alone, as long as `main` is
synced ([Syncing `main`](#syncing-main)). It is never merged, never marked ready for
review, and closed once the upstream PR exists.

- **Title:** the upstream PR's, which is the commit's first line.
- **Body:** two sections, copied to jgm/pandoc as they are.
  - `## Issue`: the example from step 2, with the command, what pandoc writes and
    what it should write.
  - `## Pull request`: the commit message's why, plus what the patch does not do.
- **Refer to upstream issues in backticks only**, as in `` `jgm/pandoc#11863` ``.
  A real link adds a "mentioned this" entry to that upstream issue, which its
  maintainers see before the patch has baked. A bare `#11863` points at this fork's
  own numbering. Turn the backticks into links when the text goes upstream.
- **This fork is public**, so the draft is too. Only minimal examples, never text
  from a customer's document, and no Papyria Linear identifiers: they mean nothing
  upstream.

```mermaid
gitGraph
    commit id: "3.13" tag: "3.13"
    branch 3.13-papyria
    checkout main
    commit id: "upstream 1"
    branch fix-topic
    commit id: "fix + test"
    checkout 3.13-papyria
    cherry-pick id: "fix + test"
    checkout main
    commit id: "AGENTS.md row"
```

### Keeping a patch current

Rebase every open `fix-*` branch on `upstream/main` whenever you sync `main`, and at
least before each new release, so its upstream PR still merges cleanly:

```bash
git fetch upstream
git switch fix-<topic>
git rebase upstream/main
git push --force-with-lease
```

Force-pushing a `fix-*` branch is fine: it is the PR's head branch, and nothing
builds from it. If the rebase changed the patch itself, cherry-pick the new commit
onto `X.Y-papyria` and move the pin to the new head.

A patch always targets `upstream/main`, never the release tag, even when the two
have drifted apart. That is the version upstream will review and merge.

### When a cherry-pick does not apply

`X.Y-papyria` starts from a release tag, and `upstream/main` moves on after it. Now
and then `main` has changed the code a patch touches so much that the patch, written
against `main`, does not apply to the tag. Resolve the conflicts on `X.Y-papyria`,
keeping the patch's intent in the tag's code, then run the tests and
`git cherry-pick --continue`. Conflicts on the tag side are usually the reverse of
what `main` changed: the tag lacks code the patch expects.

Never change the `fix-*` branch to fit the tag. It stays on `upstream/main`.

### A fix upstream has merged but not released

Cherry-pick upstream's own commit from `upstream/main` onto `X.Y-papyria` with `-x`.
No `fix-*` branch. Give it a row in Carried patches until a release includes it.

### A new upstream release

When pandoc `X.Z` is released:

1. `git fetch upstream --tags`
2. `git switch -c X.Z-papyria X.Z`
3. For each carried patch, check whether `X.Z` includes it
   (`git log X.Y..X.Z --grep=<subject>`, and the upstream PR's merge date against the
   tag date). Move those to [Accepted upstream](#accepted-upstream).
4. Rebase the remaining `fix-*` branches on `upstream/main`, then cherry-pick (`-x`)
   each one onto `X.Z-papyria`. Also cherry-pick upstream commits merged after `X.Z`
   that we carry.
5. Choose the branch's `--index-state`: a time a day or two after the release
   tag, when the versions the release needs are on Hackage. Write it in
   [Carried patches](#carried-patches).
6. `rm -rf dist-newstyle`, then build and run the tests with that `--index-state`
   ([Build and test](#build-and-test)). Push.
7. Move our build's pin to the new head, and its `--index-state` to the new
   timestamp.
8. Delete the previous `X.Y-papyria` only after nothing pins one of its commits.

```mermaid
gitGraph
    commit id: "3.12.1" tag: "3.12.1"
    branch 3.12.1-papyria
    commit id: "patch A"
    commit id: "patch B"
    checkout main
    commit id: "A merged upstream"
    commit id: "3.13" tag: "3.13"
    branch 3.13-papyria
    checkout main
    branch fix-B
    commit id: "B, rebased"
    checkout 3.13-papyria
    cherry-pick id: "B, rebased"
```

If a release includes every patch, we drop the fork and build from the stock pandoc
release.

### When an upstream PR is merged

Delete its `fix-*` branch here and locally. Keep its cherry-pick on `X.Y-papyria`
until a release includes it, and mark its row merged.

### Syncing `main`

```bash
git fetch upstream
git switch main
git merge upstream/main
git push
```

This never conflicts, because upstream has no `AGENTS.md`, and never needs a
force-push. Afterwards, `git diff --stat upstream/main main` must list `AGENTS.md`
and nothing else. If it lists anything more, a patch has landed on `main`: move it
to a `fix-*` branch and reset `main`.

Upstream's `.gitignore` ignores top-level files with a dot in their name, so this
file is committed with `git add -f`. Don't change `.gitignore`.

## Build and test

```bash
cabal update
cabal test --disable-optimization --enable-tests \
  pandoc:test-pandoc pandoc-lua-engine:test-pandoc-lua-engine
```

- **Always pass `--disable-optimization` when working on a patch.** A bare
  `cabal` command builds pandoc with `-O1`, which takes far longer. `make test`
  passes the flag through `CABALOPTS`, but it runs only `test-pandoc`. The
  unoptimized build lives apart from the optimized one (under `noopt/` in
  `dist-newstyle`), so give the flag to every `cabal` command (`test`, `build`,
  `run`, `list-bin`), or cabal starts a full optimized build. To try the patched
  binary: `cabal run --disable-optimization pandoc-cli -- <args>`.
- **Always pass `--index-state` when building or testing an integration branch.**
  Pandoc has no `cabal.project.freeze`: its `.cabal` files give version ranges,
  and cabal takes the newest packages on Hackage that fit, as of the last
  `cabal update`. The same commit therefore builds with other dependencies next
  month, and a release tag's own tests start to fail (16 did on 3.13, five weeks
  after 3.14 came out). `--index-state=<timestamp>` makes cabal see Hackage as
  it was at that time, so every build of the branch resolves the same versions.
  Each integration branch has one timestamp, written in
  [Carried patches](#carried-patches):

  ```bash
  cabal test --disable-optimization --enable-tests \
    --index-state=2026-11-13T00:00:00Z \
    pandoc:test-pandoc pandoc-lua-engine:test-pandoc-lua-engine
  ```

  Our build of the pinned `X.Y-papyria` commit must pass the same flag. Don't
  write the timestamp into `cabal.project` on the integration branch: that is a
  commit upstream will never take. A `fix-*` branch is built without the flag,
  because `upstream/main` often needs packages released the same day.
- Use ghcup's GHC: put `$HOME/.ghcup/bin` first on `PATH`.
- To check that a new test fails without the fix, stash the source change
  (`git stash push -- src/`), run just that test with `-p` (below), then
  `git stash pop`. Only the changed module and what depends on it rebuild.
- `--enable-tests` is needed, or the solver drops the `pandoc-lua-engine` test suite
  and cabal refuses to run it.
- If the solver rejects a version that a `.cabal` file asks for, the local Hackage
  index is stale: run `cabal update` again (a mirror can answer 403 and leave the
  index as it was).
- After moving to a new release tag, `rm -rf dist-newstyle` first. Stale artifacts
  from the old version have made `pandoc-cli` fail with a mismatched `PandocError`
  type, and made patch tests fail as if the patch were missing.
- `-p <pattern>` after `--test-options=` runs a subset, such as one command test.

## Carried patches

Current integration branch: **`3.14-papyria`** (based on pandoc 3.14), built with
`--index-state=2026-11-13T00:00:00Z` ([Build and test](#build-and-test)).

| Branch | Upstream issue / PR | Commit | Status | Why Papyria needs it |
|---|---|---|---|---|
| `fix-list-marker-in-emphasis` | Draft: papyria/pandoc#3 | Markdown writer: escape list markers after a line break in emphasis. | Baking since 2026-10-30 | A dash after a line break inside bold or italics, such as a quotation's attribution, was read back as a list: by pandoc inside a list item, and by CommonMark readers anywhere (PAP-1166). |
| `fix-docx-rprchange-font` | Draft: papyria/pandoc#4 | Docx reader: read a run's font from its own w:rPr. | Baking since 2026-11-03 | A run whose font was changed from Symbol with track changes on still read as Symbol, because the reader took the old font recorded in `w:rPrChange`: Latin text came out as Greek (PAP-1315). Ships together with papyria-workflows' `symbolFontOf` change. |
| `fix-docx-list-in-note` | jgm/pandoc#12227 (not ours) / jgm/pandoc#12245 | Docx reader: read lists in notes as lists. | Upstream PR open since 2026-12-15, sent before baking | A list in a footnote or endnote was read as plain paragraphs, so its markers, numbering and nesting were lost before papyria-workflows saw the document (PAP-2419). |
| `fix-docx-hyperlink-without-target` | Not sent yet | Docx reader: keep the text of a hyperlink without a target. | Baking since 2026-12-18 | A `w:hyperlink` with neither `r:id` nor `w:anchor` was dropped with every run in it, so a reference lost its DOI or URL (PAP-2585). Identical output on 690 of 692 corpus manuscripts; the other 2 only gain the lost text. |

## Accepted upstream

Patches that a pandoc release includes, so we no longer carry them.

| Upstream issue / PR | Commit | Released in |
|---|---|---|
| jgm/pandoc#11862 / jgm/pandoc#11863 | Markdown writer: escape list markers after a line break. | 3.12.1 |
| jgm/pandoc#11944 / jgm/pandoc#11946 | Docx reader: read w:fldSimple fields. | 3.13 |
| jgm/pandoc#11945 / jgm/pandoc#11947 | Markdown writer: write wide tables as grid tables. | 3.13 |
| jgm/pandoc#11971 / jgm/pandoc#11972 | Docx reader: keep tracked paragraph marks inside notes. | 3.13 |
| jgm/pandoc#12003 | EPUB writer: fix id clash with added title header. | 3.14 |

## Declined upstream

Patches upstream will not take, so Papyria solves the problem outside pandoc.

| Upstream issue / PR | Commit | Instead |
|---|---|---|
| jgm/pandoc#11985 / jgm/pandoc#11986 | Markdown writer: keep emphasis delimiters flanking | Moving characters out of emphasis changes the document, which the writer must not do. papyria-workflows' `PandocClient` moves them in the AST between reading and writing (PAP-1123). |
