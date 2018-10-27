At some point it may become necessary to rewrite the history of your commits. A common occurrence may be that you forgot to sign one of your commits and the system rejects you being able to push.

To fix this you will have to rewrite the commit messages. Luckily, git has already thought of this and has methods to do this easily.

The idea is to do an interactive rebase, and to select the commits that need to be fixed.  First you'll want to note which commits they are, as the interactive rebase will only show the title of each commit.

```
git log
```

Note the commit messages that you'll want to change, and how far back they are, this will be used in the next step.

Next we'll begin the interactive rebase:

```
git rebase --interactive HEAD~<# of commits back>
```

Or you can use the SHA-1 from the last commit message you want to edit:

```
git rebase -i <SHA-1>
```

The `-i` is the short form of `--interactive`.

This will bring up the text editor you have set for use with git.

In this screen you'll want to change the action for each commit that needs to be edited from `pick` to `reword` or simply
`r`.

Save this file and exit your text editor and you will be brought into each commit to change the message.
Once you have changed the message you can save and continue the interactive rebase. Once all changes have been
made you have now rewritten history.

At this point you can now upload your branch and will not get complaints about missing signatures.