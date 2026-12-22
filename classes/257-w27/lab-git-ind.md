---
layout: page
title: Git Lab
permalink: /classes/257-w27/lab-git
---

## Objectives
* Introduce you to git and GitHub (or re-introduce you if you've used it before).
* Practice the git workflow for using version control on software projects, in an individual repository
* Practice the git command line interface
* Work with both your local repository (via git) and your personal remote repository (on GitHub).

## Collaboration
You should work individually on this part, but feel free to work simultaneously with nearby classmates for moral support and help.

## Prerequisites
From the [Getting Started Lab](getting-started), you should already have:

* A GitHub account
* A local installation of git on your machine

## Step 1: Find the repo
Normally you would make your own new repository at this point, but we're going to keep all repository in a GitHub Organization that let's us keep them a bit more organized.

**Go to [257-W27 Organization repos](https://github.com/orgs/257-W27/repositories) and (if logged in), you should see your own repository there. If you click it, you'll see something like this:

![Empty git classroom repository](/classes/257-f23/git-lab-images/Image1.png)

(You won't have quite all that, just a README.md.)

## Step 2: README
You should always have a README file for a repository and GitHub let's you do some editing of files like this right in the browser. Click the pencil icon in the upper left corner of your README file to edit it in the web browser.

If the syntax doesn't look familiar to you, this is *markdown*, which is a quick way of adding rich text-like features to plain text. The "#" indicates a top-level heading; "normal" text is just typed. You can just type normal text and be just fine, but if you're interested in learning more, check out [this resource](https://www.markdownguide.org/basic-syntax/).

There is a lot of opinion out there on what should all be in a README, but at a minimum it should provide an overview of the contents and links to any relevant information such as documentation. You don't actually know what all is going to go into this repo yet, and that's okay. **Add the creation date and expand on the description that it is a test repository.**

**Scroll to the bottom to commit the file to the repository.** (Since this is our remote repository, we don't need to push the file this time.) Make sure you **add a commit message** to the log like I've done. This allows you to go back and read descriptions of what you've committed, rather than trying to deduce this later from the set of files you committed:

![Dialog box for adding a commit message](/classes/257-f23/git-lab-images/Step2-2.png)

## Step 3: Make a local version of your repository
For this next set of steps, you should open VSCodium and work through its Terminal.

We don't currently have a local version of our repository. To create one, we can clone the remote repository.

First, go to a terminal, and create a directory for this class `CS257`. This is where your local repository will live (and is a good place to keep all the other repositories you will use for this class). (Use your newly-acquired Unix skills to do so!)

Now we're ready to rock. Go to the GitHub page for the repository that you created. Click on the green "Code" button. You should see something that looks like this: 

![Code button selected and showing dropdown](/classes/257-f23/git-lab-images/Step3.png)

**Make sure you see https:// as the first part of the URL**. If you don't, click on "Use HTTPS" in the right hand corner of that box.

Copy the URL (pressing the clipboard icon next to the URL should do the trick). Then, in your terminal, type the following:

```bash
git clone [URL]
```

replacing `[URL]` with the URL that you copied and pasted from GitHub. For instance, past-me (who was doing a version of this lab with a different repository name) would do:

`git clone https://github.com/CS-257-S22/individual-deliverables-anyaevostinar.git`

List the contents of your current directory and make sure you see the name of your repo (for instance, current-me would see a directory named `git-lab-anyaevostinar`). Change into that directory. You should see `README.md` listed. If so, huzzah! You now have a local version of your repository.

## Step 4: Add files locally
Most of the work you'll do will be in your local repository. In other words, you'll create and edit files on your own computer. You'll then have to add and commit these to your local repository, and then make sure these edits are pushed to the remote repository, so that everything is in sync.

1. **Create a file for you repository, named `favorite_foods.txt`.** This is a plain text file, and should **list your three favorite foods**. Within VSCodium, you can make a new file with the "File" menu option or there is a new file shortcut above the list of all the files on the left side.

2. Satisfied with the list? **Make sure you've saved the file in your local repo directory.** (Do an `ls` in the terminal to make sure it's there. If you don't see it, go back to the text editor and do a "Save As", making sure you're saving it to the right directory.)

Now let's add it to our local repository. To do this, we need to *stage* the file and then *commit* the file. Staging tells git we intend to make this change to the local repository, and commit follows through with this intention and actually makes the change.

3. In the terminal (make sure you're still in your repo directory!):

```bash
git add favorite_foods.txt
git commit -m "Some favorite foods"
```

The part `-m "Some favorite foods"` writes the message "Some favorite foods" to the git log, similarly to what we did when we directly edited our `README.md` file on GitHub.

4. We've changed our local repository; now let's change the remote repository to reflect these changes by pushing our changes "upstream". In the terminal:


```bash
git push
```

5. Now if you go back to GitHub and refresh the page, you should see the changes you made locally.

You should see something in that middle box that says "4 commits", or something similar:

![Git repository screen with 4 commits circled](/classes/257-f23/git-lab-images/Step4.png)

If you click on what I've circled, you can see a history of what you've committed, including the log messages you typed.

You can also see this history locally by typing in your terminal:

```bash 
git log
```

## Step 5: Adding and modifying files
Anytime you add a new file OR make a change to an existing file, you need to stage the file using `git add`. If you want to add all of the files that have changed, you can type `git add *` (but I recommend you don't do that most of the time, since you might end up adding things that you didn't mean to add!).

Here are some things to try. After each one, make sure you add, commit, and push your changes as outlined above.

1. Modify your `favorite_foods.txt` file so that it lists a few more foods.
2. Add a text file named `favorite_hobbies.txt` that lists some of your favorite hobbies.
3. Add a text file named `least_favorite_foods.txt` listing a few of your least favorite foods.

## Step 6: Removing files but keeping them in the history
You've decided that you don't want that kind of negativity in your life right now, so you want to remove `least_favorite_foods.txt` so that you don't see it in your repository anymore. However, you do want to maintain its existence in the commit history. How do you do this?

Basically, you "reverse-stage" the file using `git rm`, and then commit and push as usual:

```bash 
git rm least_favorite_foods.txt
git commit -m "removed least favorite foods"
git push
```

You should no longer see it in your repository, although it will still be in the history.

## Step 7: Practicing merge conflicts on your own
One of the most annoying and frustrating aspects of working on a shared codebase is when two people make changes to the same file at the same time, and one commits and pushes before the other. How do you recover from this?

The fancy term for this scenario is a *merge conflict*, and it is quite common. There are some ways we can minimize the odds of a merge conflict occurring:

* Before you start working on your code, and before/after you commit/push changes, make sure you bring your local repository up to date. You can do this via either `git checkout` or `git fetch` in your repo directory.
* Try to have different people work on different branches, and merge the changes back in later.
* Communicate about who's working on what, to avoid duplicating efforts. This is probably the easiest and most overlooked way to avoid merge conflicts!

For this part, you are going to create your own merge conflict, so that you can learn how to resolve merge conflicts when the stakes are low and you don't have to coordinate with other people.

1. First, update your repository before you start making local changes. In your repo directory (in a terminal):

```bash
    git checkout
 ```

It should tell you that "Your branch is up to date with origin/main" which is a happy moment!

2. Now, go back to GitHub and click on one of the files in your repository. You're going to edit this on GitHub directly, by clicking on the pencil icon:

![Github file view with pencil icon circled](/classes/257-f23/git-lab-images/Step5.png)

Edit, add a commit message, and then commit like we did with the `README.md` file earlier.

3. Now, go back to your local copy of the repository, and **edit the same file.** Add and commit as you normally do. When you push, however, you'll get an error that looks something like this:

```bash 

! [rejected]        main -> main (fetch first)
    error: failed to push some refs to 'https://github.com/CS-257-S22/individual-deliverables-anyaevostinar.git'
    hint: Updates were rejected because the remote contains work that you do
    hint: not have locally. This is usually caused by another repository pushing
    hint: to the same ref. You may want to first integrate the remote changes
    hint: (e.g., 'git pull ...') before pushing again.
    hint: See the 'Note about fast-forwards' in 'git push --help' for details.

```

Stay calm! Git messages are actually pretty helpful, and it's telling you why your update was rejected. It even gives you a hint of what to do next! 

4. To fix this, you will need to first pull:

```bash
git pull
```

You will then likely get another error that looks like this:
```bash
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint: 
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint: 
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.
```

5. As that says you need to tell git how to handle the reconciliation that it needs to do. Again, the hints are pretty useful, and you can just do the first one. As it mentions, it's a good idea to have it be a global default so you don't have to do this again:

```bash
git config --global pull.rebase false
```

6. Now try pulling again and git will try to smoosh the changed files together, but it won't be able to do the merging automatically because it doesn't know which version of the changes you actually want to keep. This is a time when using VSCode is nice because it helps you with "merge conflicts" if you know what it's doing. 

5. Open the file that you changed in VSCode and you should see something like this:

![Merge conflict in VSCode](/classes/257-f23/git-lab-images/Step6.png)

Whether you are using VSCode or not, those funky "<<<<<<<<< HEAD" ">>>>>>>>>>>>>>>>" with a long alphanumeric string mean that git isn't sure which of these lines you want in this file. If you aren't using VSCode, you might have to just manually delete one or the other (or just get rid of two weird lines if you want to keep both), but VSCode gives you some nice buttons to speed up this process. 

6. You can click "Accept Current Change", "Accept Incoming Change", or "Accept Both Changes" and VSCode will fix the file for you.

7. Now you just need to save, add, commit, and push and everything will be fixed.

8. Git has a fun command to see the directed acyclic graph of commits, try it out with `git log --all --graph --decorate`.

## Done!
Make sure all of your lab files are committed and pushed to your GitHub repository.

You are done with the lab, so now is a great time to work on [ID0](id-0-python) and refreshing your Python skills more. You can also start on [Friday's prep](data-prep).