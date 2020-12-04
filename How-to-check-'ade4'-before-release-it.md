## Install the development version of `R`

Check out and install the development version of R.

```sh
# Create directory
mkdir ~/Rdevel/
cd ~/Rdevel/

# Checkout the rdevel repository
svn checkout https://svn.r-project.org/R/trunk/ .

# Check the version in the 'VERSION' file
nano VERSION

# Create a variable VERSION
VERSION="4.1.0"

# Retrieve the recommanded packages
wget -r -l1 --no-parent -A\*.gz -nd -P src/library/Recommended \  http://CRAN.R-project.org/src/contrib/$VERSION/Recommended 
./tools/link-recommended

# Configure, install and check
sudo ./configure --with-tcltk --enable-R-shlib 
sudo make
sudo make check
```

## Check `ade4` under `r-dev`

Create directories.
```sh
mkdir ~/Rdevel_release/
mkdir ~/Rdevel_release/librairies/
cd ~/Rdevel_release/
```

Create an file `~/Rdevel_release/Rdev.sh` containing:
```sh
#!/bin/bash
R_LIBS=$HOME/Rdevel_release/librairies/:${R_LIBS}
export R_LIBS
~/Rdevel/bin/R "$@"
```

Make this file executable.
```sh
sudo chmod a+x ~/Rdevel_release/Rdev.sh
```

In a file `~/.bashrc`, create an alias for the devel version of `R`
```sh
alias Rdev='$HOME/Rdevel_release/Rdev.sh'
```

and load this file.
```sh
source ~/.bashrc
```

Load `Rdev`.

```sh
cd ~/Rdevel_release
Rdev
```

In `Rdev`, install packages needed to build and check `ade4` (about 30 minutes).

```r
if(!requireNamespace("ade4TkGUI", quietly = TRUE)) install.packages("ade4TkGUI", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("adegraphics", quietly = TRUE)) install.packages("adegraphics", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("adephylo", quietly = TRUE)) install.packages("adephylo", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("ape", quietly = TRUE)) install.packages("ape", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("CircStats", quietly = TRUE)) install.packages("CircStats", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("deldir", quietly = TRUE)) install.packages("deldir", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("pixmap", quietly = TRUE)) install.packages("pixmap", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("sp", quietly = TRUE)) install.packages("sp", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("spdep", quietly = TRUE)) install.packages("spdep", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("splancs", quietly = TRUE)) install.packages("splancs", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
if(!requireNamespace("waveslim", quietly = TRUE)) install.packages("waveslim", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
```

Build the `ade4` package located in the directory `path` and check the archive as on CRAN.
```sh
cd ~/Rdevel_release

# build
Rdev CMD build ~/path/ade4

# check
Rdev CMD check --as-cran ade4_*.tar.gz
```

The `ade4_*.tar.gz` archive can be sent to win-builder to be checked on a Windows Server (http://win-builder.r-project.org/).


## Check the reverse dependencies of `ade4`


```sh
# Move into the directory containing the development version of ade4
cd ~/path/ade4

# Load R (current version)
R
```

Install the `revdepcheck` package and launch the check of all reverse dependencies in a parallel process.
On December 4, 2020, the 85 reverse dependencies were checked in more than two hours on 3 cores.

```r
if(!requireNamespace("remotes", quietly = TRUE)) 
   install.packages("remotes", dependencies = TRUE, repos = "http://cran.univ-lyon1.fr")
remotes::install_github("r-lib/revdepcheck", upgrade = "always")

revdepcheck::revdep_check(".", num_workers = 3, quiet = FALSE, timeout = as.difftime(50, units = "mins"))
```