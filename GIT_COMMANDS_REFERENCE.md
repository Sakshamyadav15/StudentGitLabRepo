# Git Lab Commands Reference

## Task 7: Working with Remotes

### Step 1: Create GitHub Repository
1. Go to https://github.com and login
2. Click "+" icon → "New repository"
3. Repository name: StudentGitLabRepo
4. Keep it empty (no README, .gitignore, or license)
5. Click "Create repository"

### Step 2: Link Local Repository to Remote
```powershell
# Replace YOUR_USERNAME with your actual GitHub username
git remote add origin https://github.com/YOUR_USERNAME/StudentGitLabRepo.git

# Verify remote was added
git remote -v
```

### Step 3: Push Commits to Remote
```powershell
git push -u origin master
```

### Step 4: Simulate Fetching and Pulling
```powershell
# Fetch updates from remote
git fetch origin

# Pull updates from remote
git pull origin master
```

## Task 8: Tagging and Versioning

### Create Lightweight Tag
```powershell
git tag v1.0
```

### Create Annotated Tag
```powershell
git tag -a v2.0 -m "Release version 2.0"
```

### View All Tags
```powershell
git tag
```

### Push Tags to Remote
```powershell
git push origin --tags
```

### Delete Tag Locally
```powershell
git tag -d v1.0
```

### Delete Tag from Remote
```powershell
git push origin --delete v1.0
```

## Task 9: Aliases and Shortcuts

### Create Aliases
```powershell
git config --global alias.st status
git config --global alias.ci commit
git config --global alias.co checkout
```

### Verify Aliases
```powershell
git config --list | Select-String alias
```

### Test Aliases
```powershell
git st
git ci -m "test commit"
git co master
```
