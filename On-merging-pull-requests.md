Let's consider an example: we're merging `foo` branch into `dev`.
```bash
git checkout foo
git merge --no-ff dev -m "Pull changes from dev"
# resolve merge and test, commit any changes made during this process
git checkout dev
git merge --no-ff --no-commit foo
npm version patch
git commit -a -m "Commit message"
# the commit message should start with a capital letter and should briefly describe the issue that the branch refers to
git push origin master
git push --tags
npm publish
```