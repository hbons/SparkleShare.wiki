Here are some things I wonder, I bet other SS users do too. How about we let people add questions and after a while we might be able to tell which are really frequent.

First question should be: How can I write a "numbered list" that leaves room for answers? this is irritating. I have to manually break lines and indent each?

1. If I think SparkleShare is not "working" to quickly synchronize, what can I do to monitor the situation and help to debug it?

 Answer: monitor the file ~/.config/sparkleshare/debug_log.txt. Run 
 "tail -f ~/.config/sparkleshare/debug_log.txt" and info added will fly onto 
 the terminal. That file is updated when SS does something. When SS is 
 functioning properly, changes to files in a monitored folder will be 
 reflected very quickly at the end of that file. 

2. SparkleShare seems to ignore file modification times. When it updates something from the other computer, the file times always show the current time on this computer, not what, in my opinion, would be the correct time--the time that the file was modified on the other system. Am I seeing this right? This seems really bad. 

 Answer: this is a git thing, get used to it. git and sparkle are not equal to "rsync -a". 

3. I forgot to start Sparkle on my Debian Linux desktop computer, and now I'm on my laptop. I want to start SparkleShare over there, so changes will get pushed to a server. I can ssh into the desktop. I can run "sparkleshare start", the sparkleshare applet from that other machine pops up on my laptop's notification bar--I see 2 SS applets side by side. The magic of X11 forwarding, I suppose. And when I close the terminal on the laptop, SparkleShare dies on the remote system. Its not running when I get back there. 

 Answer: This is an unsolveable problem. Go to your desktop and run
 SparkleShare over there, there's no alternative.

4. I followed your advice to try gitlab as a management system for Sparkle shares.  I'd like you to know that was a horrible, awful installation experience and I would not recommend it to anybody. Are there lots of users who are angry at you for suggesting gitlab on your main page?  I bet there are many :)

 Answer: Sorry, we should not have recommended that without warning. 
 Installing gitlab is a horrible ordeal that only expert system administrators 
 should attempt. As you might have noted, we provide the "dazzle" script to try 
 to handle the setup of a GIT server that can cooperate with SparkleShare. We 
 do that because the sequence of steps required is going to cause trouble for
 many people, and we can wrap that up in a tight script. Gitlab has no such 
 magic bullet. As of 2013-02-05, gitlab requires a successful installation 
 of git, gitolite, a MySQL database, a set of SSH keys, an web server replacement 
 called nginx, as well as several modifications to ruby that are virtually 
 impossible to track because they are not part of any managed package 
 installation process. Unless you are a full time sys admin or super eager 
 sys admin with plenty of patience and a "test computer" to act as a guinea 
 pig, don't bother with gitlab just yet. 

5. What happens if a file is edited on 2 systems.  Suppose one is a laptop that is off the network for a while, and when the laptop comes back, it tries to submit its changes that conflict with the changes on the other system. How does Sparkle notify the user of the problem?  

 Answer: God only knows.

6. Is SparkleShare supposed to survive suspend/wakeup on a laptop?  I'm running Debian on all my systems with SS-1.0.  One of my computers is an "always on" desktop, while 2 are laptops that suspend frequently. It appears that the SparkleShare process is still running when the laptop wakes up, but the SparkleShare folders don't appear to update until I edit a file in that directory. It appears as if SparkleShare is still suspended until it gets jostled. Have you seen a similar problem? How to diagnose it?

 Answer: this problem is reported intermittently, user logs don't seem 
 to show a systematic explanation. System re-starts and re-checking of 
 network connectivity seems to help, and manual restarting of sparkleshare often helps. 

7. I have used a SparkleShare folder to organize a large collection of pdf files and e-books. I renamed them, put them in folders, renamed the folders, etc. I notice the directory has become MASSIVELY huge because git doesn't really rename files, it simply creates new files to monitor with the new names and it still keeps the history on the filenames that are no longer in use. The only fix I can see is to start a whole new repository, copy the files over, and destroy the old one. Is that the best we can so?

 Answer: why doesn't somebody who is good at git and scripting write 
 a dependable script to scan the current files showing in a repo and 
 purge and shrink and smash away the other stuff? 

