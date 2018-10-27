# Before We Begin

An important consideration is that when you change a commit you change the SHA-1 that the commit is, which 
has further implications. In our project this shouldn't be much of an issue, but it can be annoying to deal with if 
you have already pushed this work to the remote repository and others have started working on things based on this
commit. Just let others know what you attend to do. If you have questions, ask David.

# Squashing Commits

Keeping a clean tree of commits makes it easier for everyone to understand the changes that have been made.
Often times you may find yourself making many small commits, especially when trying out different ways of solving
a problem.  This can make it hard for code reviewers to understand what happened, and what the changes do. To
make it easier it is best to keep commits down to doing one thing. If you need to make multiple changes then
try to break them up into units that don't break if applied code by themselves.

If you do find yourself with a lot of extra commits that you would like to get rid of you can rewrite the history
of your branch. This is easily done with an interactive rebase.

To do so, find the last commit in the history that you would like to change. You can do multiple of these at a time,
though to start with you may try just working with one set at a time.

To start the interactive rebase note the index of the commit, which you'll have to count yourself, or note the SHA-1
of the commit.

```
git rebase --interactive HEAD~<commit index #>
```
or
```
git rebase --interactive <SHA-1>
```

This will bring up your text editor with a list of the commits up to the SHA-1, or the index number, you provided.
You can then choose to either `squash` or `fixup` the commits.

The differences between these are explained in the message, but essentially `squash` takes that commit and puts it together with the commit below it, and merges the two commit messages. You'll have a chance to edit this, so don't
worry.

The other option, `fixup`, discards the fixedup message and simply puts the commit into the previous one. If your commit
message for the fixedup commit is something like `Forgot to include this file also` then it may be easiest to simply 
discard that message and use `fixup`.