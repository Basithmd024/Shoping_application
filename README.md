# Shopping Application

A simple HTML application with login, product, and cart pages.

## Git branch and merge steps

Run these commands in Git Bash from the project folder.

### 1. Create the main branch and save the starting files

For a new local repository:

```bash
git init
git branch -M main
git add README.md login.html product.html cart.html
git commit -m "Add starting application pages"
```

If the repository is already initialized, skip `git init`. If the `main` branch already exists, skip `git branch -M main`.

### 2. Create and commit each feature branch

Make a change to the matching HTML file before committing each branch.

```bash
git switch -c feature/product
# Edit product.html
git add product.html
git commit -m "Update product page"

git switch main
git switch -c feature/cart
# Edit cart.html
git add cart.html
git commit -m "Update cart page"

git switch main
git switch -c feature/login
# Edit login.html
git add login.html
git commit -m "Update login page"
```

### 3. Merge the branches into one application

```bash
git switch main
git merge feature/product
git merge feature/cart
git merge feature/login
```

Check the branches and commits:

```bash
git status
git log --oneline --graph --all
```

### 4. Connect to GitHub (optional)

After creating an empty GitHub repository, add it as the remote and push the merged application:

```bash
git remote add origin https://github.com/Basithmd024/Shoping_application.git
git push -u origin main
```
