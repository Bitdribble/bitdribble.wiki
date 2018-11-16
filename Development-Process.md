# Development Process

1. Check out private branch. In our example, the private branch is called `devel`.

2. Optionally set up Travis-CI build on the private branch

3. Do development, test build on all supported platforms

4. If #2, check for Travis-CI build completion success

5. Create Pull Request

6. Pull Request is automatically built by Travis-CI

7. One of code owners approves pull request.

8. If preserving the private branch, do `git checkout master; git pull; git checkout devel` to update its master branch after the pull request is checked in.

# The bitdribble-doc repository

Changes to the bitdribble-doc repo follow the same process, preferably using the same branch name as the branch used in the bitdribble repo. The bitdribble-doc repo is, however, not built on Travis-CI, but on ReadTheDocs.com, which does not have support for building pull requests.