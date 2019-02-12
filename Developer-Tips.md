# Git
## Create a branch in Git from another branch and merge back

1. Create "newBranch" branch off "sourceBranch"
* `$ git checkout -b newBranch sourceBranch`

2. Make changes in your branch "newBranch"
3. Commit changes to branch "newBranch"
* `$ git commit -am "Your message"`

4. Merge your changes in "newBranch" to "sourceBranch" without a fast-forward
* `$ git checkout sourceBranch`
* `$ git merge --no-ff newBranch `

5. Push changes to the server
* `$ git push origin sourceBranch`
* `$ git push origin newBranch`