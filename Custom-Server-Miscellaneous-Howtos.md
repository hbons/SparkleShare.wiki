##Create local git copy
To create a local git working folder:
```git clone /home/git/MyProject```
To allow read/write access to the repo dir group:
```sudo chmod -R g+swX MyProject```
To add user "ubuntu" to group "git":
```sudo usermod -a -G git ubuntu```

##Get commmit history
Useful for other commands.
`git log`
