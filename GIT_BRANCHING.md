# Git Branching and Merging

Run these commands in Git Bash from the project folder.

## 1. Start the repository

If Git is not initialized yet:

```bash
git init
git branch -M main
git add login.html product.html cart.html
git commit -m "Add starter application pages"
```

If the project is already a Git repository with a commit, skip this section.

## 2. Create and commit each feature branch

Make a change to the named HTML file on each branch before committing.

```bash
git switch -c feature/product
# Edit product.html
git add product.html
git commit -m "Add product page"

git switch main
git switch -c feature/cart
# Edit cart.html
git add cart.html
git commit -m "Add cart page"

git switch main
git switch -c feature/login
# Edit login.html
git add login.html
git commit -m "Add login page"
```

## 3. Merge the branches into one application

```bash
git switch main
git merge feature/product
git merge feature/cart
git merge feature/login
```

Check the result:

```bash
git status
git log --oneline --graph --all
```
