###Basics
There are three levels of config: local(this repo), global(all repos for the user) and system(all the users).

Check your configs

`git config --global --list`

Set your configs

`git config --global <name> <value>`

If I want you to use the awesome VIM instead of boring nano I could use

`git config --system core.editor vim`

While pulling from a repo you might want to use `git pull --rebase` (that is actually best practice)

`git config --global pull.rebase true`

To enable [Reuse Recorded Resolution](https://git-scm.com/blog/2010/03/08/rerere.html) (rerere is a cool feature that enables git to memorize how you've solved the conflicts in the past and automatically do it in the future)

`git config --global rerere.enabled true`

##ALIAS! ALIAS! ALIAS!

After creating this alias you will be able to run `git s` to show status in silent (more compact to view) mode

`git config --global alias.s "status -s"`

To use more verbose, decorate and graph like log with `git lg` command

`git config --global alias.lg "log --oneline --decorate --all --graph"`

To share git config between the programmers you may use either Wiki page or dot file inside a repo
