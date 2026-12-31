# Support Assistant

A Next.js project created for Assignment 1.2.

## Assignment 1.2

### Git Security Check

**Command 1:**
```bash
git check-ignore .env.local
```

**Output:**
```text
.env.local
```

**Command 2:**
```bash
git status
```

**Output:**
```text
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md
        modified:   package-lock.json
        modified:   package.json

no changes added to commit (use "git add" and/or "git commit -a")
```

### Why should .env.local not be uploaded to GitHub?

The .env.local file contains secret API keys and sensitive credentials. If uploaded to GitHub, anyone could access and misuse these secrets. Therefore, it must be excluded from Git tracking using .gitignore.

### Security Note

The .env.local file is ignored by Git and should never be uploaded to the public GitHub repository.