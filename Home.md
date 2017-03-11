In case you wonder what this is for.

It is good practice to start your `git` repository empty.  This way, all commits have a parent, and all branches have a common parent.  This way it is easy to move things between branches and so on.

Quite often you have more than one single thing in a repository.  Like here on GitHub, you have a `gh-pages` branch in parallel to your source code branch.  But what if you want to synchronize parts between them?

This works well, however the output of some tools (like `git log --graph --oneline --decorate --all`) looks quite confusing when you have more than one branch with no parent.

This repository tries to give you several variants of the "empty" repository to start with.  Just choose the right variant and then follow following recipes:

```
git init newrepo
cd newrepo
git fetch https://github.com/hilbix/empty.git VARIANT
git reset FETCH_HEAD
git commit --amend --reset-author
```

Variants:

- `master`: my/your variant.  Correct this with `git commit --amend --reset-author` to your variant after forking it for your own purpose.
- `root`: no author, start at epoch, message "root"
- `er`: no author, start at epoch, message "empty root"
- `erc`: no author, start at epoch, message "empty root commit"
- `empty`: no author, start at epoch, message "empty"
