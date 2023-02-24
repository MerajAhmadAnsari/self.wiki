# Git commands

## Go back "n" number of commits
```
HEAD~n
```

## Reset branch to specific number of commits(do not remove local changes )
```
// reset branch to q number of commit backwards
git reset --soft HEAD~1
```

## Reset branch to specific number of commits(remove local changes also)
```
// reset branch to q number of commit backwards
git reset --hard HEAD~1
```

## Reset branch to specific commit id
```
git reset --hard <sha1-commit-id>
```

## After resetting, override already pushed changes of branch
```
// forcefully push your current head after resetting branch
git push origin HEAD --force
```

## Remove untracked files
* Check which file will be removed-
```
git clean -n
```

* Remove files only
```
git clean -f
```

* Remove directories 
```
git clean -fd
```

* Remove ignored and un-ignored files
```
git clean -f -x 
```

## Rename local branch( if local branch is already pushed to remote)
1.  checkout and rename by using following commands-
```
    git checkout <old branch name>
    git branch -m <new branch name>
```
2. Push the <new branch name> local branch and reset the upstream branch:
```
    git push origin -u <new branch name>
```
3. Delete the <old branch name> remote branch:
```
    git push origin --delete <old branch name>
```

### Show git commit log with code change
```
git show --pretty=raw
```

### Show git commit log with decoration
```
git log --graph --decorate
```

### Delete local branch
```
git branch -D <branch name> 
```

### Delete remote branch
```
git push origin --delete <branch name> 
```

### Show all files in any commit
```
git show --pretty="" --name-only <commit hash>
```