# Pull on personal branch from the main

### 1. Ensure you are on your branch.
git checkout feature/my-branch

### 2. Update your local main branch
* git fetch origin main
* git checkout main
* git pull origin main

### 3. Come back to your branch.
git checkout feature/my-branch

### 4. Rebase your branch on the new main
git rebase origin/main

### 5. Push 
git push --force-with-lease origin feature/my-branch

### In summary :
* git checkout main
* git pull origin main
* git checkout feature/image-processing-api
* git rebase origin/main
### Resolve conflits -> git add ... ; git rebase --continue
git push --force-with-lease