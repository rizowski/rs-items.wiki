# Resolving merge conflicts
Sometimes when pulling down change with a `git pull origin branchName` it might throw some errors saying it couldn't merge changes. This can be easily overcome with a few tools. I personally like to use P4merge. You can download it here [link to download page](http://www.perforce.com/product/components/perforce-visual-merge-and-diff-tools). It may ask you if you want to register but it is not required. Once you have it installed you will need to update your global `.gitconfig`. I am just going to show what I have down for my Windows machine.

```
[merge]
    tool = p4merge
[mergetool "p4merge"]
    path = C:/Program Files/Perforce/p4merge.exe
```

Now when you receive a conflict you can type `git mergetool` and it will open the file up into a 3 part format. One side is the remote, one is local changes and the other is cached content (or the last time you pulled down). You will need to look at github and find out what has changed to do an accurate merge conflict resolve. Any mergetool should show you where it conflicted. Once you have resolved those conflicts save the file and close the program. As long as you are not doing a rebase, git should automatically continue pulling down the rest of the files.
 