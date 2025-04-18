Our repository's total size had reached ~150 MB! We used the [git-filter-repo](https://github.com/newren/git-filter-repo) tool to remove some files from the history and the size is now ~30 MB. For more info on why you need to update your forks and clones even though the repository's current state didn't change, see [#217](https://github.com/CEMeNT-PSAAP/MCDC/issues/217). 

### MC/DC rebase instructions
Just to be as explicit as I can, when I say **remote repository** or **remote branch**, I’m referring to what exists on GitHub in the `CEMeNT-PSAAP/MCDC` repository. 
When I say **remote fork**, I’m referring to what exists on GitHub in your `<user>/MCDC` fork.
When I say **local repository** or **local branch**, I’m referring to what exists locally on your computer. 

I’m going to try to keep this as short/useable as possible, so I’m gonna do my best to stick to commands and leave out explanations. 
If you’re curious about what exactly we’re doing, [I keep my git notes here](https://github.com/clemekay/personal-docs/blob/main/git-dictionary.md).

Our starting point is that the remote `CEMeNT-PSAAP/MCDC` repository has undergone a git-filter and that your remote fork appears to be many commits behind and ahead-of `CEMeNT-PSAAP/MCDC` . 


## 1. Getting Started

If you want, before doing any of this, you can make a local backup of your local repository, which will also preserve all git information:
```
cp -r MCDC/ MCDC-backup
```

From here, I’ll assume that you’re working from the command line in your local MCDC repository. 
FYI, my github username is `clemekay`, so anywhere you see that in a screenshot, it should be replaced with your `<user>`.
I tested all of this with my example repository called `mcdc-filter-clone`, so any screenshot that says `mcdc-filter-clone` just assume it should say `MCDC` for you :)


## 2. Check remotes

In your local MCDC repository, `git remote -v` should return the following:

<p align="center">
  <img src="https://github.com/user-attachments/assets/8d79ead3-fea8-42fc-aed5-49258c63572f" alt="git remote -v" width="600"/>
</p>

where your remote fork is called `origin` and the CEMeNT-PSAAP repository is called `upstream`. 
It’s alright if you’re also tracking other remotes. 
If you already have these remotes under a different name and would like to re-name them,
```
git remote rename <old> <new>
```

If you don’t have the upstream remote, add it:
```
git remote add upstream git@github.com:CEMeNT-PSAAP/MCDC.git
```



## 3. Fetch upstream

Don’t worry, this doesn’t do anything to any of your local files.
```
git fetch upstream
```



## 4. Rebasing

What you’ll need to do for a branch depends on whether any additional commits exist in your local repository.
In all of the following, replace `<branch>` with the branch’s name.

# Branch has no changes

In this simple scenario, you have not made any local changes to a branch that’s in the remote `CEMeNT-PSAAP/MCDC` repository. 
So, you’re essentially just updating your remote fork to match the remote repository.
```
git checkout <branch>
git push -f origin upstream/<branch>:<branch>
```
I did it with the `main` branch:

<p align="center">
  <img src="https://github.com/user-attachments/assets/27d71099-b85b-4d1c-aca5-8ca28c547d86" alt="main branch" width="600"/>
</p>


On GitHub, `<branch>` in your remote fork should appear up to date with `CEMeNT-PSAAP/MCDC:<branch>`.

Now that you’ve updated your remote fork, all that’s left is to update your local branch. 
Right now, `git status` should show something like this:

<p align="center">
  <img src="https://github.com/user-attachments/assets/5e00607b-e971-4323-8a0b-1519a4228d3d" alt="git status" width="600"/>
</p>

To update your local branch, all that’s needed is:
```
git pull --rebase
```
Now, `git log` should show that `upstream/<branch>`, `<origin/branch>`, and `origin/HEAD` are all at the same place as `HEAD`!

<p align="center">
  <img src="https://github.com/user-attachments/assets/1e48b057-dde4-4123-ac60-0cba7f1f9c1d" alt="git status" width="600"/>
</p>

# You’ve made commits

The remote `CEMeNT-PSAAP/MCDC` repository has three branches: `dev`, `main`, and `harmonize-integration`. 
We’ll call your branch with additional commits `<your-branch>`. 
This all applies whether `<your-branch>` is one of the three that exists in the remote repository or it just exists in your fork. 

If you have local work that is un-committed, it’s safest to commit it now. 
If you have local commits that have not been pushed to your remote fork, these instructions will be easier to follow if you push them. 
Also, these instructions end with pushing up to your remote fork.

In this scenario, your fork has some commits that haven’t been merged into the remote `CEMeNT-PSAAP/MCDC` repository.
You’ll need to know:
1. Which remote branch you share a history with (we’ll call that `<remote-branch>`)
2. How many **pull requests** back your last shared commit with `upstream/<remote-branch>` is (we’ll call this `R`)
3. How many commits you’ve made since then (we’ll call this `Y`)

I think the easiest way figure out `R` and `Y` is to compare the branch histories on GitHub between the remote repository and your remote fork.

In the example below, my fork has a branch called `additional-branch` that was branched off of `dev`. 
We compare histories to see the last shared commit between `upstream/dev` (left, below) and `origin/additional-branch` (right, below) is “Merge pull request #271 from alexandermote/dev”. 
Since then, `upstream/dev` has merged in **1 pull request (`R`=1)** and `origin/additional-branch` has had **3 commits (`Y`=3)**. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/88384a8d-7bb1-43c2-9bbc-cd103484652e" alt="upstream/dev" width="500"/>
&nbsp; &nbsp; &nbsp; &nbsp;
  <img src="https://github.com/user-attachments/assets/bc554a4d-6fb5-46da-ab62-ced10471b604" alt="origin/additional-branch" width="500"/>
</p>


Sweet, that’s all the info we need. Back on the command line —
To make sure you got `R` correct:
```
git log upstream/<remote-branch>~R
```
<p align="center">
  <img src="https://github.com/user-attachments/assets/eefc7b36-4f82-4995-b198-77fa83f6c9c6" alt="git status" width="600"/>
</p>

The top of the log matches what we expect, “Merge pull request #271 from alexandermote/dev”. 

**DO NOT CONTINUE IF THE TOP OF THE LOG DOES NOT MATCH YOUR LAST SHARED COMMIT. YOU HAVE TO HAVE `R` CORRECT FOR THIS TO WORK.***

Okay great, you got `R` :) Make sure you’re on `<your-branch>`
```
git checkout <your-branch>
```
then rebase, replacing `R` and `Y` with whatever those numbers are for you. Keep the squiggles though.
```
git rebase HEAD~Y --onto upstream/<remote-branch>~R
```
You shouldn’t have any conflicts. 
If you did, `git rebase --abort` and make sure you got the command correct; if it happens again, shoot me a message.

Here’s what my example returned:
<p align="center">
  <img src="https://github.com/user-attachments/assets/4937e947-07b8-4df6-bc8c-2e7a5f9e2b57" alt="git status" width="600"/>
</p>

Now, just push up to your remote fork. **AGAIN, DO NOT DO THIS IF YOU DID NOT PASS THE `R` CHECK.**
```
git push -f
```
<p align="center">
  <img src="https://github.com/user-attachments/assets/226554ff-6657-4a97-aa2e-55c4a412a06c" alt="git status" width="600"/>
</p>





