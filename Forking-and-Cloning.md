When you have cloned from the repo and you are not mentioned as a collaborator you cannot push to the repo. Instead you may fork it to your account and push whatever you want.

If you want to update your fork while the upstream fork is updated

<!-- language: lang-git -->

     git remote add upstream <path to repo>
     git fetch upstream
     git merge upstream/master master 
     git push origin master