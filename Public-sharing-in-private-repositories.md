Here is a workaround to publicly share archives in a private repository on a **Linux** server. The only prerequisite is to have installed a web server like **Apache2**.  

First, on your SparkleShare client, add a folder into your repository like for example a folder named "Public". At the end of this tutorial, all the archives of the "Public" folder will be available via the apache web server. 

Second, on your GIT server, clone your repository somewhere (for example in your home directory) This can be done with the command:
 
    git clone /path/to/the/repository

You can remove all the directories unless "Public". Let's say that the Public folder is located in "/home/jon/MyRepo"

Now we have to make this directory available to the Apache web server. There are several ways to do that: a link, an alias... But **Be careful!** if you decided to clone the GIT repository inside your home directory do not allow the server to show your home! Let's say the public folder is accesible via: http://www.jonserver.com/public

And now the last step. If you drop a file on the public folder of the SparkleShare client, this file will not be available in _/home/jon/MyRepo/Public_ until you run a **git checkout** on your server. Doing it manually is not an option, but we can use _cron_ to automatically run the checkout every minute. In order to do that, just create the following script in your home directory, let's say we name it "update_public.sh":
  
    #!/bin/sh    
  
    cd /home/jon/MyRepo    
    git fetch origin    
    git reset origin/master    
    git checkout -f master -- Public    
    git clean -f    

And then we add the following line at the end of /etc/crontab file:

    *  *    * * *   jon   /home/jon/update_public.sh >/dev/null 2>&1    

Now restart the cron service:

    sudo /etc/init.d/cron restart

And that's all! Now, if you drop a file "example.txt" in the public folder of your SparkleShare client, it will be available (at most one minute later) http://www.jonserver.com/public/example.txt