# AGENTS.md — distro-cachyos

The **CachyOS image family** — charly's `box/cachyos`. It OWNS the CachyOS
base/pacstrap stack and the relocated CachyOS-rooted app/fixture boxes, discovered
from `box/` and `candy/`. It imports
`opencharly/distro-arch` under the `arch` namespace; every shared candy is an
`@github.com/opencharly/<layer-*|pod-*|plugin-*>[:subdir]:<tag>` ref.

Canonical files:

- `charly.yml` — the root manifest: the `arch` namespace import, the `discover:`
  tree, and the inline VM / app / check-bed entities.
- `candy/cachyos-app-skills/charly.yml`, `candy/cachyos-os-skills/charly.yml`
  — the two skill CARRIER candies. Each declares a real `candy:` node (so it can be
  composed, and so an image that owns one of its skills carries its prose in
  `ai.opencharly.skill` — opencharly/sdk#434) and holds that carrier's seven
  `skill:` routing nodes in total (`charly-cachyos`, `keepassxc-keyring`;
  `cachyos`, `cachyos-pacstrap`, `cachyos-pacstrap-builder`, `githubrunner`,
  `crabbox-deploy`), each carrying `name`/`family`/`owner` and no body, with
  `triggers` on the three that are routed (`charly-cachyos`, `cachyos`,
  `crabbox-deploy`) and none on the other four.
- `.agents/skills/<name>/SKILL.md` — the seven skill BODIES, one directory per
  node's `name:`, at THIS REPO'S ROOT and never in a carrier candy's directory:
  the root is the base the marketplace corpus reads and the directory a harness
  rooted here discovers natively (`deploykit.candyRepoRoot`, opencharly/sdk#445),
  so the corpus and the `ai.opencharly.skill` label name the same file. The files
  are the source of record for the prose.
- `box/<name>/charly.yml` — one manifest per image / app / VM box.
- `candy/<name>/charly.yml` — the CachyOS-exclusive candy layers.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (C0)

- `/charly-distros:cachyos` — the CachyOS base image.
- `/charly-distros:cachyos-pacstrap`, `/charly-distros:cachyos-pacstrap-builder` —
  the bootstrap path.
- `/charly-vm:cachyos-bootstrap-vm` — the CachyOS bootstrap VM + its disposable
  check bed.
- `/charly-local:charly-cachyos` — the operator workstation profile.
- `/charly-distros:githubrunner` — the rootless self-hosted GitHub Actions runner box.
- `/charly-infrastructure:keepassxc-keyring` — the KeePassXC Secret Service wiring
  for a `target: local` host.
- `/charly-image:image` + `/charly-image:layer` — composition and candy
  authoring.
- `/charly-check:check` — the disposable check beds and `plan:` authoring.

## Build / validate / test

- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has **no
  per-repo candy gate** and ships only `.github/workflows/tag-on-merge.yml`.
- The functional evidence is the disposable check beds (`check-cachyos-vm`,
  `check-cachyos-mcp-vm`, `check-crabbox-pod`, …) and the
  `plan:` `check:` steps on every box and candy. A docs-only change runs no
  runtime bed — the documentation-only change class runs the non-runtime
  standards only.

## The core check box

`check-<distro>-core` is this repository's one core check box. Every distro repository has
exactly one, under the same name pattern (`check-arch-core`, `check-cachyos-core`,
`check-debian-core`, `check-fedora-core`, `check-ubuntu-core`), and all five run the same
checks: none of them writes a check of its own — each composes the shared `distro-core` candy
(opencharly/layer-charly-check, `candy/distro-core`), and the checks are that candy's.

Run it with:

    charly check run check-<distro>-core

It is the required C11 gate for every runtime change to this repository — a box, a candy, a VM,
a builder, a package or a `default:` value. A change that touches only prose runs the
documentation-only change class instead (`/charly-check:check`, "the R10 gate by change class").

The box's VM bootstraps its disk from <distro>'s own builder image, so a run first proves that
the builder image builds and produces a bootable disk. On that fresh disposable VM it then proves:

1. charly is installed as <distro>'s own package and `/usr/bin/charly` runs;
2. the installed charly is the build under test (`charly version` equals the build's own);
3. the charly package repository stays configured (the build replaced only the package);
4. the welded command plugins work with no project (`charly doctor` prints its summary);
5. a package from <distro>'s own repository installs and runs;
6. the deployment answers on its derived publication, never on a fixed port;
7. after the fresh `charly update` rebuild, checks 1–6 pass again.

Every other check box in this repository proves something specific to <distro>. Those boxes are
extras: run the one whose surface a change touches, in addition to `check-<distro>-core`, never
instead of it.

## Modify this repo

- Edit a skill's `SKILL.md` at the repo root (`.agents/skills/<name>/`) for the prose, or its
  node in the owning `candy/cachyos-*-skills/charly.yml` for the routing — never
  the generated `SKILL.md` in the marketplace corpus; a corpus regeneration
  (`charly marketplace generate`) projects both.
- The `arch` namespace import (`arch.arch`, `arch.arch-builder`,
  `arch.cuda-arch-builder`) is one-directional; do not introduce a back-import.
- New behaviour claims belong in a `plan:` as an observable `check:` step, and
  in the owning skill.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge
  on PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
