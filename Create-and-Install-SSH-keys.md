# Create and Install SSH keys for use in GitHub
This is a quick summary of steps needed to create and install a ssh key pair for use with github via GITBash command line. Mostly cribbed from https://help.github.com/articles/generating-ssh-keys/

This is the process that worked for me on a windows 10 environment. <OSX process tbd>

## In the Git Bash tool
0. If you don't already have it, install Git for windows (available at https://git-scm.com/download/win). This installation will include the GIT Bash utility. You will be generating the ssh keys from this command line tool, so go ahead and launch it.

1. At the Bash command prompt, type the following _(replace the email below with yours)_:

    `$ ssh-keygen -t rsa -b 4096 "littleponyfan@rainbows.com"`

    ssh-keygen will prompt for a file name, just hit enter to use the default filename.  
    When asked for a passphrase, you will want to type in something 'fairly' complex.  

2. The ssh-keygen app will then output the following information:  
	- the location of your top secret private key file (id_rsa),
	- the location of your public key (id_rsa.pub),
	- some other stuff.
	
3. Start the ssh-agent application by typing the following command:

    `$ ssh-agent -s`

4. when that returns, type the following to load your SSH private key into the ssh-agent:

    `$ ssh-add ~/.ssh/id_rsa`

5. Once thats done, you will want to add your public key to your github account. Since you're at the commandline, type in the following:

    `$ clip < ~/.ssh/id_rsa.pub` _(This will write the contents of id_rsa.pub to the windows clipboard.)_

## In github.com
6. If you dont have it up already, open your github account from a web browser.
7. in github:  
	1.  click on your profile photo,  
	2.  click settings,   
	3.  click SSH Keys,   
	4.  click Add SSH key  	
	5.  In the title field, type in something to remind you what system this key is for ("basement computer", "laptop found at starbucks", etc.)  
	6.  In the key field, paste the contents of your clipboard.  
	7.  Click add key.  
	8.  Confirm by entering your github password.

At this point you should beable to clone repos using ssh.
	
