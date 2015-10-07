### Just one time

Go to your space in the server:

`cd /home/$user/`

Clone the repository:

`git clone https://github.com/cginer/Beagle_Phasing.git`

Some configuration to allow push commits:

`cd Beagle_Phasing`

`git remote set-url origin https://inoguera@github.com/cginer/Beagle_Phasing.git`

Change to dev branch:

`git checkout dev`

### Repeat steps for each change you want to do

If you want, create a new own branch or skip the follow step for keeping in "dev" branch (e.g: dev_isaac)

`git checkout -b $NAME_YOUR_BRANCH`

When you are sure your changes work well, add each new or modified file and commit it:

`git add $FILE_CHANGED`
`git commit -a -m '$MESSAGE'`

Then just push to server:

`git push -u origin $NAME_YOUR_BRANCH`

When you are ready to test all your changes to dev version:

Merge your branch to dev (more links related to merging [1](http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging), [2](http://www.gitguys.com/topics/temporarily-stashing-your-work/) )

`git checkout dev`

`git merge $NAME_YOUR_BRANCH`

`git push -u origin dev`

From here your changes are at the developing version

### update dev local branch

User should go to `/home/$user/Beagle_Phasing` and do:

```
git checkout dev
git pull
```

### update stable version 
This should be done after main developers agree that the dev version is stable.admin user should go to `/home/$user/Beagle_Phasing` and do:

```
git checkout master
git merge dev
git push
```
After that you should update the stable version in the right master local folder. Got to `/home/dcastellano/shared/Phased.Inversions`, and do:

```
git pull
```
