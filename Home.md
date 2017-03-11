If you have any ideas, create an issue or pull request.  Thanks.

# WTF why?

It is good practice to start your `git` repository empty.  This way, all commits have a parent, and all branches have a common parent.  This way it is easy to move things between branches and so on.

Quite often you have more than one single thing in a repository.  Like here on GitHub, you have a `gh-pages` branch in parallel to your source code branch.  This works well, however the output of some tools (like `git log --graph --oneline --decorate --all`) looks quite confusing when you have more than one branch with no parent.

This repository tries to give you several variants of the "empty" repository to start with.  Just choose the right `$VARIANT` and then follow something like following recipe:

```
git init newrepo
cd newrepo
git fetch https://github.com/hilbix/empty.git $VARIANT
git reset FETCH_HEAD
git commit --amend --reset-author --allow-empty --reuse-message=HEAD
git branch empty
```

- Please note that the `commit --amend` fails if `VARIANT` is `` (not given), `master` or `gitignore`, because an empty message is not supported there.  You will see `Aborting commit due to empty commit message.` instead.  This is not a bug on this repository.

Empties:

- `master`: Date 0.  Empty author.  Empty committer.  Empty message.  Empty tree.
- `empty`: Message "empty"
- `root`: Message "root"
- `rc`: Message "root commit"
- `er`: Message "empty root"
- `erc`: Message "empty root commit"

Not so empty:

- `gitignore`: Empty `.gitignore` file
- `g`: Empty `.gitignore` file, Message ".gitignore"
- `eg`: Empty `.gitignore` file, Message "empty .gitignore"
- `gr`: Empty `.gitignore` file, Message "root"
- `grc`: Empty `.gitignore` file, Message "root commit"

## How was this done?

Here is a snippet

```
for a in "" root "root commit" ".gitignore" "empty .gitignore"
do
  git branch -f "g-${a// /-}" $(GIT_AUTHOR_NAME=. GIT_AUTHOR_EMAIL= GIT_AUTHOR_DATE='1 Jan 0:0:0 1970 UTC' GIT_COMMITTER_NAME=. GIT_COMMITTER_EMAIL= GIT_COMMITTER_DATE="1 Jan 0:0:0 1970 UTC" git commit-tree 82e3a754b6a0fcb238b03c0e47d05219fbf9cf89 <<<"$a")
done
```

- This then was adapted accordingly.
- The SHA was taken from `git write-tree`.
- The objects were manually verified with something like `git cat-file -p gitignore`

# Remarks

Can we get this into git like `git branch --empty variant [--message "message"] BRANCH` or similar?  Variant names need not be compatible to this here, of course!