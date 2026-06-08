# JobMateAI

## Git Setup

This repository uses Git for version control.

### Initial Git setup

1. Install Git for Windows from https://git-scm.com/download/win
2. During installation, choose:
   - `Git from the command line and also from 3rd-party software`
3. Restart PowerShell / VS Code after installing.

### Verify Git

In PowerShell, run:

```powershell
git --version
```

It should output a Git version like `git version 2.xx.x.windows.x`.

### Initialize repository

If the repository is not already initialized, run:

```powershell
git init
```

### Common Git commands

```powershell
git status
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <repo-url>
git push -u origin main
```

### Permanent PATH fix

If PowerShell cannot find `git`, add this folder to your Windows `PATH`:

- `C:\Program Files\Git\cmd`

Then restart PowerShell.
