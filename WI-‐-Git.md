# Creating A Repository
1. Open a web browser, usually Google Chrome.

2. In the Address/URL bar, enter https://github.com/ and press enter/return.

3. Click on the “Sign in” link.   At the time of this writing, it was in the upper right corner.

   **NOTE:** if you have the browser window smaller, it’s in the 3-lines menu (also known as a hamburger menu) in the upper right hand corner.   In this case, click on the hamburger menu and press the “Sign in” button.

4. Enter the username.

5. Enter the password.

6. Press the Sign in button

7. You should be on the pcrobotics2 Github home page.    In the upper left, you should see a “New” button.   If you see it and ready to create a new repository, then press “New”.

8. If you are not on the Home page, then click the hamburger menu in the upper left and select “Home”.    

    **NOTE:** You can also go to the repository page, by clicking any of the pcrobotics2 repositories on the left, then at the top of the page click on the “pcrobotics2” link, then click the “Repositories” tab near the top of the page.   This gives you a full list of repositories as well as the “New” button

9. In the “Repository name *” field, enter your repository name.    

    **NOTE:** If it’s the start of the season and you’re creating that year’s repository, I would use the following format for the name:

League-YYYY-GameName-Team#######

* League = FTC or FRC
* YYYY = Year of the game
* GameName = Name of the game
* Team####### = Team plus the team's number.
  * **FTC example:** Team19545
  * **FRC example:** Team3291

10. You can leave it as public unless you really, REALLY want to keep our code a secret, but in the spirit of coopertition I would leave it public.   If we can help other teams with something we’re doing better, then I say that’s good. 

11. Press the “Create repository” button at the bottom.

12. You will be given a screen of instructions to add your VSCode robotics project.   Not all of it works exactly as written for us.    At this point, we’ll assume you’ve done “WPILib: Create New Project” in VSCode and created the new robotics project.   I’ll make note of how to connect the new project and the repository in another section.

# Connecting the Repository to a VSCode Project

1. You’ve created a new VSCode project for the year or an additional one you’d like to add to a new repository.

