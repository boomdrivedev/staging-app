# staging-app

staging-app is staging's test follower: it pins staging-lib on stable
through headwater, for the follow suites' test drives. On staging, the
follower test drive holds it, with the rule that updates each pinning
repository: when staging-lib's stable moves, the follower drive's rule
moves this repository's pin to the new stable, and moves it back when
stable does. The follow suite proves both. staging-lib, staging's test
publisher, is the small library released through timber that it pins.
Nothing here is any member's, so a reset costs nothing.

The repository holds its seed alone: the merge queue, flume's binding,
the toolchain and OpenSpec. Its source (`src/`) and its headwater pin
(`.config/headwater.toml`) come as the planner's chores, through
sluice.

## The design

The design is part 9 of `design/research/2026-12-09-how-a-drive-shares-its-releases-with-another.html` in boomdrivedev/blueprints, "Every drive
on production; staging holds test drives". Its section "The first test
drives" says what the follower's suite proves, and "The pair's
settings" gives this repository's `.config/headwater.toml`, which pins
`pkg:github/boomdrivedev/staging-lib` on stable, and the follower
drive's `millpond.toml` in boomdrive-cloud, whose rule `staging-lib`
updates this repository. It rests on the claims
`every-drive-lives-on-production-and-staging-holds-test-drives` and
`staging-test-drives-hold-no-data-a-member-keeps`, in Boom. Where this
repository and the design disagree, the design wins: a part of it that
no longer holds changes there first, never worked around here.

## Specs

`openspec/specs/` changes only through an OpenSpec change: a proposal,
a delta spec, and tasks, validated with `openspec validate --strict`
and archived with `openspec archive`, so the spec reconciles. This
holds for a fix or a chore too. Never edit a spec file directly.

## Checks

Every tool runs through the shell, one command at a time:
`devenv shell -- <command>`. moon runs the checks, tagged by layer
(`.moon/workspace.yml`). `.config/sluice.toml` requires `#check-static`
and `#check-openspec` of main and every `bolt/*`, for the projects a
candidate affects, in a sandbox that reaches nothing past the host: no
test runs in a gate (the user, 2026-12-03). The layer `check-fast` is
for agents and people to run by hand:

| tag | what | who requires it |
|---|---|---|
| `check-static` | the root's format (treefmt, with shellcheck on the shell scripts, in a copy of the tracked files, so it writes nothing in the checkout) and the commits' messages (git-cliff, `cliff.toml`) | main and `bolt/*` |
| `check-openspec` | the root's specs and open changes, each change validated as it would archive (plugin-openspec's `check-openspec`, which `devenv.yaml` pins) | main and `bolt/*` |
| `check-fast` | all of `check-static` | no gate |

The one project is `root`. The code joins as a moon project of its own,
with a task per check, format, lint, typecheck and test, each tagged
`check-fast`, and its format, lint and typecheck tagged `check-static`
too. A `check-static` task runs with no network, from what the devenv
shell fetched outside the gate. `devenv shell -- moon run
:#check-static :#check-openspec` runs what the gate requires, `devenv
shell -- moon run :#check-fast` the fast layer, and `sluice exec main --
moon run <project>:<task>` runs a task under sluice's bound on this
host.

flume launches staging-app's work (`.config/flume.toml`): plain git
worktrees, OpenSpec changes, landed through sluice.

## Commits

Stage by pathspec and commit the paths you wrote: `git add <paths>`,
then `git commit -m "<subject>" -- <paths>`. Never `-a`, never `add .`.
Conventional Commits subjects, scope the part of the tree touched:
`root:commits` refuses any other in the gate.
