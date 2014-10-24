#### [[HOME]] / How to develop / Contributing

## Prerequisites

Webino™ uses [Git](http://git-scm.com/) for maintaining the code base and [Github](https://github.com) to share repositories. It's required that you read following rules before your contribution.

**It's required to have installed the Webino Development Kit**, globally. <br />
To install development toolkit, run `sudo npm install webino-devkit -g`  <br />
[Read more on webino devkit installation](How-to-install-webino-devkit) <br />

## How to commit

1. [Fork](https://help.github.com/articles/fork-a-repo/) one of the Webino repositories
- On your machine, go to Webino workspace directory
- Clone your fork of the Webino repository here

### Commit rules

- Do not commit everything at all
- Appropriate tests should be included in the same commit
- Code does not generate any errors neither E_STRICT
- Your code does not break any tests
- Your code change is tested
- You are commiting all needed files
- You are not commiting useless white-space changes
- The code uses only tabs for indentation
- The code does not contain white-space on the right side
- You keep code convention & [coding standard](http://www.php-fig.org/psr/psr-2/) used in Webino™

### Commit a hotfix

Create a hotfix when you want to patch something in the master branch.

1. Go to cloned repository directory
- Checkout master branch: <br />
  `git checkout master`
- Create new branch for your changes: <br />
  `git checkout -b hotfix/<hotfix-name>` <br />
  *NOTE: Replace "&lt;hotfix-name&gt;" with a short meaningful expression.*
- Do your commits
- Publish your hotfix: <br />
  `git push origin hotfix/<hotfix-name>`
- Create a [pull request](https://help.github.com/articles/creating-a-pull-request/) to the upstream repository

### Commit a fix

Create a fix when you want to patch something in the develop branch.

1. Go to cloned repository directory
- Checkout develop branch: <br />
  `git checkout develop`
- Create new branch for your changes: <br />
  `git checkout -b fix/<fix-name>` <br />
  *NOTE: Replace "&lt;fix-name&gt;" with a short meaningful expression.*
- Do your commits
- Publish your fix: <br />
 `git push origin fix/<fix-name>`
- Create a [pull request](https://help.github.com/articles/creating-a-pull-request/) to the upstream Webino repository

### Commit a feature

Create a fix when you want to add new feature.

1. Go to cloned repository directory
- Checkout develop branch: <br />
  `git checkout develop`
- Create new branch for your changes: <br />
  `git checkout -b feature/<feature-name>` <br />
  *NOTE: Replace "&lt;feature-name&gt;" with a short meaningful expression.*
- Do your commits
- Publish your feature: <br />
  `git push origin feature/<feature-name>`
- Create a [pull request](https://help.github.com/articles/creating-a-pull-request/) to the upstream Webino repository

### Update your fork

After you create a fork and meanwhile the Webino repository changed, you have to update your fork.

1. Add the remote, call it "upstream": <br />
  `git remote add upstream https://github.com/<vendor>/<repo>.git` <br />
  *NOTE: Replace "&lt;vendor&gt;" with webino and "&lt;repo&gt;" with required Webino repository name.*
- Fetch all the branches of that remote into remote-tracking branches: <br />
  `git fetch upstream`
- Make sure that you're on required branch, depends on a type of commit you want to do: <br />
  `git checkout <branch>` <br />
  *NOTE: Replace "&lt;branch&gt;" with develop for fix / feature or master for hotfix.*
- Merge your local branch with the upstream branch: <br />
  `git merge upstream/<branch>`

### Pitfalls

Sometimes happens that you start writing code before creating a branch. There is a quick-fix for that kind of situation:

1. Add your changes to the stash: <br />
  `git stash`
- Create new branch: <br />
  `git checkout -b <branch>` <br />
  *NOTE: Replace "&lt;branch&gt;" with required branch name, depends on type of commit.*
- Apply your changes to a new branch: <br />
  `git stash apply`
- You can continue working on your code or commit a change

## Continue on

There is the Webino Development Kit for a development automation.

[[How to use webino devkit]]