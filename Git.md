# Guidelines for This Project
* ALWAYS work on a separate branch! Make a PR (pull request) whenever you have finished a task so that it may be checked and reviewed.
* Name the separate branch [activity_name]/[task].    
For example, [activity_name] can be 'bug', 'task', etc. and [task] will be 'game', 'create_button', 'create_home_page' etc.
* NEVER edit directly on the GitHub repository!
* ALWAYS add descriptive messages when committing or creating a PR.
* You should 'git pull origin master' when you can or after certain tasks have been merged to the master branch. I'll leave it up to your judgment when to pull from origin.

## New to Git?
Tell Git what your username and email is so that future commits will be recorded under this account:    

    $ git config --global user.name 'Your Name'
    $ git config --global user.email you@somedomain.com

You may also need to set up a RSA key or something of the like. 

## Basics
    git status                         # Checks the state of the current repository
    git push origin [branch_name]      # Pushes the [branch_name] to [origin]
    git add .                          # Adds all files to the staging area. If you want to only add a specific file then write the specific file name
    git commit -m "MESSAGE"            # Commits the added files
    git diff                           # Displays what changes have been made since last commit and are not yet staged
    git pull origin [branch_name]      # Pulling is two things: Fetch and Merge. Look it up if you want to learn more
    

## Branching
    git checkout [branch_name]        # Go to a different branch
    git checkout -b [branch_name]     # Create a new branch and go to it
    git branch                        # Check out which branches you have and which branch you are on

## Flags
-a: all changes  
-m: message  
-am: all changes + message  

## Rebase
Rebase is a bit more complicated, and there may be a time you may need it. Check out more info at <https://help.github.com/articles/about-git-rebase/>.

