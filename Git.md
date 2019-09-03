## Workflow

This team has decided to use a slightly modified version of the Trunk based development workflow. You can read more about it here: https://trunkbaseddevelopment.com/.

The gist of trunk based development is to avoid creating a lot of branches because it creates extra hassle. Following this directive, the team decided to use two branches, `dev` and `master`. As you may have already guessed, `dev` is used for regular development work between releases, while `master` is used for building releases.

At the end of a sprint the dev branch is merged back into master and a new release is created. This way master always contains the latest release.

### Rationale

When starting out, it is recommended to not use a complicated workflow like Git-Flow, since creating pull requests and advanced branching strategies will slow down development. The goal when starting up is to create a MVP (Minimum Viable Product) as fast as possible and for that a much looser, faster workflow is required.

Once the initial MVP has been created and the team has become accustomed to the workflow, we might decide to switch to or incorporate some parts of a more advanced workflow.

## Git Branches

We make use of two branches:

- `dev`: Development branch
- `master`: Release branch

**DO NOT** commit directly to `master`. Make sure you are on the `dev` branch when developing. You should only need to be on `master` when creating the release during the end of the sprint.

## Commits - Size matters

Because we implement peer-reviews, it is imperative that the commits are small. Large commits are cumbersome to review and it's more difficult to revert them. A good rule of thumb is to follow the same guideline that is used for functions, [Curly's Law: Do One Thing](https://blog.codinghorror.com/curlys-law-do-one-thing/).

Commits should express one single change. If you notice that you have made multiple changes, please split the changes into mulitple commits. You can commit only certain changes made to a file by using the `-p` flag for the `git add` command:

```bash
$ git add -p test.txt
$ git commit
```