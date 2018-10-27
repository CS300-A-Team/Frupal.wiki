At some point you may have made a bunch of commits that ended up being reverted, or are just fixing errors from the previous commit you did that you didn't notice until after you committed.

Depending on which situation it is there are different ways to deal with it.

# Amending A Commit
If you notice after making a commit that you forgot to include a file, or that you perhaps forgot to sign your commit, there is an easy fix that doesn't require an interactive rebase, you can simply amend the commit.

To simply add your signature:
```
git commit --amend -s
```

This will open your text editor and already sign the last commit for you. Simply save and exit and you're done.

If you need to add files to the last commit instead this can also be done with an amend. First you'll add the files
as you normally would for a new commit, but when you commit this time, pass the amend option.

```
git add thefile.iforgot
git commit --amend
```
This will again bring up the text editor with the last commit message, and you should be able to verify that the remarks by git under your comment now include the files from the last commit and the new files you just added.