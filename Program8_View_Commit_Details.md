# Program 8: Viewing Commit Details

**Aim:** View details of a specific commit, including author, date, and commit message.

```bash
git show <commit-id>
```

Example:

```bash
git show abc123
```

The document also gives this concise summary command:

```bash
git log -n 1 --pretty=format:"%h - %an, %ar : %s" <commit-id>
```
