# git/commands

I've always loved Git. It's easy to use and easy to understand once you get the
hang of it, but I've always found the manual to be too long. Most of the times,
I just need a quick read about what a flag does but I find myself swimming in a
vast sea of text.

That's why I've decided to write my own little manual with the flags I commonly
use and some that are useful even though I don't them as much.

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
  - [clone](#clone)
  - [config](#config)
  - [add](#add)
  - [status](#status)
  - [restore](#restore)
  - [commit](#commit)
  - [remote](#remote)
  - [push](#push)
  - [pull](#pull)
  - [log](#log)
  - [stash](#stash)
- [References](#references)
<!-- index-end -->

<!-- TODO add info about config options for each command (e.g.: pull.rebase,
pull.squash, or pull.ff on git pull) -->

<!-- TODO add links to the official docs -->

## Beginner

### clone

`git clone <URL> <path>` copies the contents of a repository into a directory.

If `path` is not specified, it creates a directory with the same name as the
remote repository inside your working directory.

The `URL` supports the `ssh`, `git`, `http` and `https` protocols.

- `--depth <n>`: copies the last `n` commits.

### config

`git config` handles Git's configuration.

- `--get <option>`: echoes the value of `option`, if set.

- `--set <option>`: specifies a value for `option`.

- `--unset <option>`: removes the value for `option`.

- `--list`: echoes the values of every configuration `option` set.

You can also specify the level of those commands:

- `--system`: all users (`/etc/gitconfig`).
- `--global`: your user (`$HOME/.gitconfig` or `$HOME/.config/git/config`).
- `--worktree`: the current git repo (`$GIT_DIR/config.worktree`).

Some of the most common options:

- `user.name (string)`: the name you want to appear on you commits.

- `user.email (string)`: the email associated to your commits.

- `core.editor (string)`: used, for example, to edit a commit's message.

- `push.autosetupremote (bool)`: automatically create remote branch for push.

- `pull.autosetupremote (bool)`: automatically create remote branch for pull.

- `alias.<name> (string)`: set a code alias for `name`. For more on aliases,
  check out the [book](https://git-scm.com/book/en/v2/Git-Basics-Git-Aliases).

### add

`git add <path>` adds the changes at `<path>` to staging.

This command rarely use flags, as you just pass it the path of the file(s) to
add to staging.

- `-f/--force`: add ignored files, such as those listed on `.gitignore`.

- `-n/--dry-run`: prints the paths that would be added to the index.

- `-p/--patch`: interactively choose hunks and add them to the index. Useful
  when you don't want to commit the whole file, but specific changes on it.

- `--renormalize`: applies normalization rules to all tracked files. Useful
  when `.gitattributes` is changed (e.g.: a team works with Windows and Linux,
  as it helps to normalize line endings).

### status

`git status` shows the paths with changes, both in staging and unstaged.

- `-s/--short`: outputs a shorter version of the changes.

### restore

`git restore <path>` restores changes on `<path>`.

You will normally use this command to discard changes in a file.

- `-S/--staged`: unstages changes in path, but doesn't discard changes.

- `-W/--worktree`: unstages and discards changes. Same as running `git restore
  -S <path>; git restore <path>`.

### commit

`git commit` creates a commit (record of changes).

This is one of the most used commands and key commands. Good commit messages
are written in imperative, small in size and are descriptive enough.

For the best practices, keep your commits small. In case of a rollback or bug,
you will thank yourself for not committing 100 files in just one commit.

Think of commits as if they were functions on code: each one should have one
responsability for simplicity.

- `-a/--all`: skip staging for all tracked files (modified and deleted files,
  not new or untracked).

- `-m/--message <text>`: adds a message to the commit. Use it multiple times in
  one commit to separate the message in paragraphs.

- `--amend`: changes a commit and opens an editor. If you add files to staging,
  your commit will include them. If you want to change the commit message you
  can change it on the editor or by using `git commit --amend -m "..."`.

- `--no-edit`: use it with `--amend` to avoid changing the commit message.

- `--no-verify`: skips `pre-commit` and `commit-msg` hooks.

- `--date <date>`: set the date and time of a commit (`%Y-%m-%d %H:%M:%S`). If
  you just specify the date (`%Y-%m-%d`), your current time will be added.

  For example: `git commit --date 2026-11-25`

- `--allow-empty`: makes an empty commit. Useful to trigger pipelines upstream
  on specific cases.

Further reading:

- [Conventional
  Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary)
- [The 50/72 Rule](https://deviq.com/practices/50-72-rule/)

### remote

`git remote` manages the connections to the remote repository.

- `add <name> <URL>`: adds a named remote reference to a repository. This means
  that's where you will fetch, pull and push. The most common name for the
  remote reference is `origin`.

  For example: `git remote add origin <URL>`

- `rename <old> <new>`: changes the name of your remote reference.

  For example: `git remote rename origin upstream`

- `remove <name>`: deletes the link to the named reference. This means you will
  no longer talk with the named URL, but your code, commits and branches will
  still live unaffected remotely.

  For example: `git remote remove origin`

- `set-url <name> <URL>`: changes the URL of an existing remote reference.

  For example: `git remote set-url origin <URL>`

### push

`git push <remote> <branch>` updates remote refs (branches).

- `-u/--set-upstream`: set the upstream branch. Do this once and never write
  `remote` and `branch` again. This is done automatically when you create a
  branch if you've set `push.autosetupremote` to `true`.

  For example: `git push -u origin master` means that you are pushing `master`
  to `origin/master`.

- `-f/--force`: rewrite the remote branch with your local changes. Be careful!
  This may lead to losing data that was stored on the remote branch but was not
  present locally.

  Imagine you could freely push to `develop`. If your local `develop` was 100
  commits behind `remote/develop`, you'd be losing those.

- `--force-with-lease`: same as `-f/--force`, but will fail if your branch is
  not updated with it's remote counterpart.

  Imagine again that `remote/develop` that is 100 commits ahead of you. In this
  case, `push` will safe-fail so no progress is lost. Use `-f/--force` if you
  are really sure of what you are doing.

- `-d/--delete`: removes a branch that exists upstream.

  For example: `git push origin -d foo` would remove `origin/foo`, but not your
  local `foo`.

### pull

`git pull <remote> <branch>` fetches remote changes and merges them locally.

Merge strategies:

- `--ff-only`: fails if your local branch diverged from the remote branch (both
  branches share their root, but have commits that the other doesn't have).

- `--rebase`: reapplies your local commits on top of the remote branch, keeping
  a linear history.

  Same as `git rebase`.

- `--no-rebase`: merges the remote changes into your local branch. Can create a
  merge commit.

  Same as `git merge`.

- `--squash`: combines incoming commits into one. Doesn't create merge commits.

  Same as `git merge --squash`.

Flags:

- `--autostash`: creates a stash with your local changes and unstashes it after
  the pull is complete. Be aware that conflicts may appear after unstashing.

- `-p/--prune`: removes remote-tracking refs that don't exist on the remote.

### log

`git log <branch>` shows commits branch (you current if not provided).

- `--author/--committer <pattern>`: shows the commits made by an author that
  matches the pattern provided on the `Author` header.

  You can use `git log --author=<your-email> --oneline | wc -l` to get the
  total commits you made on a repository :)

- `--pretty <format>`: allows `oneline`, `short`, `medium`, `full`, `fuller`,
  `reference`, `email`, `mdboxrd` and `raw`.

  See https://git-scm.com/docs/git-log#_pretty_formats for the differences.

  It also allows you to pass your own format with `format:<string>`.

  See
  https://git-scm.com/docs/git-log#Documentation/git-log.txt-formatformat-string
  for more on format strings.

- `--oneline`: displays each commit in one line, with a shortened commit hash
  and the commit message (without body or footer).

  Same as `--pretty=oneline --abbrev-commit`.

- `--since/--after <date>`: show commits more recent than `date`.

  For example, `git log --since "2 weeks ago"`

- `--until/--before <date>`: show commits older than `date`.

  For example, `git log --until "2026-09-24"`

### stash

`git stash` saves local changes away and cleans your working directory.

It works with subcommands:

- `push`: default command. Saves your local changes to a new stash entry.

  - `-m/--message`: adds a message to the stash entry. If none is provided, the
    last commit message is used.

  - `-k/--keep-index`: stashes changes not added to the index (in other words,
    stash the changes you want to keep).

  - `-S/--staged`: stashes changes that are on the staging area.

  - `-u/--include-untracked`: stashes untracked changes (e.g.: new files that
    are not on the index).

- `list`: shows the current stash entries with a `stash@{n}` id.

- `apply [stash@{n}/n]`: applies a stash (0 by default) to the working
  directory.

- `drop [stash@{n}/n]`: remove a single stash entry (0 by default).

- `pop [stash@{n}/n]`: same as `apply + drop`. If conflicts appeared, the stash
  is not dropped.

- `clear`: removes all stash entries.

<!--
### checkout

`git checkout`

### switch

`git switch`

### branch

`git branch`
-->

<!--
## Advanced

### submodule

`git submodule`

### merge

`git merge`

### rebase

`git rebase`

### bisect

`git bisect`

### reflog

`git reflog`

### reset

`git reset`

### cherry-pick

`git cherry-pick`
-->

## References

- Official version with everyday git commands:
  https://git-scm.com/docs/giteveryday
