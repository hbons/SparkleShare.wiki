## Make sure you have git and openssh-server installed.
For Ubuntu: sudo apt-get install git openssh-server

## Create git user and a repo
Login to your server and perform the following commands or equivalent depending on your system:

    adduser ––disabled-password git
    cd /home/git
    sudo git init ––bare MyProject
    sudo mkdir .ssh
    sudo touch .ssh/authorized_keys

## Add client public keys
Open .ssh/authorized_keys in a text editor and paste the key that you previously copied at The client side step on a new line at the end of the file. This gives the client access to the git repository. If you want to give more people access to your project, just paste their keys on a new line at the end of this file.

## Fix ssh permissions:

    sudo chmod 700 .ssh
    sudo chmod 600 .ssh/authorized_keys
    sudo chown -R git:git .

## For Macs, also add the directory containing the git binary to your PATH:

    echo ‘export PATH=$PATH:/path/to/git/bin’ >> ~/.bashrc
    echo ‘export PATH=$PATH:/path/to/git/bin’ >> ~/.profile 

We’ve chosen to use the username git here because the client assumes this name. If you need to use a different username you can do so, just tell the client (in the next step) by prefixing user@ to the server address.

**For a more secure git environment, please consult [this article](http://eagain.net/blog/2007/03/22/howto-host-git.html) or other such guides.**