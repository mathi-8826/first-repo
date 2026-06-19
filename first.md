**git init** - The git init command initializes a new Git repo (local repo)



**git Remote** - The git remote command manages connections to remote repos.



**git remote add origin <repository\_url>**



* add: Add a new remote connection.
* origin: Give a nickname for the remote repo's URL (origin is a common one).
* <repository\_url>: Placeholder for the remote repo's URL.



**Git Branch** - Let's now rename the branch to main. This will be the branch we push code to, and will be default branch



**git branch -M main**

**Git Workflow** - Now that we've connected our local \& remote repos, let's turning the project folder into the local repo.

The two main Git commands that we will use are **git add** and **git commit**.

**Git Add** - The git add command tells Git which changes you want to include in the next commit. Think of it like packing your suitcase before a trip – it's choosing what to bring.

Here are three variations...

1️⃣ Add one file

To add a single file to the staging area:

git add example.txt

Here, the command will only add the example.txt file.

🔡 Add all files

To add all the changed files to the staging area:

git add .

Here, any new file added or changed to the working directory will be included.

\*️⃣ Add all files with an extension

To only stage files with a specified extension:

git add \*.html

Here, the command will only add .html files.

**Git Commit** - Committing files are about saving a "snapshot" of the current code. 💾 Each commit captures a moment in time and includes a helpful message to explain what changed. This helps you track your progress and separate different actions in your code.

**git commit -m 'Your commit message here!'**

The lowercase -m flag means "message".

**Git Status** - The git status command is used to check the status of your files. It is a handy command that will show you which files are staged, unstaged, and untracked.

* Staged files are ready to be committed.
* Unstaged files are not yet ready to be committed.
* Untracked files are new files that Git has not seen before.

**Git Push** - Let's now use the command we'll use to finally "push" or publish our code!

1️⃣ First time

The very first time you push to a branch, the command usually looks like this:

**git push -u origin main**

The -u flag stands for "upstream". This links your local branch to the remote branch so that future push commands will automatically apply to this branch without needing to specify it each time. ✨

2️⃣ Every other time

Once that's set, any commits you push to this branch will just require:

**git push**
