# git/forks

Basic commands are enough to work on your own repositories or at your job,
where you most likely have write permissions (create branches, etc.).

But what if you want to contribute to an open source project where your
permissions are limited? That's where forks come in handy.

<!-- index-start -->
## Index

- [How to](#how-to)
- [Commands](#commands)
  - [remote](#remote)
  - [push](#push)
  - [pull](#pull)
- [PR & Merging](#pr--merging)
<!-- index-end -->

## How to

To create a fork on GitHub, go to the repo you want to fork and click on the
`Fork` button. This will create a copy of the repository on your account.

This copy does NOT get updated automatically, meaning that pushes to the repo's
default branch (`master` or `main`) won't reflect on your side, but there is a
`Sync fork` button on your copy.

## Commands

### remote

You will commonly need two remote branches:
- `origin`: points to your fork.
- `upstream`: points to the original repo.

For example:

```sh
git remote add origin https://github.com/yourname/fastapi
git remote add upstream https://github.com/fastapi/fastapi
```

### push

After committing your code, you need to push your changes to your a branch as
you'd normally do, but note that you are still pushing the changes to your
fork, not the remote repository.

```sh
git push  # you are pushing to https://github.com/yourname/fastapi
```

### pull

In case you need to pull changes from the `upstream` repository, you'll need to
specify it to `git pull`. Otherwise, it will pull from `origin`.

```sh
git pull upstream  # you are pulling from https://github.com/yourname/fastapi
```

## PR & Merging

Once your refs are pushed, go to GitHub. A banner should appear asking you if
you want to create a PR with the new changes. If it doesn't appear, click on
the `Pull requests` tab, then `New pull request`.

You'll notice the "select" elements are not the same as when you open a PR to
a repo where you have write permissions: you not only need to pick the `base`
and `compare` branches, but also the `base` and `head` repositories:

- `base`: destination where your changes will be applied.
- `head`: your fork.
