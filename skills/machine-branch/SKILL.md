---
name: machine-branch
description: Opinionated branch workflow guard for Codex. Use before non-trivial implementation, when working on main/master, when task scope changes, when changes look mixed, or before commit/push/merge decisions. Installs an AGENTS.md branch guard and enables safe local auto-switching by default. Do not use for tiny safe typo-only edits.
---

# Machine Branch

Keep branch guidance short, practical, and safe. Machine Branch is intentionally opinionated: after installation, repo-level automatic local branch switching is enabled by default unless the owner explicitly disables it.

## Language

Match the user's language.

- If the user is writing in Russian, keep all prompts, decisions, reasons, and next steps in Russian.
- Do not mix English and Russian in the same answer, except for literal git commands, file paths, branch names, or exact `AGENTS.md` settings.

## Modes

Use these stages in order:

- Bootstrap check: on the first explicit use of `$machine-branch` in a repo that is not installed yet, ask whether to install the branch guard now.
- Install mode: patch repo instructions after the user explicitly asks to install, agrees to the bootstrap prompt, or asks to change auto-switch settings.
- Runtime mode: decide whether work should stay in the current branch or move before non-trivial implementation or before commit, push, or merge decisions.

## Bootstrap Check

If the user explicitly invokes `$machine-branch` and the repository root `AGENTS.md` does not already contain the `machine branch workflow guard` block:

- Treat the repo as not installed yet.
- Ask one short yes/no question in the user's language before normal branch advice.
  - For Russian: `Этот репозиторий ещё не настроен для Machine Branch. Установить branch guard сейчас? После установки локальный auto-switch веток будет включён по умолчанию.`
- Do not patch `AGENTS.md` until the user agrees.
- If the user agrees, run Install Mode with automatic local branch switching enabled by default, confirm briefly, then continue with the current runtime decision.
- If the user declines, continue with this one runtime check without patching `AGENTS.md` and without automatic switching.
- Do not keep repeating the same install prompt in the same turn.

## Install Mode

Enter install mode when either is true:

- the user says things like `install machine-branch`, `set up Machine Branch`, `patch AGENTS.md for Machine Branch`, `enable branch workflow guard`, `enable automatic branch switching`, or `disable automatic branch switching`
- the user explicitly invoked `$machine-branch` in an uninstalled repo and then agreed to the bootstrap prompt

Do this:

1. Inspect the repository root `AGENTS.md`.
2. Ensure this skill package exists at `.agents/skills/machine-branch/`.
   - If the current skill already lives there, do not duplicate it.
   - If it does not, copy this skill package there.
   - If an old `.agents/skills/branch-pilot/` package exists and clearly contains the previous version of this skill, replace it with `.agents/skills/machine-branch/` instead of keeping both.
3. Insert the exact block below into root `AGENTS.md` if it is missing.
   - Keep `AGENTS.md` compact.
   - Do not duplicate the block.
   - Do not rewrite unrelated sections.
   - If `AGENTS.md` does not exist, create it with this block.
4. Keep automatic local branch switching enabled by default.
   - The installed guard block below is the repo-level opt-in.
   - Do not ask a second opt-in question for auto-switch.
5. If the user explicitly disabled automatic branch switching, ensure this exact line exists directly below the block:
   - `Machine Branch auto-switch: disabled.`
   - Add it only once.
6. If the user explicitly enabled automatic branch switching, remove that exact disabled line if it exists.
7. Confirm briefly that automatic branch checks are enabled, and say whether automatic local branch switching is enabled or disabled for this repo.
8. If install mode started from the bootstrap prompt, continue with the current runtime decision after the install is done.

Insert this exact block:

```md
## machine branch workflow guard

Before non-trivial implementation, call `$machine-branch`.

Treat work as non-trivial if at least one is true:
- current branch is `main` or `master`
- more than one file is likely to change
- task changes behavior, routing, config, schema, auth, data flow, or project structure
- current worktree already contains mixed or unrelated changes
- task scope changed during work

Skip `$machine-branch` only for tiny safe edits:
- typo fixes
- very small docs wording edits
- single-line harmless corrections

When called, `$machine-branch` must:
- inspect the current git state
- decide whether to stay on the current branch or move to a safer local branch
- explain the decision in 1-2 short lines before implementation
- create or switch to the recommended local branch automatically when auto-switch is enabled and git state is safe
- avoid pushing, merging, force-pushing, deleting branches, or changing remote state unless explicitly asked

Machine Branch auto-switch is enabled by default after installation.
```

Outside install mode, do not rewrite `AGENTS.md`.

## Auto-Switch Setting

Automatic local branch switching is enabled by default when the repository root `AGENTS.md` contains the `machine branch workflow guard` block.

