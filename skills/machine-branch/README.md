# Machine Branch

`Machine Branch` is an opinionated Git workflow guard for Codex. It checks the current branch and worktree, then tells you whether to keep working where you are, move to a new branch, or split mixed changes before continuing.

After installation, automatic local branch switching is enabled by default. Installing the repo-level guard is the opt-in.

## What It Does

- checks the current branch, status, diff stats, and recent commits
- warns when non-trivial work is happening in `main` or `master`
- creates or switches to a safer local branch when auto-switch is enabled and git state is safe
- tells you to split work when the current changes look mixed
- stays brief and avoids Git jargon
- never pushes, merges, force-pushes, deletes branches, or changes remote state silently

## How To Install

Ask Codex to:

- `use $machine-branch to check this branch decision`
- `install machine-branch`
- `set up Machine Branch`
- `patch AGENTS.md for Machine Branch`
- `enable branch workflow guard`

If the repo is not set up yet and you explicitly call `$machine-branch`, it should ask whether to install the branch guard now.

If you say yes, Codex should:

- ensure `.agents/skills/machine-branch/` exists
- patch the repository root `AGENTS.md` once with the reusable trigger block
- enable automatic local branch switching by default
- avoid duplicating that block if it already exists

If the repo does not have an `AGENTS.md` yet, install mode should create one with the Machine Branch guard block.

## What Happens After Installation

After the `AGENTS.md` block is in place, Codex should call `$machine-branch` automatically before non-trivial implementation. The runtime check is intentionally light: it inspects Git state quickly, explains the branch decision in plain language, and then gets out of the way.

If automatic local branch switching is enabled for the repo, Machine Branch may create and switch to the recommended local branch without asking again each time. It still must not push, merge, delete branches, or change remote state.

If it recommends a new branch but does not switch, it should say why in plain language: auto-switch is disabled, the worktree looks mixed, or git state is unsafe right now.

## What It Does Not Do Automatically

- push changes
- open pull requests
- merge branches
- force-push
- delete branches
- rewrite `AGENTS.md` during normal runtime use
- override explicit instructions that forbid automatic branch switching

## Example Outputs

```md
### Machine Branch
One-line decision: create a new branch

### why
- You are in `main`.
- This task is larger than a tiny safe edit.
- I will move it to a separate local branch so the main line stays clean.

### do this now
auto-switch: enabled
planned branch: feature/auth-form-cleanup
```

```md
### Machine Branch
One-line decision: stay on current branch

### why
- This branch already matches the task.
- The current changes still look like one job.
- There is no sign of mixed work.

### do this now
Continue implementation on this branch.
```

## Who It Is For

This skill is for beginners, students, vibe-coders, and solo builders who want safer branch habits without turning normal development into a slow Git ritual.
