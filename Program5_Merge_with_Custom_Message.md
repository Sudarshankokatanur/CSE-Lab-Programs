# Program 5: Merge with a Custom Commit Message

**Aim:** Merge `feature-branch` into `master` while providing a custom commit message.

```bash
git merge feature-branch -m "Your custom commit message"
```

If conflicts occur, resolve them and continue the merge:

```bash
git merge --continue
```

The document also shows this alternative:

```bash
git merge feature-branch --no-ff -e
```
