# Program 3: Stashing Changes

**Aim:** Stash changes, switch branches, and apply the stashed changes.

```bash
git stash save "Your stash message"
git checkout your-desired-branch
git stash apply
```

Optional commands shown in the document:

```bash
git stash apply stash@{1}
git stash drop
git stash drop stash@{1}
git stash pop
```
