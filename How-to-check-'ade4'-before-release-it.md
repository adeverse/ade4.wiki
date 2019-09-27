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
VERSION="3.7.0"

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
install.packages(c("ade4TkGUI", "adephylo", "CircStats", "pixmap", "splancs", "waveslim"), 
                 repos = "https://pbil.univ-lyon1.fr/CRAN/",
                 lib = "~/Rdevel_release/librairies/")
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

Prepare directories.

```sh
# Clean
rm -r ~/Rdevel_release/*.Rcheck
rm ~/Rdevel_release/*.tar.gz
rm -r ~/Rdevel_release/librairies/*
sudo rm ~/Rdevel_release/ade4 -r

# Copy
cp ~/path/ade4 ~/Rdevel_release/ -r
cd ~/Rdevel_release/ade4

# Load Rdev
Rdev
```

Install the CRAN and BioConductor packages needed to check reverse dependencies (around 80 minutes with `Ncpus = 2` in `install.packages()`).
```r
# CRAN packages
pkg_cran <- c("adegenet", "ade4TkGUI", "adehabitatHR", "adehabitatHS", "adephylo", "alphahull", 
              "analogue", "ape", "apTreeshape", "aSPU", "biclust", "BiocManager", "biomod2", 
              "candisc", "caper", "caret", "ClassDiscovery", "clusterSim", "covr", "cowplot", 
              "DDD", "dendextend", "dismo", "distory", "doParallel", "earth", "ecodist", "ecospat", 
              "effects", "EMT", "entropart", "FactoClass", "fBasics", "FD", "fields", "FSA", "gam", 
              "gdistance", "GDAtools", "gdistance", "geiger", "genetics", "geometry", "geomorph", 
              "GGally", "ggpubr", "ggrepel", "glmnet", "gplots", "grImport", "hierfstat", "hypervolume", 
              "igraph", "indicspecies", "labdsv", "lsa", "ltm", "maxent", "mediation", "MigClim", 
              "mixOmics", "mmod", "modeest", "mvnormtest", "NbClust", "nlts", "npsm", "paleotree", 
              "PCDimension", "pegas", "phangorn", "phyclust", "phylobase", "phylosignal", "phytools",
              "picante", "plotly", "poppr", "qgraph", "R.utils", "rasterVis", "Rcmdr", "RGCCA", 
              "rgrass7", "rgl", "rms", "RNeXML", "rstan", "rworldmap", "sde", "shinyBS", "SNFtool", 
              "snowfall", "spacodiR", "spatstat", "spdep", "SPECIES", "splancs", "statnet", "statmod", 
              "tm", "topicmodels", "usdm", "vegan", "VennDiagram", "virtualspecies")
install.packages(pkg_cran, 
                 repos = "https://pbil.univ-lyon1.fr/CRAN/", 
                 lib = "~/Rdevel_release/librairies/",
                 Ncpus = 2)

# Bioconductor packages
pkg_bioc <- c("a4Base", "a4Core", "affy", "convert", "DESeq2", "genefilter", "graph", 
              "made4", "marray", "MLP", "MotifDb", "MotIV", "multtest", 
              "org.Hs.eg.db", "rtracklayer", "vsn")
BiocManager::install(pkg_bioc, ask = FALSE)
```

Install the `revdepcheck` package (not currently on CRAN - 2019-09-26).
```r
source("https://install-github.me/r-lib/revdepcheck")
```

Run the reverse dependencies checking (here on 2 workers).
```r
revdepcheck::revdep_check(".", num_workers = 2, quiet = FALSE, timeout = as.difftime(50, units = "mins"))
```


