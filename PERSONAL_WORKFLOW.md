# Personal Fork Maintenance Guide

This fork keeps personal Hyprland/Quickshell configurations and selected unmerged upstream PRs on a dedicated `personal` branch rebased on top of `upstream/main`. The `main` branch remains a clean mirror of `end-4/dots-hyprland`, so upstream updates stay linear and auditable without losing local customizations when re-running `./setup`.

## Remotes and Branches

| Name | Target / Role | Rule |
| --- | --- | --- |
| `origin` | `git@github.com:patricio-jp/dots-hyprland.git` | Personal fork (push/pull). |
| `upstream` | `https://github.com/end-4/dots-hyprland.git` | Author's repository (`push` disabled via `no_push`). |
| `main` | Clean mirror of `upstream/main` | Never commit directly here. |
| `personal` | Active working branch | All personal configs and cherry-picked PRs live here. |

## Quick Path: Sync Upstream Updates

Run these steps whenever you want to pull the latest changes from `end-4/dots-hyprland`:

```bash
# 1. Make sure you are on personal with a clean working tree
git switch personal
git status

# 2. Fetch upstream and fast-forward local main
git fetch upstream main
git branch -f main upstream/main

# 3. Rebase personal commits and PRs onto upstream/main
git rebase upstream/main

# 4. Re-apply dotfiles (or run ./setup install if dependencies like quickshell changed)
./setup install-files

# 5. Update your fork on GitHub
git push origin main
git push --force-with-lease origin personal
```

Use `./setup install` instead of `./setup install-files` when an upstream update changes system packages, Quickshell, or setup scripts.

## Add an Unmerged Upstream PR

GitHub exposes every pull request under `refs/pull/<PR_ID>/head`.

```bash
# 1. Fetch the PR into a temporary local branch
git fetch upstream pull/<PR_ID>/head:pr-<PR_ID>

# 2. Review the commits included in the PR
git log --oneline upstream/main..pr-<PR_ID>

# 3. Cherry-pick the PR commits onto personal
git switch personal
git cherry-pick upstream/main..pr-<PR_ID>

# 4. Remove the temporary branch
git branch -D pr-<PR_ID>
```

Keep PR commits separate from personal config commits. If `upstream/main` later merges that PR, Git will automatically skip identical commits during `git rebase upstream/main`.

## Save Personal Configurations

`sdata/subcmd-install/3.files-legacy.sh` treats config paths differently during `./setup install-files`:

| Repo Path | Installer Behavior | Recommended Workflow |
| --- | --- | --- |
| `dots/.config/hypr/custom/` | Skipped if `~/.config/hypr/custom` already exists (`install_dir__ignore_existing`). | Put Hyprland overrides here to avoid conflicts with upstream. Copy from `~/.config/hypr/custom/` into the repo to version them. |
| `dots/.config/quickshell/`, `dots/.config/hypr/hyprland/`, `dots/.config/<app>/` | Overwritten via `rsync -a --delete`. | Edit in the repo (or sync from `~/.config/`), commit on `personal`, then run `./setup install-files`. |
| `dots/.config/fish/` | Synced excluding `conf.d`. | Put personal fish snippets in `conf.d` or version them directly in `dots/.config/fish/`. |
| `dots/.config/hypr/hyprlock.conf`, `hypridle.conf` | Auto-backed up (writes `.new` on non-first run). | Version your preferred file in `dots/.config/hypr/` and review `.new` files after upstream updates. |

Example workflow for versioning live changes from `~/.config`:

```bash
# Copy only the files/directories you customized back into the repo
cp -r ~/.config/hypr/custom/* dots/.config/hypr/custom/

# Inspect changes before committing
git status
git diff

# Commit as a focused unit on personal
git add dots/.config/hypr/custom/
git commit -m "chore(hypr): save personal custom configuration"
```

## Handling Rebase Conflicts and Recovery

### Conflict during `git rebase upstream/main`

1. Check conflicted files with `git status`.
2. Resolve the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) in each file.
3. Stage resolved files and continue:
   ```bash
   git add <resolved-file>
   git rebase --continue
   ```
4. To cancel the rebase and return to the exact state before starting:
   ```bash
   git rebase --abort
   ```

### Dropping a PR already merged upstream (with modifications)

If upstream merged a PR you previously cherry-picked, but edited it before merging, the commit may conflict during rebase:

```bash
# Skip the now-redundant commit during an active rebase
git rebase --skip
```

Or remove it cleanly beforehand with interactive rebase:

```bash
git rebase -i upstream/main
# Change "pick" to "drop" on the merged PR commit(s)
```

### Emergency rollback

If a rebase goes wrong after finishing, recover the previous `personal` commit using `reflog`:

```bash
git reflog -n 10
git reset --hard <previous-commit-hash>
```

## Audit Deviations from Upstream

```bash
# List all personal commits and cherry-picked PRs above upstream/main
git log --oneline upstream/main..HEAD

# Summary of all modified files relative to upstream/main
git diff --stat upstream/main..HEAD
```

## Setup on a New Machine

```bash
git clone git@github.com:patricio-jp/dots-hyprland.git
cd dots-hyprland
git switch personal
git remote add upstream https://github.com/end-4/dots-hyprland.git
git remote set-url --push upstream no_push
./setup install
```

## Pre-Update Checklist

- [ ] Working tree on `personal` is clean (`git status`).
- [ ] `upstream/main` fetched and local `main` fast-forwarded.
- [ ] `git rebase upstream/main` completed cleanly.
- [ ] `git log --oneline upstream/main..HEAD` shows only expected personal commits and active PRs.
- [ ] `./setup install-files` (or `./setup install`) executed and verified.
- [ ] Changes pushed to `origin` (`git push --force-with-lease origin personal`).
