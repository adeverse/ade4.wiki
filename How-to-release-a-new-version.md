* I suppose that your git repository is in `/home/stephane/Documents/svn/` . If it is not the case, specify the good path
`DIRSVN=/home/stephane/Documents/svn`

* Update your git repository

`git pull`

* Change the version number and the date in the `$DIRSVN/ade4/DESCRIPTION` file of the package 

* Commit the changes with the appropriate messages (replace x by correct version numbers). Respect the number of "-" because it is used to create the page [here](http://pbil.univ-lyon1.fr/ADE-4/changelog.php?lang=) 

`git commit -m "---------- release of ade4 x.x-x ----------" $DIRSVN/ade4/DESCRIPTION`

`git push origin master`

* Create the new ChangeLog by

`cd $DIRSVN/ade4`

`git log --pretty --numstat --summary | git2cl > ChangeLog-new`

* Copy by hand the new entries in the the file ChangeLog (i.e. modifications made after the last release)

* If required, edit some text in the file ChangeLog and save the file

* Remove the file ChangeLog-new by `rm ChangeLog-new`

* Commit the changes in ChangeLog with the appropriate messages (replace x by correct version numbers) 

`git commit -m "---------- release of ade4 x.x-x ----------" $DIRSVN/ade4/ChangeLog`

`git push origin master`

* Add a new tag on github for the release of the new version