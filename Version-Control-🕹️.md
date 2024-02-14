Version control is a method of tracking code changes so that if something goes wrong, people can compare multiple code versions and rollback to any prior version that they desire. It is absolutely necessary where numerous developers are constantly working on/changing the source code.

## [GIT](https://git-scm.com/) 
![git](https://git-scm.com/images/logo@2x.png)

In this project we use GIT as version control. Git is an environment that I am familiar with and is also popular, which makes it easy for me to use.

## Git commands

`git config`: to configure the author's name, email address etc.

`git init`: to create an empty Git repository 

`git clone <path>`: to copy a Git repository from a remote source to a local repository

`git status`: to see the status difference between an index and working directory files

`git pull`: to fetch and merge the changes in the remote repository to the working directory

`git add .`: to add all files in the working directory to the index

`git commit -m "message"`: to take all the changes written in the index to the HEAD branch with a -m message

`git push`: to push all changes to the remote repository

`git reset`: to reset the index and working directory to the state of the last commit


## SSH
### What is ssh?
SSH (Secure Shell), is a network communication protocol that allows two computers to interact and exchange data. The connection between the two machines is secured by default via ssh, making it acceptable for usage on insecure networks.

I used ssh in this project. Because of my previous experience with ssh, I realized that it was much easier to use than http, so I gave up using http and switched to ssh.


## GitHub

I use the Terminal to process the files to GitHub, because it's easier for me to use. I commit the information to GitHub using the Command Line like this:

1. `ls`
2. `cd <directoryname>`
3. `git status`
4. `git pull //not always`
5. `git add .`
6. `git commit -m ":<emojiname>: message"`
7. `git push`
8. `git status`

### Source 
* https://blog.cpanel.com/git-version-control-series-what-is-git/ https://www.softwaretestinghelp.com/version-control-software/#1_Git
* https://dev.to/neshaz/git-commands-ultimate-tutorial-part-2-7ko
* https://www.ucl.ac.uk/isd/what-ssh-and-how-do-i-use-it#:~:text=SSH%20or%20Secure%20Shell%20is,web%20pages)%20and%20share%20data
* https://git-scm.com/

