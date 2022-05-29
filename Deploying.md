# Deploying

## Git changes:

Prior to deploying changes, you should push your feature branch changes to Github, open a PR, and merge your changes with the master branch. To push your changes to Github, simply run
```
git add <path to changes>
git commit
```
You should follow the best practices outlined [here](https://cbea.ms/git-commit/) when writing commit messages. You can then open a PR in Github and merge changes to the master branch.

## Deploying changes:

After you merge your code changes, you should pull your changes and then compile them. First switch back to the master branch with 
```
git checkout master
```
You can then pull your updated master branch with `git pull`, and then run
```
node_modules/.bin/yarn build
```
to compile the new changes. Then simply navigate to burk.colby.edu and do a full reload of the page (including the cache) to display code changes.