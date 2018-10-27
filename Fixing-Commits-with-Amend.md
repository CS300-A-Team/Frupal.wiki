At some point you'll probably have done a commit and then realize that you forgot to add a file that should have
been added, or perhaps you forgot to sign the last commit. There's nothing to fear, amend is here.

An important consideration, though, is that when you change a commit you change the SHA-1 that the commit is, which 
has further implications. In our project this shouldn't be much of an issue, but it can be annoying to deal with if 
you have already pushed this work to the remote repository and others have started working on things based on this
commit. Just let others know what you attend to do. If you have questions, ask David.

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