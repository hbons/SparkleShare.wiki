1. **Find your Sparkleshare Public Key:** This is located the Sparkleshare menu, under `Client ID`, and also in `~/.config/sparkleshare/<datestamp>.key.pub` or `~/.config/org.sparkleshare.SparkleShare/<datestamp>.key.pub` where `<datestamp>` is something like `2014-05-11_10h40`
1. **Add your SparkleShare Public Key to your Github account:** For Github, you'll do that on the [Github SSH Keys page](https://github.com/settings/ssh). On Gitlab, you'll do that on the [Gitlab SSH Keys page](https://gitlab.com/profile/keys). On Bitbucket, you'll find the SSH Keys here: https://bitbucket.org/account/user/USERNAME/ssh-keys/.
1. **Add your repo to SparkleShare:** You'll do this the usual way, by clicking the SparkleShare icon in the menubar, choosing the "SparkleShare" submenu, then choosing "Add Hosted Project ..."

This is required for both public and private repos.

## Your own GitHub Enterprise server

For your own GitHub Enterprise server, choose 'own server'.

The two fields in the 'Add Hosted Project' repo are in the style of 

1. (Address) ssh://git@your_ghe_domain_name
2. (RemotePath) Organization/RepoName

Note - no .git suffix.
Note2 - yes, the user is 'git' not your userid (you did register your SSH key right?)