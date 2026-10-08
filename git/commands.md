# git/commands

I've always loved Git. It's easy to use and easy to understand once you get the
hang of it, but I've always found the manual to be too long. Most of the times,
I just need a quick read about what a flag does but I find myself swimming in a
vast sea of text.

That's why I've decided to write my own little manual with the flags I commonly
use and some that are useful even though I don't use as much.

I've divided them into 2 categories:
- Beginner: commands everyone should know/uses everyday.
- Advanced: commands that can save you at specific times.

If you are a beginner, this will be easier to read if you know the basics:
- Working, staging and repository.
- What a branch is.
- What a commit is.

<!-- index-start -->
## Index

- [Beginner](#beginner)
  - [add](#add)
  - [status](#status)
  - [restore](#restore)
  - [commit](#commit)
- [References](#references)
<!-- index-end -->

## Beginner

### add

`git add <path>` adds the changes at `<path>` to staging.

This command rarely use flags, as you just pass it the path of the file(s) to
add to staging.

- `--renormalize`: applies normalization rules to all tracked files (those
that Git knows). Mainly used when `.gitattributes` is changed. Useful when a
team works with Windows and Linux, as it helps to normalize line endings.

<!-- TODO try the following:
- `-p/--patch`: 
- `-n/--dry-run`:
-->

### status

`git status` shows the paths with changes, both in staging and unstaged.

I've never had to use a flag with this command.

- `-s/--short`: outputs a shorter version of the changes.

### restore

`git restore <path>` restores changes on `<path>`.

You will normally use this command to discard changes in a file.

- `-S/--staged`: unstages changes in path, but doesn't discard changes.

- `-W/--worktree`: unstages and discards changes. Same as running
  `git restore -S <path>; git restore <path>`.

### commit

`git commit` creates a commit (record of changes).

This is one of the most used commands and key commands. Good commit messages
are written in imperative, small in size and are descriptive enough.

For the best practices, keep your commits small. In case of a rollback or bug,
you will thank yourself for not committing 100 files in just one commit.

Think of commits as if they were functions on code: each one should have one
responsability for simplicity.

Check out `Conventional Commits` and `The 50/72 Rule` on the [References](#references).

- `-a/--all`: skip staging for all tracked files (modified and deleted files,
  not new or untracked).

- `-m/--message`: adds a message to the commit. Use it multiple times in one
  commit to separate the message in paragraphs.

- `--amend`: changes a commit and opens an editor. If you add files to staging,
  your commit will include them. If you want to change the commit message you
  can change it on the editor or by using `git commit --amend -m "..."`.

- `--no-edit`: use it with `--amend` to avoid changing the commit message.

- `--date`: set the date and time of a commit (`%Y-%m-%d %H:%M:%S`). If you
  just specify the date (`%Y-%m-%d %H:%M:%S`), your current time will be added.

- `--allow-empty`: makes an empty commit. Useful to trigger pipelines upstream
  on specific cases.
<!-- 
### log

`git log`

### config

`git config`

### stash

`git stash`

### branch

`git branch`

### checkout

`git checkout`

### switch

`git switch`

## Advanced

### reflog

`git reflog`

### reset

`git reset`

### bisect

`git bisect` -->

## References

- Official version with everyday git commands: https://git-scm.com/docs/giteveryday
- Conventional Commits: https://www.conventionalcommits.org/en/v1.0.0/#summary
- The 50/72 Rule: https://deviq.com/practices/50-72-rule/
