# Git commands

## Go back "n" number of commits
```
HEAD~n
```

## Reset branch to specific number of commits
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