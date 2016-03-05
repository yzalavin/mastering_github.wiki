When you have cloned from the repo and you are not mentioned as a collaborator you cannot push to the repo. Instead you may fork it to your account and push whatever you want.

If you want to update your fork while the upstream fork is updated

`git remote add upstream <path to repo>`  -  add remote to upstream
`git fetch upstream` - fetch changes
`git merge upstream/master master`  -  merge them into master
`git push origin master`  -  push them to your repo