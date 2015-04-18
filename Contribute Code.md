# How to contribute to MalStor
We want to follow the [fork and pull](https://help.github.com/articles/using-pull-requests/#fork--pull) method. Example workflow using `cfossace` as an example developer:
1. fork the original `lmco/malstor` repo to your github workspace `cfossace/malstor`.
  * You have probably already done this.
2. clone ***your*** repo down locally
``` shell
  cd ~/Code
  git clone https://github.com/cfossace/malstor.git
```
  * You have already done this.
  * if github says your repo is behind master, then you need to [sync](https://help.github.com/articles/syncing-a-fork/)
3. create a new branch for your changes ..let's pretend your new feature is called **new-feature**
  * `git checkout -b new-feature`
4. make changes
5. commit new changes
  * `git commit -am 'adding my new changes'`
6. push them up to ***your*** repository location
  * `git push origin new-feature`
7. now you want to add your new code to the ***original*** repository
  * when you navigate to your github account, you should see a button called `compare & pull request` for your branch called `new-feature`. click this button.
  * If you want to do this another way, you can create a pull request from ***your*** repository to ***original*** repository
  * you can do this by navigating to the [your repo](https://github.com/cfossace/malstor) in your browser. click `Pull requests` button on the right hand side. This will bring you [here](https://github.com/cfossace/malstor/pulls). Click `New pull request`. Starting from the left you should see/select `base fork: lmco/malstor` `base:master` ... `head fork: cfossace/malstor` `compare/new-feature`
