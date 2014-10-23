#### [[HOME]] / How to develop / Contributing

## Prerequisites

Webino™ uses [Git](http://git-scm.com/) for maintaining the code base and [Github](https://github.com) to share repositories. It's required that you read following rules before your contribution.

**It's required to have installed the Webino Development Kit**, globally. <br />
To install development toolkit, run `sudo npm install webino-devkit -g`  <br />
[Read more on webino devkit installation](How-to-install-webino-devkit) <br />

## How to commit

1. [Fork](https://help.github.com/articles/fork-a-repo/) one of the Webino repositories
- On your machine, go to Webino modules workspace directory `/var/www/public/webino/modules/`
- Clone your fork of the Webino repository here

### Commit a hotfix

Create a hotfix when you want to patch something in the master branch.

1. Go to cloned repository directory
- Checkout master branch `git checkout master`
- Create new branch for your changes `git checkout -b hotfix/<hotfix-name>` <br />
  *NOTE: Replace "&lt;hotfix-name&gt;" with a short meaningful expression.*
- Do your commits
- Publish your hotfix `git push origin hotfix/<hotfix-name>`
- Create a [pull request](https://help.github.com/articles/creating-a-pull-request/) to the upstream Webino repository

### Commit a fix

Create a fix when you want to patch something in the develop branch.

1. Go to cloned repository directory
- Checkout develop branch `git checkout develop`
- Create new branch for your changes `git checkout -b fix/<hotfix-name>` <br />
  *NOTE: Replace "&lt;fix-name&gt;" with a short meaningful expression.*
- Do your commits
- Publish your fix `git push origin fix/<fix-name>`
- Create a [pull request](https://help.github.com/articles/creating-a-pull-request/) to the upstream Webino repository

### Commit a feature

Create a fix when you want to add new feature.

1. Go to cloned repository directory
- Checkout develop branch `git checkout develop`
- Create new branch for your changes `git checkout -b feature/<feature-name>` <br />
  *NOTE: Replace "&lt;feature-name&gt;" with a short meaningful expression.*
- Do your commits
- Publish your feature `git push origin feature/<feature-name>`
- Create a [pull request](https://help.github.com/articles/creating-a-pull-request/) to the upstream Webino repository

### Update your fork

After you create a fork and meanwhile the Webino repository changed, you have to update your fork.

1. Add the remote, call it "upstream":
  - `git remote add upstream https://github.com/<vendor>/<repo>.git` <br />
  *NOTE: Replace "&lt;vendor&gt;" with webino and "&lt;repo&gt;" with required Webino repository name.*
- Fetch all the branches of that remote into remote-tracking branches:
  - `git fetch upstream`
- Make sure that you're on required branch, depends on a type of commit you want to do:
  - `git checkout <branch>` <br />
  *NOTE: Replace "&lt;branch&gt;" with develop for fix / feature or master for hotfix.*
- Merge your local branch with the upstream branch.
  - `git merge upstream/<branch>`

### Pitfalls

Sometimes happens that you start writing code before creating a branch. There is a quick-fix for that kind of situation:

1. Add your changes to the stash `git stash`
- Create new branch `git checkout -b <branch>` <br />
  *NOTE: Replace "&lt;branch&gt;" with required branch name, depends on type of commit.*
- Apply your changes to a new branch `git stash apply`
- You can continue working on your code or commit a change

## Continue on

There is the Webino Development Kit for a development automation.

[[How to use webino devkit]]