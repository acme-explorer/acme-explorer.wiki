Follow [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) with some modifications.

In summary:

* Write commit messages following [these rules](https://chris.beams.io/posts/git-commit/).
* Main branch is the source of truth. All branches are created from it.
* Use feature branch from master.
* Release branch are created from master.
* All commits are lint, test and build on Github Actions.
* Only merges to master are published on Github Package.