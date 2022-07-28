```bash
# Prerequisites
❯ git remote -v
origin  git@github.com:OAK-Foundation/moonbeam.git (fetch)
origin  git@github.com:OAK-Foundation/moonbeam.git (push)
upstream        git@github.com:PureStake/moonbeam.git (fetch)
upstream        git@github.com:PureStake/moonbeam.git (push)
```

```bash
git checkout master
git fetch upstream
git merge upstream/master --ff-only
# Optionally reset to desired release commit
git push origin master

git checkout oak-staging
git checkout -b <feature-branch> # ex. nikhil/v0.9.20
git merge master
git push -u origin <feature-branch>

# PR from feature-branch to oak-staging (on our repo!)
# Once pr is merged cut release branch
# NOTE: DON'T SQUASH AND MERGE!
```