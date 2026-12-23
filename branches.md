# Git: feature branches and pull requests

## 1. Create a branch

```bash
git checkout -b feature/git   # create the branch and switch to it
git branch                    # list branches; * marks the current one
```

Why: to work on changes without touching `main`.

## 2. Commit a change (after editing readme.md)

```bash
git status                    # readme.md shows as modified
git add readme.md             # stage it (git add needs a file name)
git status                    # now under "Changes to be committed"
git commit -m "docs: Added my first commit test"   # save it on this branch
```

## 3. Push the branch

I switched to `main` first to see for myself that my change wasn't there locally. The commit only exists on `feature/git`. It reaches my local `main` later, after the pull request is merged and I run `git pull` (step 5).

```bash
git switch main               # check readme.md: my change isn't here locally yet
git switch feature/git        # switch back to my branch: the change returns
git push                      # fails the first time: no upstream branch
git push --set-upstream origin feature/git   # create it on GitHub and link it
```

After this, plain `git push` works on this branch.

## 4. Pull request (on GitHub)

1. Click **Compare & pull request**.
2. Check base is `main` and compare is `feature/git`.
3. Add a title and description, then click **Create pull request**.
4. Review **Files changed**.
5. Click **Merge pull request**, then **Confirm merge**.

Note: GitHub doesn't let you approve your own pull request, but you can merge it if the repo doesn't require approval.

## 5. Update my local main

```bash
git checkout main             # switch to main
git pull                      # download the merged change
```

## Flow

Branch → edit → `git add` → `git commit` → `git push` → pull request → merge → `git pull`