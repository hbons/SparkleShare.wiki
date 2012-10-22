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

##Creating Git container for use with Sparkle Share

If you are not setting this up on Linux, and can't use [Dazzle](https://github.com/hbons/Dazzle) to set up Git, or want to do it yourself, you will need to create a 'bare' container on the system you plan to use as your Sparkle Share server, after installing Git, of course.

`git init --bare /Path/To/NAME.git`

##