The output looks like this (2019-09-26):
```r
── INIT ─────────────────────────────────────────────────── Computing revdeps ──
── INSTALL ─────────────────────────────────────────────────────── 2 versions ──
Installing CRAN version of ade4
Installing package into ‘/home/aurelie/Rdevel_release/ade4/revdep/library/ade4/old’
(as ‘lib’ is unspecified)
* installing *binary* package ‘ade4’ ...
* DONE (ade4)

The downloaded source packages are in
	‘/tmp/Rtmp6DbSQc/downloaded_packages’
Installing DEV version of ade4
✔  checking for file ‘/tmp/Rtmp6DbSQc/fileeeb67ba1a0d/ade4/DESCRIPTION’ ...
─  preparing ‘ade4’:
✔  checking DESCRIPTION meta-information ...
─  cleaning src
─  checking for LF line-endings in source and make files and shell scripts (482ms)
─  checking for empty or unneeded directories
   Removed empty directory ‘ade4/revdep/checks’
   Removed empty directory ‘ade4/revdep/library/ade4/new’
   Removed empty directory ‘ade4/revdep/library/ade4’
   Removed empty directory ‘ade4/revdep/library’
─  looking to see if a ‘data/datalist’ file should be added
─  building ‘ade4_1.7-13.tar.gz’ (533ms)
   
Installing package into ‘/home/aurelie/Rdevel_release/ade4/revdep/library/ade4/new’
(as ‘lib’ is unspecified)
* installing *source* package ‘ade4’ ...
** using staged installation
** libs
gcc -I"/home/aurelie/Rdevel/include" -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c adesub.c -o adesub.o
gcc -I"/home/aurelie/Rdevel/include" -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c divsub.c -o divsub.o
gcc -I"/home/aurelie/Rdevel/include" -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c fourthcorner.c -o fourthcorner.o
gcc -I"/home/aurelie/Rdevel/include" -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c init.c -o init.o
gcc -I"/home/aurelie/Rdevel/include" -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c phylog.c -o phylog.o
gcc -I"/home/aurelie/Rdevel/include" -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c testamova.c -o testamova.o
gcc -I"/home/aurelie/Rdevel/include" -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c testdim.c -o testdim.o
gcc -I"/home/aurelie/Rdevel/include" -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c testrlq.c -o testrlq.o
gcc -I"/home/aurelie/Rdevel/include" -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c tests.c -o tests.o
gcc -shared -L/home/aurelie/Rdevel/lib -L/usr/local/lib -o ade4.so adesub.o divsub.o fourthcorner.o init.o phylog.o testamova.o testdim.o testrlq.o tests.o -L/home/aurelie/Rdevel/lib -lRlapack -L/home/aurelie/Rdevel/lib -lRblas -lgfortran -lm -lquadmath -L/home/aurelie/Rdevel/lib -lR
installing to /home/aurelie/Rdevel_release/ade4/revdep/library/ade4/new/00LOCK-ade4/00new/ade4/libs
** R
** data
** inst
** byte-compile and prepare package for lazy loading
** help
*** installing help indices
** building package indices
** testing if installed package can be loaded from temporary location
** checking absolute paths in shared objects and dynamic libraries
** testing if installed package can be loaded from final location
** testing if installed package keeps a record of temporary installation path
* DONE (ade4)
── CHECK ──────────────────────────────────────────────────────── 83 packages ──
✔ ade4TkGUI 0.3-0                        ── E: 0     | W: 0     | N: 0          
✔ adegraphics 1.0-15                     ── E: 0     | W: 0     | N: 0          
✔ adehabitatHR 0.4.16                    ── E: 0     | W: 0     | N: 0          
✔ adehabitatHS 0.3.14                    ── E: 0     | W: 0     | N: 0          
✔ adegenet 2.1.1                         ── E: 0     | W: 0     | N: 0          
✔ adehabitatLT 0.3.24                    ── E: 0     | W: 0     | N: 0          
✔ adductomicsR 1.1.0                     ── E: 0     | W: 0     | N: 0          
✔ adephylo 1.1-11                        ── E: 0     | W: 0     | N: 0          
✔ adespatial 0.3-7                       ── E: 0     | W: 0     | N: 0          
✔ Autoplotprotein 1.1                    ── E: 0     | W: 0     | N: 0          
✔ BalanceCheck 0.2                       ── E: 0     | W: 0     | N: 0          
✔ bgafun 1.47.0                          ── E: 0     | W: 0     | N: 0          
✔ ads 1.5-3                              ── E: 0     | W: 0     | N: 0          
✔ bikm1 0.9.0                            ── E: 0     | W: 0     | N: 0          
✔ adiv 1.2                               ── E: 0     | W: 0     | N: 0          
✔ brainGraph 2.2.0                       ── E: 0     | W: 0     | N: 0          
✔ biomod2 3.3-7.1                        ── E: 0     | W: 0     | N: 0          
✔ clusterSim 0.47-4                      ── E: 0     | W: 0     | N: 0          
✔ cati 0.99.2                            ── E: 0     | W: 0     | N: 0          
✔ dispRity 1.3.1                         ── E: 0     | W: 0     | N: 0          
✔ covRNA 1.11.0                          ── E: 0     | W: 0     | N: 0          
✔ ecospat 3.0                            ── E: 0     | W: 0     | N: 0          
✔ DrBats 0.1.4                           ── E: 0     | W: 0     | N: 0          
✔ deco 1.1.0                             ── E: 0     | W: 0     | N: 0          
✔ ENiRG 1.0.1                            ── E: 0     | W: 0     | N: 0          
✔ entropart 1.6-1                        ── E: 0     | W: 0     | N: 0          
✔ explor 0.3.5                           ── E: 0     | W: 0     | N: 0          
✔ FactoClass 1.2.7                       ── E: 0     | W: 0     | N: 0          
✔ epimdr 0.6-4                           ── E: 0     | W: 0     | N: 0          
✔ FD 1.0-12                              ── E: 0     | W: 0     | N: 0          
✔ flowMap 1.23.0                         ── E: 0     | W: 0     | N: 0          
✔ genoPlotR 0.8.9                        ── E: 0     | W: 0     | N: 0          
✔ funrar 1.3.0                           ── E: 0     | W: 0     | N: 0          
✔ factoextra 1.0.5                       ── E: 0     | W: 0     | N: 0          
✔ gSeg 0.6                               ── E: 0     | W: 0     | N: 0          
✔ gTests 0.2                             ── E: 0     | W: 0     | N: 0          
✔ GUniFrac 1.1                           ── E: 0     | W: 0     | N: 0          
✔ Guerry 1.6-1                           ── E: 0     | W: 0     | N: 0          
✔ hierfstat 0.04-22                      ── E: 0     | W: 0     | N: 0          
✔ hillR 0.4.0                            ── E: 0     | W: 0     | N: 0          
✔ graph4lg 0.1.1                         ── E: 0     | W: 0     | N: 0          
✔ HierDpart 0.3.5                        ── E: 0     | W: 0     | N: 0          
✔ iBBiG 1.29.0                           ── E: 0     | W: 0     | N: 0          
✔ iNextPD 0.3.2                          ── E: 0     | W: 0     | N: 0          
✔ Laterality 0.9.3                       ── E: 0     | W: 0     | N: 0          
✔ made4 1.59.0                           ── E: 0     | W: 0     | N: 0          
✔ iSDM 1.0                               ── E: 0     | W: 0     | N: 0          
✔ mbclusterwise 1.0                      ── E: 0     | W: 0     | N: 0          
✔ MiSPU 1.0                              ── E: 0     | W: 0     | N: 0          
✔ memgene 1.0.1                          ── E: 0     | W: 0     | N: 0          
✔ msap 1.1.8                             ── E: 0     | W: 0     | N: 0          
✔ OGI 1.0.0                              ── E: 0     | W: 0     | N: 0          
✔ omicade4 1.25.0                        ── E: 0     | W: 0     | N: 0          
✔ oncomodel 1.0                          ── E: 0     | W: 0     | N: 0          
✔ IntClust 0.1.0                         ── E: 0     | W: 0     | N: 0          
✔ packMBPLSDA 0.6                        ── E: 0     | W: 0     | N: 0          
✔ pamctdp 0.3.2                          ── E: 0     | W: 0     | N: 0          
✔ motifStack 1.29.6                      ── E: 0     | W: 0     | N: 0          
✔ PBD 1.4                                ── E: 0     | W: 0     | N: 0          
✔ phylobase 0.8.6                        ── E: 0     | W: 0     | N: 0          
✔ plotprotein 1.0                        ── E: 0     | W: 0     | N: 0          
✔ pez 1.2-0                              ── E: 0     | W: 0     | N: 0          
✔ polysat 1.7-4                          ── E: 0     | W: 0     | N: 0          
✔ PopGenReport 3.0.4                     ── E: 0     | W: 0     | N: 0          
✔ poppr 2.8.3                            ── E: 0     | W: 0     | N: 0          
✔ qha 0.0.8                              ── E: 0     | W: 0     | N: 0          
✔ phyloseq 1.29.0                        ── E: 0     | W: 0     | N: 0          
✔ revtools 0.4.0                         ── E: 0     | W: 0     | N: 0          
✔ RAM 1.2.1.7                            ── E: 0     | W: 0     | N: 0          
✔ rmetasim 3.1.7                         ── E: 0     | W: 0     | N: 0          
✔ RcmdrPlugin.pointG 0.6.6               ── E: 0     | W: 0     | N: 0          
✔ SCGLR 3.0                              ── E: 0     | W: 0     | N: 0          
✔ Select 1.4                             ── E: 0     | W: 0     | N: 0          
✔ RVAideMemoire 0.9-73                   ── E: 0     | W: 0     | N: 0          
✔ sideChannelAttack 1.0-6                ── E: 0     | W: 0     | N: 0          
✔ seqinr 3.6-1                           ── E: 0     | W: 0     | N: 0          
✔ STEPCAM 1.2                            ── E: 0     | W: 0     | N: 0          
✔ subniche 0.9.7                         ── E: 0     | W: 0     | N: 0          
✔ Thresher 1.1.2                         ── E: 0     | W: 0     | N: 0          
✔ symbolicDA 0.6-2                       ── E: 0     | W: 0     | N: 0          
✔ VARSEDIG 1.9                           ── E: 0     | W: 0     | N: 0          
✔ treespace 1.1.3.1                      ── E: 0     | W: 0     | N: 0          
✔ virtualspecies 1.5                     ── E: 0     | W: 0     | N: 0          
OK: 83                                                                        
BROKEN: 0
Total time: 4 hours
── REPORT ──────────────────────────────────────────────────────────────────────
Writing summary to 'revdep/README.md'
Writing problems to 'revdep/problems.md'
Writing failures to 'revdep/failures.md'
```