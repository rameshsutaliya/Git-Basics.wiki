# Welcome to the Git-Basics wiki!
## 1. Git installation:-
### For Linux:-
     `$ sudo apt-get install git`
![git installation Image on Linux](https://github.com/rameshsutaliya/Git-Basics/blob/master/Images/GitInstallation.png)

### For Windows:-
      download the instaler from htp:/git-scm.com/downloads and run the downloaded installer.
        I will suggest for git bash but you can also use the git desktop.
## 2. Git config:-(same for both Linux and Windows, git bash)
    Open the terminal or git bash.
    `$ git config --global user.name "your-username"`
    `$ git config -global user.email your-email@youremail.com`
![Git config](https://github.com/rameshsutaliya/Git-Basics/blob/master/Images/gitconfigs.png)    

## 3.A Adding your SSH key for a particular repo:-
### Open terminal/git bash type:-
    `$ cd ~/.ssh`
    ` ssh-keygen -t rsa -C your-email@youremail.com`
     enter enter enter(or just put the location and password>4 length)
     Now copy the content of the `id_rsa.pub` either using by some editor or some appropriate commend(example:- gedit id_rsa.pub).
![Generating SSH key](https://github.com/rameshsutaliya/Git-Basics/blob/master/Images/addingSshKey.png)

### Now open the git repo.
    * Click on the settings(repo settings not your account setting)
    * Click on Deploy keys Now enter the title(what it denots) and paste the copied id_rsa.pub data in key section.
![Repo setting](https://github.com/rameshsutaliya/Git-Basics/blob/master/Images/Reposetting.png)
    
### configurations you are able to access the private repo (here access is given to you by someone else or in organization)
![Copied id_rsa.pub data](https://github.com/rameshsutaliya/Git-Basics/blob/master/Images/Adding%20SSH%20keyCopyPast.png)
## 3.B  Adding your SSH key to your account:-
     Do the same do the same things but add the key with your account settings:-
#### righcornerprofileImage->settings->SSH and GPG keys->Add New SSH key->do the same thing.

This will provide you all the repos access which your account have.

![User setting window](https://github.com/rameshsutaliya/Git-Basics/blob/master/Images/USER_Setting.png)

## Testing of proper key:-
Now clone the repo through command line:-
![Clonning the private repo](https://github.com/rameshsutaliya/Git-Basics/blob/master/Images/Adding%20%26%20clone%20the%20private%20repo.png)
# Git Concepts:-

![Git basic concepts](https://github.com/rameshsutaliya/Git-Basics/blob/master/Images/gitLife.png)

# Git Commends:-

## gitinit:-
   gitinit creates an empty reposiory or re-initializeexisting one.

## git clone:-
   `git clone <remote-repo>`
   Cloning a project from a Remote repository
   Syntax Example: `git clone git@github.com:rameshsutaliya/MyPreps.git`

## git add <file>
   for new and modified files
   `git add A (or) git ad --al`(generally don't use it when there is some compilation things involved or gitignore file don't have proper suppling).

## git stash
   `git stash`
   Stage All files with changes(it stores all your local changes in as temp data)
   `git stash apply`
    This will append your code change on local system/branch.

## git rm
   `git rm <file>`
    for deleted files

## git mv
    `git mv <old file-name> <new file-name>`
    for renamed file

## git commit
    `git commit -m "mesage"`
    Commit all staged file changes.
    `git commit -amend`
    Commit you code change in with last commit(make sure last commit is belongs to you otherwise your code change will go in someone else's commit).

## git status
    `git status`
    show the status of the files.
## git push
    `git push`
    pushes changes from the local repository to the remote repository along with all the necessary commits and internal objects.

## git pull
    `git pull`
    fetches changes from a remote repository to a local repository.

## git branch
    `git branch <branch-name>`
    To create a new branch.

## git checkout
    `git checkout -b <newbranch-name>`
    This command will create new branch and checkout the new branch at the same time.
    
    `git checkout <oldbranch-name>`
    This will shift you from current branch to other branch.

## git merge
    `git merge <branch_name>`
    Merge into the branch.

## git log
    `git log`
    To list the commit data.

## git reset
    `git reset`
    To undo previous commit.
## git revert
    'git revert'
    The "git revert" undoes a commit. But, instead of removing the commit from the project history, it undo the changes introduced by the commit and appends a new commit with the resulting content.



# General development scenario:- 
>*  git clone <clone link>
>*  cd <repo_name>
>* code change and testing your code locally.
>* git stash(store your local change in temp)
>* git pull(get the latest code from master/mainline or origin/master).
>* git stash apply(and resolve the conflicts)...
>* test again:- everything is fine...
>* git checkout -b <newbranch_name> (not require every time but many organization use this way and others use direct master branch).
>* git add <your changed files>
>* git commit -m "My code change subject"
>* git push or git push --set-upstream origin/master(here it again depends on your repo setting it can be origin or origin/master).

>* Now goto your branch commit and add the reviewers and raise the pull request...

## Note:-A few commends I'm not going to add here, which are required when there is some conflicts and merge problems and all. You can see these too:- git soft revert, hard revert, git cherry-pick, git rerere and git config settings...