2. You’ve created a repository using the “[Creating a Repository](https://docs.google.com/document/d/1NknKiNDMS3GMmjzzD10ITRtIjw3XfCuyRexv726EbK4/edit#heading=h.rwas7z41vbkw)” steps.

   **NOTE:** When you created the empty repository, Github will give you two sets of instructions.  These work in certain situations, but we need a modified version to get our VSCode project into our newly created repository.

3. In Github, copy the repository URL in the Quick setup section or from the repository page for use in an upcoming step.

4. In VSCode, in the menu bar click on “Terminal” and then click “New Terminal”.

5. In the new terminal, you’ll type the following commands, but you’ll have to replace the code repository URL with the URL of your new repository.

```
git init
git add .
git commit -m “Initial project commit (<Your Initials>)”
git branch -M main
git remote add origin <Your Repository URL from Github>
git push -u origin main
```

6. Open a new tab in your web browser, probably Chrome, and open Github.com.

7. Find the newly created repository either on the Github home page or on the repository tab.    

8. Confirm that the files from the newly created project have been uploaded.

## Explanation of Commands
### git init
This turns a directory into a local git repository.    You don’t necessarily need Github to have a git repository.    Github is just a way to share a repository easily.    There are other ways to have remote repositories that aren’t out on the Internet, but Github is used widely.


### git add .
This command stages all changed, created, or deleted files in a directory.   What makes this command stage “all” changed files is the period or “.”.  This could easily be changed to a specific directory or a specific file.

_Examples:_
// Adds all files in the main directory and subdirectories
`git add src/main`

// Adds only the RobotContainer.java file
`git add src/main/robot/RobotContainer.java`

// Adds all files in the robot directory that start with Robot
`git add src/main/robot/Robot*`

// Adds RobotContainer.java and Robot.java only
`git add src/main/robot/RobotContainer.java src/main/robot/Robot.java`

Staged files are the only files that can be committed.   VSCode usually asks you when you comment if you want to stage all changes.    I haven’t said “No” there so not sure if it lets you select which to stage or not.

`git commit -m “comment”` 
This merges the changed files into the repository, more specifically the branch you’re on.  The “-m” lets the command know that the next thing in quotes is a comment to help identify the merge or commit in the git log.   If you don’t have separate git users, then it’s always a good idea to add your initials to the comment

**NOTE:** git still creates a “master” branch by default.   This is still a bit archaic as the term “master” is derogatory.    At this point in the process the branch it’s on is “master”, but we’ll rename it in the next step

### git branch -M <branchname>
This command renames the current branch to what you put after the “-M”   This name can not have spaces, but you can use hyphens “-” or underscores “_” as part of it to simulate spaces.    Also, I believe it can only be alpha-numeric characters, no other symbols than I already described.

In the commands above, we’re renaming the current branch to be called main.

### git remote add origin <Your Repository URL from Github>
This command connects your local repository with your remote repository.   What it’s telling local git to do is add a new remote called “origin” and that is an alias for your remote repository URL.

In our command above, “origin” is the name of the remote and it points to your Github repository.

### git push -u origin main
This command is doing a few things.   It’s telling local git to push the changes from the main branch to the origin remote.    The “-u” is telling local git that “origin” is the upstream branch to push to and to monitor changes on the remote.    Generally, we only use the “-u” portion of the git push command at this point in the process, though there could be situations in the future this could be used.

# Cloning a Repository
You’ll have used one computer to connect the repository to the new project and have pushed that code to the remote repository (Github).    Now you need to put this on other computers so other coders/navigators can get some work done.

1. Open a web browser.

2. In the website address/URL textbox, enter https://github.com/

3. If you aren’t logged in, log in
    1. Click on the “Sign in” link.   At the time of this writing, it was in the upper right corner.

    **NOTE:** if you have the browser window smaller, it’s in the 3-lines menu (also known as a hamburger menu) in the upper right hand corner.   In this case, click on the hamburger menu and press the “Sign in” button.

    2. Enter the username.

    3. Enter the password.

    4. Press the Sign in button

4. The repository should be on the left side of the Home page.   If not, then you’ll have to navigate there
    1. Click on one of the repositories in the left side of the Home page.

    2. Click on pcrobotics2 link at the top of the page just before the repository name you did click.

    3. You can either scroll and page to find the new repository if it’s not at the top or use the search bar.

    4. Once you find the repository in the repository list, click the repository name link.

    5. You should see a green “Code” button near the top, press the “Code” button.

    6. As of right now, we’re using the HTTPS link, but we may switch to SSH at some point.    There is a little 2 box icon to the right of the displayed link.   Press that icon to copy the URL.

    **NOTE:** You can also highlight the URL and press Ctrl-C or right-click and select Copy.

5. Open up VSCode

6. In the menu bar at the top, click on “Terminal” and then click on “New Terminal”

7. In the terminal, change directories to the “Robotics Projects” directory.   It should be something like this:

	`cd “C:\Users\pcrob\Desktop\Robotics Projects”`

	OR

	`cd “C:\Users\pcrobotics\Robotics Projects”`

8. Once in the desired directory, you’ll then clone the repository

	`git clone <Github URL>`

	Example:
        `git clone https://github.com/pcrobotics/Team3291_Crescendo_2024.git`

9. A modification to the last step if you want the directory name to be different from the repository name.   The command in step 8 gets an additional parameter.   It looks like this:

`git clone https://github.com/pcrobotics/Team3291_Crescendo_2024.git 2024_Crescendo`

The 2024_Crescendo value is the new directory name instead of Team3291_Crescendo_2024.    This can be useful if you want to clone the same repository multiple times.

## Explanation of Commands
### git clone
This command makes a copy of the remote repository as defined by the Github URL to the directory you are currently in, unless otherwise specified by an additional parameter specifying directory and/or directory name change.

# Code Changes: Add, Commit, and Push
For beginners, I’ve been having them use the git functionality located in VSCode.   Add a commit message, press the “Commit” button, when prompted to stage all changes say “Yes”, and then press the Sync button.

The following has more fine tuned controls than using the functionality described above.

1. Run a status check to see what files have changed.

	`git status`

2. Identify which files and/or directories you want to add (or stage).

3. Add the files and/or directories you want to add.   Most of the time you’ll be adding all your changes unless some aren’t ready yet.   In the case of all files, use:

	`git add .`

	Examples:
	// Adds all files in the main directory and subdirectories
	`git add src/main`

	// Adds only the RobotContainer.java file
	`git add src/main/robot/RobotContainer.java`

	// Adds all files in the robot directory that start with Robot
	`git add src/main/robot/Robot*`

	// Adds RobotContainer.java and Robot.java only
	`git add src/main/robot/RobotContainer.java src/main/robot/Robot.java`


4. Then commit your staged changes using the following:

`git commit -m “Meaningful message summarizing the changes and initials of who made the change”`

The “-m” lets the commit command know there is going to be a comment associated with the commit.

5. Once the changes are committed, let’s pull any updates from main to make sure there are no merge conflicts.

`git remote update`

This command pulls from the upstream remote usually defined as “origin”.   

6. Now let’s pull the changes from the upstream remote.

	`git pull`

This command will pull from the upstream branch if it’s defined.    We’ll cover creating a branch and setting the upstream branch in another section, but in the case you know there are changes on main and they aren’t pulling, odds are the upstream branch isn’t set properly.    You can call the command like this to let the pull know which remote and branch to pull

	`git pull origin main`

7. There are a few ways to handle merge conflicts.    You can use the Merge Editor in VSCode or you can do it in the terminal.    If you communicate with your team what code you are changing, merge conflicts shouldn’t happen too often.   I’m not sure the best way to show how to handle merge conflicts without a video or when it happens.

8. Once the code has your changes and any current changes from main, you can push them to the remote repository.

	`git push origin main`

	Usually, the branch is “main”

9. You have added your changes, committed them, made sure the branch was clean and pushed to the remote repository.

## Explanation of Commands
### git status
This command shows which files are new, changed, and are staged.

### git add
This command stages the changes you want to stage.   A staged change is the only change that can be committed.    You can have a file as a staged change and as an unstaged change.   This means you’ve staged some changes to the file, but not all changes to the file.   

### git commit
This command merges the changes into top or the HEAD of the current branch. 

### git remote update
This command checks the upstream tracking branch to see if there are any changes from other developers.   Those changes are ones that were merged into the upstream branch by other developers, usually part of a pull request and a code review.

### git pull
This command pulls the changes identified by git remote update into the current branch.

### git push
This command pushes the HEAD changes of the current branch to the remote repository.

# Creating a New Branch
It’s a good idea for teammates to have different branches for their changes, though they should always pull current changes from the upstream branch, usually, main.

1) Create a new branch that tracks origin/main:

