# Program 2: Creating and Managing Branches

**Aim:** Create a branch named `feature-branch`, switch to `master`, and merge the feature branch into master.

```bash
git branch feature-branch
git checkout master
git merge feature-branch
```

Alternatively, create and switch to the branch in one command:

```bash
git checkout -b feature-branch
```

If conflicts occur, resolve them, then run:

```bash
git add .
git commit -m "Merge feature-branch into master"
```

Optional: delete the merged branch:

```bash
git branch -d feature-branch
```
