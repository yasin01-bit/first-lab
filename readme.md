
# Git to GitHub: my first commits

## One-time setup (once per new project)

First, create an empty repository on GitHub (no README). Then:

```bash
mkdir git-lab          # create the project directory
cd git-lab             # move into it
git init               # turn it into a Git repository
git branch -M main     # name the branch "main"
git remote add origin https://github.com/yasin01-bit/first-lab.git   # link to GitHub
```

First push only (after creating a file):

```bash
git add readme.md
git commit -m "Add readme"
git push -u origin main
```

`git init` is not needed again for this project.

## Everyday workflow: add a new file

```bash
pwd                             # check I'm in the right directory
touch second.test               # create an empty file
ls                              # confirm it exists
git add second.test             # stage it
git status                      # check what's staged
git commit -m "Add second.test" # save it to local history
git push                        # upload to GitHub
```

## What the output means

- **Changes to be committed:** the file is staged but not yet committed.
- **Untracked files:** Git sees the file, but it hasn't been added yet.
- **main -> main:** my local `main` branch was pushed to `main` on GitHub.

## Flow

Create file → `git add` → `git commit` → `git push`
