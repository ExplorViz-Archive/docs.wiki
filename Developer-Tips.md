# Ember.js and Node.js
## Introduction
During development, you will probably encounter different issues with Ember.js or Node.js. These will ultimately suspend your development.

Therefore, this wiki entry is supposed to gather common problems and workarounds. We encourage you to add unknown problems to the list.

### File watch limit is exhausted
If you encounter an error such as 
```
Build Error (WatchedDir)
watch /home/akr/git/explorviz/explorviz-frontend/public ENOSPC 
```
or something similar, try to increase the monitoring limit for all files inside a directory with
```
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```
More details can be seen [here](https://github.com/guard/listen/wiki/Increasing-the-amount-of-inotify-watchers#the-technical-details).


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

# Docker
## Remove all containers, images, and volumes

```
#!/bin/bash
# Delete all containers
docker rm $(docker ps -a -q)
# Delete all images
docker rmi $(docker images -q)
# Delete all volumes
docker volume prune -f
```