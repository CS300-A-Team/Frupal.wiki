By default Ubuntu sets nano as the default editor. This may not be the editor you are used to, and does not contain syntax highlighting.  Most of us will have used Vim before, and Vim will include syntax highlighting. This is desirable as it will show you where the title starts to exceed the allowed amount.

To change your editor in git do the following from the command line:

```
git config --global core.editor "vim"
```
You can also edit your `.gitconfig` file in your home directory.

If you have another favorite editor, such as the down trodden emacs, you can simply substitute that for `vim`.