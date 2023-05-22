##  Installing sourcetree

https://www.sourcetreeapp.com/ 

##  How to setup git at your local machine

Refer to this [chat](https://chat.openai.com/c/710b925f-ca71-4f9f-8301-5ac1172a4e42).

$ git config --global user.name "Your Name"
$ git config --global user.email "youremail@example.com"

$ And setup SSH key on the new device using ssh-keygen 
$ And store it in the Github online repository

## If encountering error message such as:

The authenticity of host 'github.com' can't be establish, remember to run:

$ ssh -T git@github.com

To add github.com to the list of known hosts and so to authenticate it.

## When you have a empty folder at your local machine

* echo "# first" >> README.md
* git init
* git add README.md
* git commit -m "first commit"
* git branch -M main
* git remote add origin git@github.com:paulhjwu/first.git
* git push -u origin main

## …or push an existing repository from the command line

* git remote add origin git@github.com:paulhjwu/first.git
* git branch -M main
* git push -u origin main