For instructions on how to sync your fork with the corresponding upstream directly from github look here:

https://stackoverflow.com/questions/20984802/how-can-i-keep-my-fork-in-sync-without-adding-a-separate-remote/21131381#21131381

anyway this method adds a commit on top of original ones so it is actually preferable to use the following method:

1 - go to the upstream repo on github and try to edit the readme or another file and confirm: do not worry, this will create a branch named patch-1 in your fork repo  
2 - make patch-1 as default branch  
3 - delete the master branch in your fork repo on github  
4 - explore patch-1 commits, go to the HEAD~1 commit and create a new branch from there named master  
5 - make the new master you just created as the default one  
6 - delete the branch patch-1

the source for this last method is: https://github.com/isaacs/github/issues/121#issuecomment-487817871