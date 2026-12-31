# GitHalo alignment for hex-generative

This file is the working sketch for using [GitHalo](https://github.com/chobitsX/githalo) with `hex-generative`, and the checklist that keeps the parent repository, its nested Git roots, and the `tensor_vision` archive copy in agreement.

Git submodules remain the source of truth for pinned revisions. GitHalo is the local workspace that discovers those nested repositories, shows dirty and sync state, and lets you fetch or search across them. Adoption in GitHalo does **not** pin a child revision.

Companion file in the archive super-repo: `tensor_vision/docs/GITHALO.md`.

## Why this repository

`hex-generative` is a parent Git repository whose working tree contains one nested Git root per reference implementation. That is the layout GitHalo is built for: open the parent once, scan for nested repositories, adopt the ones you want to track, then read the collapsed `N sub · dirty/sync` summary.

Canonical working copy:

```text
/Users/zak/src/projects/hex-generative
```

Archive copy, pinned by `tensor_vision`:

```text
/Users/zak/src/projects/newalexandria-archive/tensor_vision/submodules/mapping/hex-generative
```

Those two checkouts are independent Git worktrees of the same remote (`git@github.com:NewAlexandria/hex-generative.git`). Treat the standalone path as the GitHalo parent for day-to-day work. Treat the archive path as a pinned snapshot unless you are deliberately updating the `tensor_vision` submodule pointer.

## Role split

| Concern | Owner | GitHalo role |
| --- | --- | --- |
| Which child commit the parent records | Git submodule pin in the parent index | Display only. Adoption does not write the pin. |
| Whether a child checkout matches that pin | `git submodule status` (`+` means drift) | Shows branch and local changes; does not replace the pin check. |
| Nested discovery and grouping | GitHalo scan + Adopt | Primary. |
| Fetch / ahead-behind across children | Git remotes | Fetch Repo & All Nested, group fetch, sync badges. |
| Cross-repo commit search | Git histories | Group search, including collapsed nested rows. |
| Linked worktrees of the parent | `git worktree` | Worktree view. |

Keep using submodules when a teammate or the `tensor_vision` archive must check out an exact child revision with the parent.

## Target GitHalo workspace

Open the standalone parent. After a quick scan (depth 4, stops at each Git root), adopt every nested repository listed below and keep them under `hex-generative`.

```text
hex-generative                          parent
├── 2021_10_07_Abstract_Art
├── Ebayednoob
├── Mazes
├── TownGeneratorOS
├── WaveFunctionCollapse
├── apollon
├── evo_floorplans
├── hatch-automata
├── hex-cellular-automata
├── hexx
├── maze_generator
├── prvhash
└── x3139-chess
```

Suggested GitHalo notes:

- Parent: `Canonical hex-generative working copy. Pins live in .gitmodules.`
- Each child: remote URL from the inventory table, plus `upstream reference; do not treat GitHalo adoption as a pin.`

Optional second registration, not nested under the standalone parent:

- Path: `tensor_vision/submodules/mapping/hex-generative`
- Note: `Archive pin of hex-generative. Nested children are often uninitialized here.`

Do not drop `~/src` or `tensor_vision` as a substitute for opening this parent. Those scans stop at the first Git root and will not show the 13 children unless you deep-scan from `tensor_vision`.

## Setup sketch

1. Install GitHalo (`brew install --cask githalo`) and confirm `git --version` is 2.43 or newer.
2. In the standalone working copy, initialize children if needed:

   ```bash
   git submodule update --init --recursive
   ```

3. Open `/Users/zak/src/projects/hex-generative` in GitHalo.
4. Wait for the background nested scan. Confirm it reports the 13 paths in the inventory. A missing path means the submodule is uninitialized or the scan skipped the folder.
5. Choose **Adopt…**, keep the selection under the parent, and collapse the tree.
6. Run **Fetch Repo & All Nested**.
7. Register the archive copy only if you need to compare the pinned snapshot with the working copy.

Quick scan is enough here: every child sits one directory below the parent. Deep scan is unnecessary unless a child later vendors another Git root.

## Nested inventory

This table is the alignment register. Update it when `.gitmodules` changes. Pins below are the parent index on `origin/master` as of 31 Dec 2026.

| Path | Remote | Parent pin (`origin/master`) | Role |
| --- | --- | --- | --- |
| `hex-cellular-automata` | `git@github.com:NewAlexandria/data-science-learning.git` | `c29bd38633fe` | Hex cellular automata notes and notebooks. `.gitmodules` tracks branch `hex-cellular`. |
| `hatch-automata` | `https://github.com/kgolid/hatch-automata.git` | `b6bf0927c798` | Generative hatch / automata reference. |
| `apollon` | declared `https://github.com/lsandig/apollon.git`; working copy uses `git@github.com:NewAlexandria/apollon.git` | `d61916a99bff` | Circle-packing / Apollonius reference. Remote URL drift is an alignment defect. |
| `2021_10_07_Abstract_Art` | `https://github.com/nitzan-treg/2021_10_07_Abstract_Art.git` | `fa2bc169935f` | Abstract art sketches. |
| `maze_generator` | `https://github.com/morriartie/maze_generator.git` | `ab7f4ba0ad89` | Maze generation reference. |
| `WaveFunctionCollapse` | `git@github.com:mxgmn/WaveFunctionCollapse.git` | `74c077427e1e` | Wave Function Collapse reference. |
| `prvhash` | `git@github.com:avaneev/prvhash.git` | `d41deda6c671` | Hash / PRNG reference. |
| `evo_floorplans` | `https://github.com/joel-simon/evo_floorplans.git` | `0a2bb1986589` | Evolutionary floorplan reference. |
| `Mazes` | `https://github.com/Kirkezz/Mazes.git` | `a980a2926a30` | Maze algorithms reference. |
| `TownGeneratorOS` | `https://github.com/watabou/TownGeneratorOS.git` | `42b0d3a0362d` | Town generator reference. |
| `x3139-chess` | `https://github.com/Aversefun/x3139-chess.git` | `613c166c481d` | Chess / grid reference. |
| `hexx` | `https://github.com/ManevilleF/hexx` | `3311ebd3a4e7` | Hex grid library reference. |
| `Ebayednoob` | `https://github.com/BioChainAI/Ebayednoob.git` | `522fe7b7cfa9` | Toroidal / quaternion geometric codex. |

Parent-owned trees that are **not** nested Git roots, and should not be adopted: `flower_of_life/`, `heisenberg-fractals/`, `inspirations/`, `papers/`, `tile-grammers/`, `turtletoy/`.

## Alignment rules

A checkout is aligned when all of the following are true:

1. `git submodule status` lists exactly the 13 paths above, with no `-` (uninitialized) and no unexpected extra Git root.
2. No line starts with `+` unless the drift is intentional, recorded in the parent, or being prepared as a pin update.
3. Each child `origin` matches the remote in this file, or `.gitmodules` is updated in the same change that changes the remote.
4. Child working trees are clean, or the dirty files are the work currently in progress.
5. After child commits that should be published with the parent, the parent index records the new pins and those pins are pushed.
6. The `tensor_vision` pointer `submodules/mapping/hex-generative` matches the archive policy for that super-repo: either the published `master` commit, or an explicitly chosen newer commit.
7. GitHalo’s adopted nested set matches this inventory after **Scan Nested Repositories**. Extra adopted paths are dismissed or documented here. Missing paths are initialized or recorded as intentionally absent.

GitHalo dirty/sync badges are a live view. They do not replace rules 1–6.

## Commands

From the standalone parent:

```bash
# Pin vs checkout. Leading + means the checkout is not the recorded pin.
git submodule status

# Child branch, dirtiness, remote
git submodule foreach --quiet 'printf "%s\t%s\tdirty=%s\t%s\n" "$name" "$(git rev-parse --abbrev-ref HEAD)" "$(git status --porcelain | wc -l | tr -d " ")" "$(git remote get-url origin)"'

# Parent dirtiness, including submodule pointer changes
git status -sb

# Record a deliberate child update
git add <child-path>
git commit -m "Update <child-path> submodule pin"
```

Compare the two local copies:

```bash
git -C /Users/zak/src/projects/hex-generative rev-parse HEAD
git -C /Users/zak/src/projects/newalexandria-archive/tensor_vision/submodules/mapping/hex-generative rev-parse HEAD
```

## Observed drift on 31 Dec 2026

Snapshot of the standalone working copy at `/Users/zak/src/projects/hex-generative` on branch `feat/ebayednoob-submodule`. Re-run the commands above before treating this as current.

Parent: 9 submodule pointers differ from the recorded pins (`git status` shows those paths as modified). Child working trees were clean.

| Path | Recorded pin | Checked-out commit | Status |
| --- | --- | --- | --- |
| `2021_10_07_Abstract_Art` | `fa2bc169935f` | `84052e807e00` | pin drift |
| `Mazes` | `a980a2926a30` | `ecc45ad92761` | pin drift |
| `TownGeneratorOS` | `42b0d3a0362d` | `e1f8fece3e32` | pin drift |
| `apollon` | `d61916a99bff` | `8df2e7753021` | pin drift; remote also differs from `.gitmodules` |
| `evo_floorplans` | `0a2bb1986589` | `7b9810195644` | pin drift |
| `hatch-automata` | `b6bf0927c798` | `7ddcc18f694c` | pin drift |
| `hex-cellular-automata` | `c29bd38633fe` | `e30e9939e253` | pin drift |
| `hexx` | `3311ebd3a4e7` | `4ea917e4c772` | pin drift |
| `x3139-chess` | `613c166c481d` | `3c73e5ef9997` | pin drift |
| `Ebayednoob` | `522fe7b7cfa9` | `522fe7b7cfa9` | aligned |
| `WaveFunctionCollapse` | `74c077427e1e` | `74c077427e1e` | aligned |
| `maze_generator` | `ab7f4ba0ad89` | `ab7f4ba0ad89` | aligned |
| `prvhash` | `d41deda6c671` | `d41deda6c671` | aligned |

Archive copy on the same date: `tensor_vision` pin `bb9f74291ee8` on `master`, nested children uninitialized. Standalone HEAD was `7d0aeb6c1f1b`. The two copies were not the same commit.

## Session checklist

1. Open the standalone parent in GitHalo and confirm the nested count is 13.
2. Fetch Repo & All Nested.
3. Run `git submodule status` and resolve or record every `+` and `-`.
4. For each dirty child, commit and push in that child, or leave the dirt explicit.
5. If a pin should move, commit the parent pointer update.
6. If the archive copy should follow, update `tensor_vision`’s `submodules/mapping/hex-generative` pointer in that repository, using `tensor_vision/docs/GITHALO.md`.
7. If `.gitmodules` changed, update the inventory table in this file in the same change.

## What this sketch does not do

- It does not install GitHalo or write GitHalo’s local SQLite registry. That registry lives under `~/Library/Application Support/githalo/` and is machine-local.
- It does not replace `git submodule update`, pin commits, or `.gitmodules`.
- It does not make the archive copy a second working tree for feature work. Use the standalone path, or add a linked worktree on purpose.
