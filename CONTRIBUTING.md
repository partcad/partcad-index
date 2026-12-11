# Contributing to the PartCAD index

This repository is `//pub`: the package every package created by `pc init` depends on, tracking its `main`
branch. Every `pc update` in one of those packages moves it to whatever `main` is then. So a change here is a
change to all of them, and these rules exist so that it is never a surprise.

## The rules

1. **Every pull request merges to `devel`.** Nothing merges to `main`.
2. **`main` only moves by fast-forward from `devel`.** That fast-forward is the release of the index, and it
   comes *after* the PartCAD release it needs is on PyPI -- not merely after PartCAD's `main` points at that
   version (see [Releasing the index](#releasing-the-index)).
3. **The index always pins an exact revision.** Every `git` dependency that follows a branch names a commit id
   in `revision:`, under the `track:` of that branch:

   ```yaml
   dependencies:
     bosl2:
       desc: Parametric BOSL2 shapes, gears, threading and hardware
       type: git
       url: https://github.com/partcad/partcad-bosl2/
       track: main
       revision: fdba57672e2bff7434386fa78428e13062ce4d46
   ```

   A dependency that follows no branch has no `track:`, and its `revision:` names a tag that is never moved
   instead, so every fetch of it resolves to the same commit. Nothing a consumer gets from the index changes
   until a pull request here changes a `revision:`.
4. **A tracked branch is a promise.** Once a dependency is added to `devel` or `main` tracking a branch, that
   branch is expected to keep working for everything that uses it: moving the pin to the tip of that branch must
   never be what breaks somebody's package. **The one exception is the PartCAD it needs.** The index supports
   the newest PartCAD release, not every release since a package was added (see [Which PartCAD the index
   supports](#which-partcad-the-index-supports)), so a tracked branch may raise its `partcad:` floor to
   `">=N"` **once N, or a release after it, is on PyPI**. A PartCAD older than the new floor then refuses the
   package with `Incompatible PartCAD version!`, and the answer is `pc upgrade`. A change that needs a PartCAD
   no release on PyPI meets yet waits on a branch of its own (see [Updating a package](#updating-a-package)).
5. **Every dependency declares the oldest PartCAD it works with**, as `partcad:` in its own `partcad.yaml`:
   `partcad: ">=0.8.175"`, that release *or later*. `partcad:` is an expression, not a version -- a version
   specifier like a line of `requirements.txt` ([PEP 440](https://peps.python.org/pep-0440/#version-specifiers))
   -- and `">=N"` is the form to write: every later release reads what N reads, and the index supports the
   newest one, so an upper bound would only turn away the release everybody is asked to upgrade to. N need
   not be a release that reached PyPI, either; not every version bump does, and a later release meets `">=N"`
   all the same. A PartCAD the expression does not admit refuses the package with `Incompatible PartCAD
   version!` instead of reading it wrong. Packages outside the index should do the same.
6. **Every `git` dependency is pinned to a particular revision**, with `track:` or without it.

PartCAD itself is released the same way (pull requests to `devel`, `main` fast-forwarded from it), and its
contributors follow the matching process for a change to PartCAD that breaks packages here: see [Branches,
releases and breaking changes](https://partcad.readthedocs.io/en/latest/contributing.html#release-process).

## Adding a package

1. Find the most appropriate parent package by browsing the directories, and create a directory of your own
   if none fits. A sub-directory holding a `partcad.yaml` is a package of the directory above it, so every
   directory on the way down from the top level needs one, if only an empty one.
2. Make sure the package's own `partcad.yaml` says `partcad:`, as low as it truthfully can (rule 5), so that
   no PartCAD is turned away that could read it. `pc init` writes the version that ran it, which is truthful
   but often higher than it needs to be.
3. Add the dependency, pinned. From the parent package's directory:

   ```shell
   pc add dep <name> <url> --track <branch>
   ```

   writes `track:` and the commit that branch is at now into `revision:`. Add `desc:` (shown to users), and
   `web:`/`poc:` if you want the maintainers of this repository to know who to ask (they are not shown to
   users).
4. Open a pull request against `devel`.

From then on, the branch you named is the one rule 4 is about.

## Updating a package

A change that breaks nobody is pushed to the tracked branch as usual, and reaches the index when its pin is
moved: a pull request against `devel` that changes `revision:` to the new commit. `pc update`, run in a
checkout of this repository, moves every tracked dependency to the tip of its branch at once; to move only
yours, write the commit by hand (`git ls-remote <url> refs/heads/<branch>` says what it is).

What "breaks nobody" means for a tracked branch:

* it works with the PartCAD its `partcad:` names and every release after it. Raising `partcad:` to use a
  feature of a newer PartCAD is allowed on the tracked branch once a release that meets it is on PyPI (rule 4),
  and the pull request that moves the pin says so. Until then, the change waits on a branch of its own: on the
  tracked branch it would hand everybody who tracks that branch directly a floor no `pc upgrade` can meet
  yet. The index's `devel` may track that branch in the meantime, from as soon as the PartCAD it needs is on
  PartCAD's `devel` -- a PartCAD running from its sources reads the index's `devel`, which is how a package and
  the PartCAD feature it needs are developed together -- and goes back to the tracked branch once such a
  release is on PyPI and the change is merged there. A package that wants to keep serving older releases as well can
  choose between two forms in `partcad.yaml`, which is a Jinja2 template, asking first whether the PartCAD
  reading it knows the question: `{% if partcad_version_major is defined and
  partcad_version_at_least("0.8.200") %}` ([Serving two PartCADs at
  once](https://partcad.readthedocs.io/en/latest/config_package.html#serving-two-partcads));
* everything other packages may refer to is still there and still means the same: every part, assembly,
  sketch, interface, port, parameter and sub-package, with the same name, units, defaults and placement.
  Add new things beside the old ones, and say in `desc:` which old ones are deprecated.

## Making a breaking change

A change is breaking when anything that used the package stops working or comes out different:

* removing or renaming a part, assembly, sketch, interface, port, parameter or sub-package;
* changing what a parameter means, its units or its default, or where a port is, so that what is mated to it
  moves.

Raising `partcad:` is not one of these: rule 4 allows it on the tracked branch.

Such a change does not go to the tracked branch. Instead:

1. **Avoid it if you can.** Add the new beside the old (above); that is not a breaking change.
2. **Make it on a new branch** of your repository, for example `v2`, or `partcad-0.8.210` after the PartCAD it
   requires. Declare that requirement in `partcad:`.
3. **Leave the old branch alone.** Do not force-push, rebase or delete a branch the index tracks or has ever
   tracked: older commits of the index pin its commits, packages pin those commits of the index, and every one
   of them has to stay fetchable.
4. **Mind which PartCAD has what you need.** The index's `main` may pin a package only once the PartCAD it
   requires is **on PyPI**, which is later than PartCAD's `main` pointing at it -- moving PartCAD's `main` only
   starts its release run (see [Releasing the index](#releasing-the-index)): `main` is what an installed PartCAD
   reads. The index's `devel` may pin it as soon as that PartCAD is on PartCAD's `devel`: a PartCAD running
   from its sources reads the index's `devel`, which is how a package and the PartCAD feature it needs are
   developed together. Such a pull request can merge to `devel`; `main` waits for the release.
5. **Open a pull request against `devel`** that switches the dependency's `track:` to the new branch and
   `revision:` to its commit. In the same pull request, fix every package of the index that uses what changed
   (search this repository and the repositories it pins for the package's path, `//pub/...`), or, if
   consumers need time, add the new branch as a dependency of its own beside the old one (a new package path)
   and retire the old one later. Say in the description what breaks, for whom, and which PartCAD the new
   branch requires.

From then on, the new branch is the one rule 4 is about.

## Releasing the index

For the maintainers of this repository:

1. **Move the pins**, when that is wanted: `pc update` in a checkout of `devel` moves every tracked dependency to
   the tip of its branch. Review the diff -- each moved pin is new commits of that dependency -- and open it as a
   pull request against `devel`. A moved pin can raise a package's `partcad:` (rule 4): the pull request says
   which ones did, and step 3 is what keeps that from reaching `main` before that PartCAD can be installed.
2. **Test `devel`** with the PartCAD release the change needs, or the latest one: `pc --devel-index` (or
   `PC_DEVEL_INDEX=true`) makes any command in a package that imports the index use its `devel` instead of its
   `main`, wherever it appears in the dependency tree. A PartCAD running from its sources (`pip install -e`,
   `poetry install`) does that by default.
3. **Wait for a PartCAD release this needs to be on PyPI** -- the one a `partcad:` names, or a later one, since
   not every version bump reaches PyPI. Not for PartCAD's `main` to point at it -- that
   push only *starts* PartCAD's `Deployment` run, which builds the standalone bundles, the IDE, the `.vsix` and
   the plugin before `Publish to PyPI` uploads anything, and on `main` that job waits for a maintainer to
   approve its `pypi` environment. So PartCAD's `main` can be at a version that is not installable yet, or that
   never becomes installable if the run fails or is never approved. Check PyPI itself:

   ```shell
   pip index versions partcad
   ```

   This matters because `main` is what an *installed* PartCAD reads, and what every package created by
   `pc init` tracks. Releasing the index ahead of the upload hands all of them, on their next `pc update`, pins
   whose `partcad:` floor is above the newest release on PyPI -- they fail with `Incompatible PartCAD version!`
   until the upload lands, or for good if it never does, and the only way back is another release of the index
   moving the pins down again. Nothing enforces the order mechanically; it is a rule the maintainers keep.
4. **Fast-forward `main`** to the tested commit of `devel`:

   ```shell
   git fetch origin
   git push origin <commit>:refs/heads/main
   ```

   A push without `--force` is refused unless it is a fast-forward, which is the point.

**Raising the index's own floor**, the top-level `partcad:`, is a breaking change of the whole index: a PartCAD
older than it refuses `//pub` at its root, with one message, rather than one package at a time. Do it when that
one message is better than the many -- when most of what the index pins requires a newer PartCAD anyway -- and in
a pull request of its own.

## Which PartCAD the index supports

**Today, the newest release.** There is one index, and it is meant to work with the newest PartCAD on PyPI. It
works with older releases only as far as each package's `partcad:` allows, and a package may raise that floor on
the branch the index tracks whenever it needs something a newer PartCAD has (rule 4). Somebody on an older
PartCAD whose `pc update` brings in such a package is asked to `pc upgrade`, rather than served an older form of
the package. That keeps every package on one branch, and every fix and feature in front of everybody, at the
price of making `pc upgrade` part of `pc update`.

What still holds:

* **The order of the releases.** A tracked branch raises its floor only to one a release on PyPI meets, and
  the index's `main` pins a commit only once a release its `partcad:` admits is there (rule 2), so that every
  floor `pc update` hands out is one `pc upgrade` can meet.
* **Saying so.** The pull request that moves a pin across a raised `partcad:` names the PartCAD it now requires.
* **Everything else in rule 4.** A raised floor is the only change the exception covers: what other packages
  refer to stays, as [Making a breaking change](#making-a-breaking-change) says.
* **Choice.** A package may still serve older releases too, with `partcad_version_at_least()`, or keep a branch
  for them; it does not have to.

**Later, perhaps, an index branch per major PartCAD release.** Once making everybody take the newest release is
no longer acceptable, the plan is to keep a branch of this repository per major PartCAD release (`partcad-1`,
`partcad-2`, ...), each pinning revisions that work with that release, with `main` following the newest. The
exception in rule 4 would then hold within a major release: a package that starts requiring a newer major
release would move on that release's branch of the index only, and stay at its last revision that works on the
branches of the older ones. This is not implemented: an installed PartCAD reads this repository's `main` (and one
running from its sources, its `devel`) whatever its own version, so it would first have to choose the branch of
the index that matches its major release. When it does, this section and rule 4 change with it.
