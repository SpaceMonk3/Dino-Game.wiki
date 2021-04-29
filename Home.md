
## What is Git?

Git is a system for source control, with "source" meaning code. It is designed to allow multiple developers to collaborate on a single project at the same time.

However, unlike other collaborative tools such as Google Docs, git maintains that each developer works on their own local copy of the project. Each developer must manually submit their changes by uploading them to a server, so the other developers can manually download those changes. This may sound like a downside (as you can't see your fellow developers' contributions in real time) but this allows for each individual state of the project to be stored so if a developer makes a change that breaks the build, it can be easily reverted.

Git is not just for collaborative projects; a single developer can use it track the changes of their project and potentially revert any changes they make, lest they blow something up.

Developers use git by typing commands on the command line such as "git push", "git pull", "git commit", etc. There exists GUI applications such as Visual Studio and Github Desktop which serve as alternatives to using git on the command line. Even though we will be using Visual Studio for Unity, you are on your own if you want to take advantage of its git integration.

## Downloading Git

**Ubuntu/Debian Linux:**     
If you are cool enough to be using Linux, you probably already have git installed. If not...     
Run `sudo apt install git-all` on the bash terminal.

**MacOS:**     
Run `git --version` on the XCode command line, and if it is not installed, you will be prompted to install it.

