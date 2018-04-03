### Branch model and naming convention

For git branches strategy use this [example](http://nvie.com/posts/a-successful-git-branching-model/)

A few refinement to the text:
* name of development branch is `dev`
* use `-` as a words separator and `_` as a separator for prefix and branch name
* use pattern `feat_***` for naming feature branches, keep it short and sweet, use nouns and adjectives to describe a new feature (eg `feat_my-awesome-toggle` that could be reduced to `feat_aw-toggle`)
* use pattern `rc_*.*` for naming release branches (eg `rc_0.5`)
* use pattern `hf_*.*.*` for naming hotfix branches (eg `hf_0.5.1`)


### Creating commits and merging branches

Don't put big chunk of code that you've written into one commit. Split it into small completed well-described steps, so your teammates would easily understand changes that you've made just from reading commit's names. If you fix any open issues on GitHub, please reference an issue number in your commit comment or at least in comment to pull request. See this [handy way](https://help.github.com/articles/closing-issues-using-keywords/) to do it.

In order to merge any branch in `dev` or `master` open a new pull request and shortly describe all changes that are made in the branch if it is not clear from the branch name. Assign two other team members for a code review and wait for their responses. Resolve all arisen question about your code and make necessary changes, but feel free to argue. After everyone agrees close pull request and merge branches. Don't forget to delete a remote branch after merging it and closing pull request.

Note, before creating pull request pull recent changes in target branch from remote repo and merge it into your current brach locally in order to resolve any possible conflicts in the code.



