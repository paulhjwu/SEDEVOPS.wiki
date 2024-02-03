##  How to configure git and setup SSH key for syncrhonizing source codes between your local machine and github repository

Assume you already have git command installed in your local Linux/MacOS/WSL computer (vocareum already has git installed)

`$ git config --global user.name "yourname"`

`$ git config --global user.email "youremail@example.com"`

`$ ssh-keygen -o`

* Copy the public key from ~/.ssh/rsd_rsa.pub 

* Paste the public key in the key field by creating a SSH keypair under https://github.com/settings/keys in your account setting

Refer to this [video](https://www.youtube.com/watch?v=Z3ELWci34cM).

<!-- Refer to this [chat](https://chat.openai.com/c/710b925f-ca71-4f9f-8301-5ac1172a4e42). -->


## You may first initiate repository in your github account, assumed it is called "first.git"

### When you have an empty directory at your local computer/vocareum.

`git clone git@github.com:paulhjwu/first.git`

Refer to this [github doc](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

### When you have an existing repository (at your local computer/vocareum) that already contain some codes, from the command line

`git init`

`git add .`

`git commit -m "First Local Commit"`

`git remote add origin git@github.com:paulhjwu/first.git`

`git checkout -b main`

`git pull origin main --allow-unrelated-histories` (so to allow readme and local stuff to be merged)

## You may 'push' an existing folder at your local machine/vocareum to github

`echo "# first" >> README.md`

`git init`

`git add README.md`

`git commit -m "first commit"`

`git checkout -b main`

`git remote add origin git@github.com:paulhjwu/first.git`

`git push -u origin main`

## If encountering error message such as:

The authenticity of host 'github.com' can't be establish, remember to run:

`ssh -T git@github.com`

To add github.com to the list of known hosts and so to authenticate it.

##  Installing sourcetree

https://www.sourcetreeapp.com/ 

##  How to setup ssh keys for git clone

* https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
* https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account

##  How to create a replicate of a repository

* `git clone --bare git@github.com:paulhjwu/staycationX.git`
* `cd staycationX.git`
* `git push --mirror git@github.com:paulhjwu/stayZ.git` (push to new repository)
* `cd ..`
* `rm -fr staycationX.git`

## References:

* For interacting local change not tracked

https://stackoverflow.com/questions/4157189/how-to-git-pull-while-ignoring-local-changes 