`git checkout -b <branchname> origin/main`

The “-b” tells the checkout command create a branch with the name <branchname> and track changes in origin/main

2. If you forget the origin/main you can set it after the fact by doing the following:

`git branch -u origin/main`

The “-u” tells the current branch to track the upstream remote/branch origin/main.

## Explanation of the Commands
### git checkout
This command can checkout a new branch as described in this section or checkout an existing branch.   This means to put the current directory at the HEAD of the branch with the last committed code on the branch.

### git branch
This command can do a lot of things.   On its own, it can list branches on the local machine.   In the cause used in this section it is used to set the upstream branch to track changes, usually, from a trunk.
Branch Changes: Add, Commit, and Push
The steps are the same as [Code Changes: Add, Commit, and Push](https://docs.google.com/document/d/1NknKiNDMS3GMmjzzD10ITRtIjw3XfCuyRexv726EbK4/edit#heading=h.b7na09n7tjwe) except in step 8, change main to the branch name.

# Pull Requests
This is something new that I think we should implement when coders/navigators get to a certain level of experience and knowledge.

Once you push a branch to Github, you can create a Pull Request from that branch in Github.   A pull request allows for code review before merging the changes from a branch into the main trunk (main branch).

1. Open a web browser.

2. In the website address/URL textbox, type https://github.com/

3. If you don’t see a yellow/orange box with your branch name with a green button that says “Pull Request” when you open the repository, you’ll have to do some additional steps. 
    1. Click on the Branches tab.

    2. Find the branch you want to create a pull request for.

    3. At the end of the branch line is 3 dots “...”.   Click this and select “New pull request”

4. If you see the yellow/orange box, and ready for a code review then press the “Pull Request” button.

5. Add any additional information about the branch in the “Add a description” textbox.   

6. If we have separate Github accounts for coders/navigators, then you can click the little gear icon near the “Reviewers” section, search for their usernames.   Click their Github username to select them as a reviewer.

7. If we don’t have separate accounts or you’ve selected reviewers, then press the “Create pull request” button under the “Add a description” textbox

# Update Current Branch with Updates from Main
This process assumes that the branch you want to update is set for upstream tracking of the main branch.   If not, I suggest setting that tracking up following these steps: [Does the Branch Have Upstream Tracking?](https://docs.google.com/document/d/1NknKiNDMS3GMmjzzD10ITRtIjw3XfCuyRexv726EbK4/edit#heading=h.iivpi49nw92x) The following is the cleanest way to do this:

1. Stage your files.

	`git add .`

2. Commit your files with a meaningful message.

	`git commit -m “Meaningful message about changes”`

3. Checkout the main branch.

	`git checkout main`

4. Retrieve updates or changes from the remote repository.

	`git remote update`

5. While the last command shows the updates, those haven’t been pulled from the remote to the local version of main.   This means we need to pull them.

	`git pull`

	OR

	`git pull origin main`

6. Once you have your local main updated, we need to switch back to your branch.

	`git checkout <branchname>`

7. Once we’re back on the branch, we need to pull the changes from main into our branch.   

	`git pull`

	OR 

	`git pull origin main`

8. The git pull should pull in file changes.   You should see the files pulling in with the command.

9. You have successfully updated your branch.

## Explanation of Commands
### git add
This command stages the changes you want to stage.   A staged change is the only change that can be committed.    You can have a file as a staged change and as an unstaged change.   This means you’ve staged some changes to the file, but not all changes to the file.   

### git commit
This command merges the changes into top or the HEAD of the current branch.

### git checkout
This command can checkout a new branch as described in this section or checkout an existing branch.   This means to put the current directory at the HEAD of the branch with the last committed code on the branch.

### git remote update
This command checks the upstream tracking branch to see if there are any changes from other developers.   Those changes are ones that were merged into the upstream branch by other developers, usually part of a pull request and a code review.

### git pull
This command pulls the changes identified by git remote update into the current branch.

# Merging Branches
Sometimes we want to merge one branch into another.    First we have to make sure we have current changes for both branches.   This could be a way to check if your changes work with another developer’s code.   Or we create a testing branch of changes as a way to test changes before merging to the main branch.

1. Checkout the merge from branch.

	`git checkout <frombranch>`

2. Make sure the branch has the latest code.

	`git remote update`

3. Pull the latest code.

	`git pull`

4. Stage and commit any local changes you want to merge.

```
	git add .
	git commit -m “Merging to test items”
```

5. Check out the merge to branch.

	`git checkout <tobranch>`

6. Make sure that branch has the latest code.

	`git remote update`

7. Pull the latest code.

	`git pull`

8. Merge the from branch into the to branch

	`git merge <frombranch> <tobranch>`

9. Push the merged branch out to Github.

	`git push origin <tobranch>`

## Explanation of Commands
### git checkout
This command can checkout a new branch as described in this section or checkout an existing branch.   This means to put the current directory at the HEAD of the branch with the last committed code on the branch.

### git remote update
This command checks the upstream tracking branch to see if there are any changes from other developers.   Those changes are ones that were merged into the upstream branch by other developers, usually part of a pull request and a code review.

### git pull
This command pulls the changes identified by git remote update into the current branch.

### git add
This command stages the changes you want to stage.   A staged change is the only change that can be committed.    You can have a file as a staged change and as an unstaged change.   This means you’ve staged some changes to the file, but not all changes to the file.   

### git commit
This command merges the changes into top or the HEAD of the current branch.

### git merge
This command takes the first mentioned branch and merges it into the second mentioned branch.   You can do this without the second branch and it merges first mentioned branch and merges it into the current branch, but using a from and to branch 

### git push
This command pushes the HEAD changes of the current branch to the remote repository.

# Does the Branch have an Upstream Branch?
Having an upstream branch to track allows you to pull others changes from a shared remote branch like “main.”   Sometimes we forget to add upstream tracking when creating a new branch.   Using `“git checkout -b <branchname>`” will create a local branch without an upstream branch.   Previously we would create a new branch like so: `“git checkout -b <branchname> origin/main`” which creates a local branch with upstream tracking of the “main” branch on the remote “origin”.

If you’re having trouble pushing it could be that the upstream tracking wasn’t set up.   To check and fix this, you can do the following:

1. Check if your branch has an upstream branch

	`git branch -vv`

2. In the line that displays your branch, if it has [origin/main] or some other branch in between the brackets, then your branch is set with upstream tracking.

3. If the line doesn’t have the brackets, then your branch wasn’t setup for upstream tracking.   To fix this do the following:

	`git branch -u origin/main`

4. To confirm that upstream tracking has been setup for your branch repeat the following command:

	`git branch -vv`

5. Check that your branch is now tracking an upstream branch by confirming the branch in the brackets “[origin/main]”

6. At this point, you’ll want to pull any changes by doing the following:
```
	git remote update
	git pull
```
7. Handle any merge conflicts.

## Explanation of Commands
### git branch
We use this command in a couple of different ways.

“-vv” option: This displays information about local branches.   You can list local branches without this by “git branch”, but each “v” gives additional information.   I believe you can go up to 4 v’s.

“-u” option: This tells git to set up an upstream tracking to track the remote and branch specified.   “origin” being the remote and “main” being the branch.

### git remote update
This command checks the upstream tracking branch to see if there are any changes from other developers.   Those changes are ones that were merged into the upstream branch by other developers, usually part of a pull request and a code review.

### git pull
This command pulls the changes identified by git remote update into the current branch.


# Previous Commit and Reset HEAD
Sometimes we make changes to the “main” branch we don’t want.   In these cases, we might decide it’s better to use this as the base of the “main”.

1. We’ve made the decision that current code isn’t working and we need to go back to a point in time it was working.  First, we need to find the commit hash value we want to go back to.

	`git log`

2. Scrolling through the git history, finding the commit you want to return to.  Highlight and copy it.

3. Let’s checkout this commit.

	`git checkout <commit-Hash>`

4. This puts you in a “detached HEAD” state.   This means you have temporarily moved the HEAD of the branch.

5. Either you know this is what you want “main” to continue from or you want to make some changes first.   Either way, you decide you are moving forward with this point in time as the new main.

6. Let’s create a new branch.   Usually, we set the upstream branch to “origin/main”, but in this case we’re replacing the “main” branch.   We do this as follows:

	`git branch -b <branchname>`

7. Let’s make sure we’re on the new branch.

	`git status`

8. You should see you are on the new <branchname>.   If not, then we’ll have to check it out.
	
	`git checkout <branchname>`

9. Now we are going to merge our branch into main, forcing our changes into it.

	`git merge -s ours main`

**NOTE: **if you get an error saying “refusing to merge unrelated histories” change the merge to:

	`git merge –-allow-unrelated-histories -s ours main`

10. Next we’re going to checkout “main”.

	`git checkout main`

11. We’ll merge our branch into “main”

	`git merge <branchname>`

12. Now let’s push our new main to Github.

	`git push –-force origin main`

13. The “main” branch should now be set to the point in time we chose.

## Explanation of Commands
### git log
This command shows you the history of commits along with the comments associated with those commits.   These are your moments in time.

### git checkout
This command can checkout a new branch as described in this section or checkout an existing branch.   This means to put the current directory at the HEAD of the branch with the last committed code on the branch.

### git branch
This command can be used in a lot of ways.

“-b” option: This option with the value immediately following it being the name of the branch, creates the branch and checks it out.
### git status
This command shows which files are new, changed, and are staged.

### git merge
This command takes the first mentioned branch and merges it into the second mentioned branch.   You can do this without the second branch and it merges first mentioned branch and merges it into the current branch, but using a from and to branch 
### git push
This command pushes the HEAD changes of the current branch to the remote repository.


# Stashing Uncommitted Changes
A quick way to clear the current directory of changes (non-new unstaged file changes), but still save them is a command called “git stash”.    We’ll talk about a couple scenarios.

## Stashing Changes
To stash changes you just do:

`git stash`

If you do “git status” after this you’ll see your unstaged changes are no longer there unless they were new files then those will still be there.   These new files could still cause problems in the code unless they are unused by current code logic.
## Displaying Stashed Changes
You can list stash points using:

`git stash list`

This will list all stash points in the order they were pushed onto the stack.
## Restoring Stashed Changes
Check the stash list to make sure the top one is the one you want to restore using this command:

`git stash pop`

If you want to restore a different point, you’ll need to find which one you want and use:

`git stash apply stash@{n} `

Where “n” is the number from git stash list you want to restore.