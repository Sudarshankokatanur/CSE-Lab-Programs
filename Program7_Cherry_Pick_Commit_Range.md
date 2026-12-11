# Program 7: Cherry-picking a Range of Commits

**Aim:** Cherry-pick a range of commits from `source-branch` to the current branch.

```bash
git cherry-pick <start-commit>^..<end-commit>
```

Example shown in the document:

```bash
git cherry-pick A^..B
```

To continue after resolving conflicts:

```bash
git cherry-pick --continue
```

To abort the operation:

```bash
git cherry-pick --abort
```
