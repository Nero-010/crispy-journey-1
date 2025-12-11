# Push files on remote repo i.e.
### Make it run: 

``` git push -u origin main```

### Sanity checks:

``` git ls-remote --heads origin```

This tells Git:

*Hey, show me all the branches that exist on the remote called origin — but ONLY the branch heads (not tags, not other refs).*

* Set your correct repo if in clash, otherwise ignore this command:

```git remote set-url origin https://github.com/Sanju-PhD/Pytorch-Unet.git```
## Commands:
* To see where is git living or to list out all the folder initiated by git
```sudo find / -name ".git" -type d```

## To push files from local repo to remote when conflicted 
* To check status and confirm which repo we are currently looking:

```git status```

```git remote -v```

* To add file and commit, also make sure to check branch you are currently on:

```git branch```

```git add unet/unet_model.py```

```git commit -m "Updated unet model file"```

* To rename branch name:
```git branch -m master main```

* There could be some data nor fetched from the remote repo, this would create tantrums, so better fetch first, then push.

```git fetch origin```

```git branch --set-upstream-to=origin/main  # To tell this is the final name you are going with for your branch```

```git pull origin main --allow-unrelated-histories```

```git pull origin main --allow-unrelated-histories --no-rebase```

```git push -u origin main```

