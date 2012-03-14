##Create local git copy

To create a local git working folder:

```git clone /home/git/MyProject```

To allow read/write access to the repo dir group:

```sudo chmod -R g+swX /home/git/MyProject```

To add user "ubuntu" to group "git":

```sudo usermod -a -G git ubuntu```

##Get commmit history

Useful for other commands.

`git log` or `git log -p file directory`

##Undelete a file from a specific commit
`git log` - Print list of commits.  Copy the alphanumeric ID of the one you want to pull from.

`git checkout ID FILE` - Restore a file to working.

`git commit -a` - You will be prompted to save a comment, probably using nano.

`git push` - Save the changes. (If you receive an error message, check that the user has read/write permissions on the git repo dir/files.)

##