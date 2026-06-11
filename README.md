# onecommit tools

Git helpers for contributing to repositories that require a single commit per PR (e.g. [JAX](https://github.com/jax-ml/jax)).

The workflow: develop freely with as many commits as you like on a feature branch, then use these tools to squash, push, and clean up.

## Setup

Add this directory to your PATH:

```bash
export PATH="$PATH:/path/to/onecommit_tools"
```

## Tools

### `git flatten [remote]`

Squashes your branch into a single commit and pushes it to a `_flat` branch for PR submission.

1. Creates (or resets) a `<branch>_flat` branch from your current branch.
2. Squashes all commits since `main` into one, keeping only the first commit's message.
3. Force-pushes the flat branch to the remote.
4. Deletes the flat branch locally.

Your working branch is left untouched, so you can keep developing and re-flatten at any time.

### `git shove [remote]`

Force-pushes the current branch to the remote, then switches to `main` and deletes the branch locally. Useful when you're done with a branch and want to push and clean up in one step.

### `git cleanup`

Deletes local branches that are fully merged into `main`. Also deletes branches whose `_flat` counterpart is fully merged, since that means the PR was accepted.

## Defaults

All commands default to the remote that the current branch tracks. You can override this by passing a remote name as an argument.
