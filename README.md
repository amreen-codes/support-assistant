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
## Assignment 1.3

### Chat Screen Testing

**1. Waiting State:**

While waiting for the API response, the screen displayed "Thinking..." and the Send button was disabled.

**2. Error Handling:**

When the API route returned HTTP 500, the screen displayed:

"Something went wrong. Please try again."

**3. Recovery Test:**

After restoring the API route, I sent a new message. The assistant successfully replied with the new message.

**4. Input Validation:**

Empty messages were not allowed to be sent.