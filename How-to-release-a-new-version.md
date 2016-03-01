* I suppose that your git repository of `ade4` is in `/path/for/git/repository/`. 

* Change your current directory: `cd /path/for/git/repository/ade4/`

* Update your git repository: `git pull`

* Change by hand the version number (`Version` field) and the date (`Date` field) in the `DESCRIPTION` file of the package.

* Commit the changes with the appropriate message (replace x by correct version numbers). Respect the number of "-" because it is used to create the page [here](http://pbil.univ-lyon1.fr/ADE-4/changelog.php?lang=).

`git commit -m "---------- release of ade4 x.x-x ----------" DESCRIPTION`

`git push origin master`

* Create the `ChangeLog-new` file by:

`git log --pretty --numstat --summary | git2cl > ChangeLog-new`

* Copy by hand the new entries in the the file `ChangeLog` (i.e. modifications made after the last release).

* If required, edit some text in the file `ChangeLog` and save the file.

* Remove the file `ChangeLog-new` by `rm ChangeLog-new`

* Commit the changes in `ChangeLog` with the appropriate message (replace x by correct version numbers) 

`git commit -m "---------- release of ade4 x.x-x ----------" ChangeLog`

`git push origin master`

* Submit the package to CRAN.

* When it is accepted, add a new tag on github for the release of the new version. Finally, attach the Windows and Mac binaries of the new version to the new tag.