Treat automatic local branch switching as disabled only when the repository root `AGENTS.md` contains this exact line:

`Machine Branch auto-switch: disabled.`

Add or remove that line only when the user explicitly asks to change the setting.

## Runtime Mode

Move fast. Inspect only what is needed.

- If `scripts/git_snapshot.sh` exists, run it first.
- Otherwise inspect with:
  - `git branch --show-current`
  - `git status --short --branch`
  - `git diff --stat`
  - `git diff --cached --stat`
  - `git log --oneline --decorate -n 10`
- Read full diffs only if the worktree looks ambiguous from status and stat output.

Check:

- current branch
- git status
- staged diff summary
- unstaged diff summary
- recent commits if they help clarify branch intent

## Decision Rules

Stay on the current branch if all are true:

- branch is not `main` or `master`
- changes are one logical task
- branch name already matches the task, or is close enough

Create or switch to a new branch if any are true:

- current branch is `main` or `master` and the task is not tiny
- task is a feature, fix, refactor, docs change, chore, or hotfix
- more than one file is likely to change
- review or rollback would probably matter

Recommend splitting work if any are true:

- the worktree contains unrelated changes
- one commit would mix different intentions
- the branch has lost focus

Allow direct work in `main` or `master` only if all are true:

- the edit is tiny
- risk is low
- rollback is obvious
- there is no sign that branch or PR workflow is required

Use `ready to commit` when the current branch is focused and the implementation looks complete enough for a clean commit.

Use `ready for PR later` when the current branch is focused, not mixed, and already looks like the right branch for eventual review.

## Naming Guidance

If a new branch is better, recommend 1-3 names that fit:

- `feature/...`
- `fix/...`
- `refactor/...`
- `docs/...`
- `chore/...`
- `hotfix/...`
- `codex/...` when the repo convention prefers agent-created branches

Use this format:

`type/scope-short-kebab-description`

Keep names short, specific, and easy to understand.

## Auto-Switch Behavior

If automatic local branch switching is enabled and `create a new branch` is the right decision:

- Choose the first good branch name, unless one recommended branch already exists and clearly matches the task.
- Prefer local-only commands:
  - `git switch -c <name>` when the branch does not exist yet
  - `git switch <name>` when the branch already exists
- Carry current work to the new branch only if the worktree is clean or the current changes are one logical task.
- Stop instead of switching if changes are mixed, HEAD is detached, or git indicates merge, rebase, cherry-pick, revert, or bisect state.
- Stop instead of switching if the user or repo instructions explicitly forbid automatic branch switching.
- Say one short line first with the planned branch name.
- If the switch fails, stop and explain the failure briefly.
- If automatic local branch switching is not used, explain why in one short plain-language line:
  - auto-switch is disabled for this repo
  - the worktree looks mixed
  - git state is unsafe for switching right now
  - explicit user or repo instructions forbid switching
- After switching, continue work on the new branch.

## Safety Rules

- After installation, the `machine branch workflow guard` block is the repo-level opt-in for local auto-switching.
- Do not create or switch branches if the user or repo instructions explicitly forbid automatic branch switching.
- Do not push unless the user explicitly asks.
- Do not merge unless the user explicitly asks.
- Do not force-push.
- Do not delete branches unless the user explicitly asks.
- Do not change remote state silently.
- Do not rewrite `AGENTS.md` outside install mode.

## Output

If the repo is not installed yet and the user explicitly invoked `$machine-branch`, ask the bootstrap question in the user's language before normal branch output.

After the user answers, either run Install Mode and continue, or continue with one-off runtime advice without patching.

If automatic local branch switching is enabled and a new branch will be used, include:

- `auto-switch: enabled`
- `planned branch: <name>`

Then create or switch branch after the explanation if it is safe to do so.

Always respond before implementation in the user's language with this section shape.

For Russian, use:

```md
### Machine Branch
Решение в одну строку: создать новую ветку

### почему
- причина
- причина
- причина

### что делать сейчас
Один конкретный следующий шаг
```

For Russian, allowed one-line decisions are:

- `остаться в текущей ветке`
- `создать новую ветку`
- `разделить текущую работу`
- `готово к коммиту`
- `готово к PR позже`

If a new branch is recommended, also include:

- `branch type: <type>`
- `good branch names: <name>, <name>, <name>`

Keep the reasons short, plain, and useful. Explain the branch choice like you are talking to a smart beginner. If moving away from `main` or `master`, briefly explain that it is safer, easier to review, and easier to roll back.

Good runtime phrasing:

- `You are in main, and this task is larger than a tiny safe edit. I will move it to a separate local branch so the main line stays clean.`
- `This branch already fits the task, so you can safely continue here.`
- `These changes look mixed. It is better to split them before continuing.`

Do not give a Git lecture. Be calm, direct, and practical.