**Windows:**     
Go to [the official git website](https://git-scm.com/downloads) and download the installer for Windows. It is recommended to go with the default options for the most part, although you should probably change the default text editor to Notepad or Notepad++  if you don't know how to use Vim.

## Getting started

If you are a Linux/MacOS user, the git command line tools are usable from either your bash terminal or your XCode terminal. On Windows, assuming you installed using the default options, you use git commands with the **git bash terminal**. You might have a shortcut to it on your desktop or in your start menu which you can use to launch it; if not, you can find the .exe in Program Files (assuming that's where you installed it to). 

Your terminal should look like this:     
<img src="uploads/eac528e65bd2c486fe8ef374f59a0f7e/Terminal.png" align="left" height="300" > <br clear="all" />

If you have used a command line before, you should have no problems at all using the terminal. If not...

## Navigation

Whenever you open up the terminal, you'll need to navigate to wherever your git project is. Let's say that you haven't installed the Unity project yet, and you want to install it inside `D:/Code/GitTest/`. You will have to navigate there.

Type `cd /d/code/gittest` and then hit `Enter`

You'll notice that your current working directory is displayed in the terminal now.     
<img src="uploads/578a8f0fd3cdfa167a6741710fd914c4/Terminal2.PNG" align="left" height="300" > <br clear="all" />

The command `cd` means "change directory" and is used to change where the terminal's commands will be applied. When I typed `cd /d/code/gittest`, it was the equivalent of opening File Explorer and navigating to the folder in `D:/Code/Gittest`.

What files are in this folder? You can see with `ls` or `dir`

<img src="uploads/acd2a311c0256cc1c77e8f6efdd481c5/Terminal3.PNG" align="left" height="300" > <br clear="all" />

As you can see, it printed out two items, being a folder and a file. When using ls, the terminal marks folders as blue, so use `ls` instead of `dir`. Might be a hard habit to break for Windows users, but you'll get used to it.

If we wanted to go inside `someFolder`, we would type `cd someFolder`. If we wanted to then step out of `someFolder` to go back into `GitTest` we would type `cd ..` ; the two dots signify stepping into the outer directory because a single dot specifies the current directory. This is why using `cd .` will not change the directory at all.

## SSH

In our current directory we want to install the Unity project using a git command; but first, we need to set up something called an **ssh key pair**. This is for security reasons, to prevent random people from downloading our game and making changes to it.

Generate an ssh key pair using `ssh-keygen -t ed25519`. Specify a path for your key and give it a name; **it is very important that you use the default path so the terminal can remember where it is**. Press the `Enter` key twice when asked for a passphrase; **this is also very important so you don't have to type in a password every time you want to make a change to the Unity project**. 

<img src="uploads/0fd4a6f594864c587c894aeac3d8a616/Terminal5.PNG" align="left" height="200" > <br clear="all" />

Instead of naming the key like I did, you can alternatively hit `Enter` when prompted for a directory + name to go with the default. If you plan on having multiple key-pairs on your system you should give them different names.

Now that you have your key pair, you must now log into `https:://git.gmu.edu`, click on your profile icon on the top right, click Settings, and then click on SSH Keys on the left side of the screen. Follow the instructions on the page and hit `Add key`.

## Git Commands

We can finally now download the Unity project. Double check you are in the directory where you want to install the project, and type `git clone git@git.gmu.edu:gadig/magic-cardboard.git`. For this tutorial I cloned a different project but the principle still holds. You will then have to `cd` into the folder.

<img src="uploads/2d4f0e8345c58a5f9c0dfe457b39f89f/Terminal6.PNG" align="left" height="300" > <br clear="all" />

You'll notice that, once inside the project's directory, it lists "master" next to the name. This is telling us what "branch" we are working on.

**You will not be working on the master branch, but instead in your own branch.** The "master" branch is the project, as it exists on the server, which the officers manage and have access to. You will be working on your own branch which will have a different name, and any changes you make will be uploaded to a separate place on the server. The officers will take the changes you made and incorporate them into the master branch manually; after the officers make updates to the master branch, you will download the new changes, create a new branch, upload your changes to that branch, and the cycle will repeat itself until the game is finished.

### Pulling

Here we will some commands for pulling data from the server and then checking our local project's status.

<img src="uploads/9b46b5b6a33d4d32d098afb4bdd35d11/Terminal7.PNG" align="left" height="300" > <br clear="all" />

*  `git fetch` : make my git terminal aware of the existence of all of the project's different branches
*  `git pull origin master` : pull updates from the master branch; **you'll use this often**
*  `git status` : tell me what's going on in my git project

### Staging

We need to create our own branch with `git checkout -b "MyBranch" This creates a new branch called "MyBranch" and then switches to it.

<img src="uploads/f45a57935292057d7bfa632024f433ac/Terminal8.PNG" align="left" height="300" > <br clear="all" />

If we want to switch to a branch that already exists, do `git checkout OtherBranchName`.

We are now safe to make any changes we like. I'll create a file called "someFile.txt", and type a few words in it. I'll then call `git status` to see what my branch looks like.

<img src="uploads/a97bbab219f380a4df0b67f296e68b80/Terminal9.PNG" align="left" height="300" > <br clear="all" />

According to the terminal, there's a new file which git is not tracking. If I were to go ahead and send my changes to the server right now, `someFile.txt` wouldn't be uploaded because it isn't tracked. So let's make the branch track it by typing `git add someFile.txt`.

<img src="uploads/33bf94999efef208772704b8304d310a/Terminal10.PNG" align="left" height="300" > <br clear="all" />

`git status` now tells us that it has been "staged." Alternatively, I could have typed `git add *` and this would have added every file that wasn't staged yet; this is what you will do for the Unity project.

### Committing

Now that we have "staged" our changes, we must save them locally as a checkpoint called a "commit". By doing this, at any point onwards we can come back to this checkpoint and restore the project to exactly how it looks now. In addition, we will be able to upload this checkpoint to the server after creating it. Use `git commit -m "This is a summary of my changes"` to commit.

<img src="uploads/57940c48cbb33fabc428496a8702c1c5/Terminal11.PNG" align="left" height="300" > <br clear="all" />

### Pushing

Finally, we can upload our changes to the special place for our branch on the server. This is done with the command `git push`

<img src="uploads/450c21f936cc36a8b8b81d9fe47c5bd4/Terminal12.PNG" align="left" height="400" > <br clear="all" />

If this is the first time you're pushing to your branch, then it will fail and give you a helpful error message. "The current branch MyBranch has no upstream branch" means that your branch exists on your computer but the server has no idea that it exists. So, calling "git push --set-upstream origin MyBranch" creates the spot on the server for you to upload your changes, and where everyone else downloads them from.

### The cycle

Now that you've pushed your changes, the officers will incorporate them into the master branch, and probably at the next meeting you'll have to pull using `git pull origin master`.

### Merging

You should not have to worry about merging branches or resolving merge conflicts. If you pull from master and the terminal tells you that there is a merge conflict, ask the programming director for directions on what to do. Chances are, you'll have to commit whatever changes you have to your current branch, and then switch to a new branch and try pulling again, and let the master branch overwrite whatever you have in the current branch.