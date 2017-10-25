Exported
* :+1: Already deprecated : **EH**, **randEH**, **optimEH**, **orisaved**
* Graphical functions : **plot.phylog** (S3 method), **table.phylog**, **dotchart.phylog**, **symbols.phylog**, **radial.phylog** --> to implement in adegraphics ??
* **print.phylog** (S3 method), **phylog.extract**, **phylog.permut**
* **newick2phylog**, **hclust2phylog**, **taxo2phylog**
* **variance.phylog** : "phyl" doit hériter de la classe "phylog"
* **enum.phylog** : "phyl" doit hériter de la classe "phylog"
* **originality** : "phyl" doit hériter de la classe "phylog"
* **as.taxo**, **dist.taxo**: create and manage object of "taxo" class (used in the "taxo2phylog" function)
* **gearymoran** : Moran's I and Geary'c randomization tests for spatial and phylogenetic autocorrelation
* **PI2newick** : import data files from the PI Package of Abouheif (1999)
* **mld**(..., phylog=NULL, ...)

Not exported
* **table.prepare**(..., pos = "pylog")
* **newick2phylog.addtools**

--------------------

> "newick2phylog" is the only one function that creates an object of "phylog" class.

> "phylog objects from ade4 are now deprecated; users are encouraged to use the adephylo package, which uses phylo and phylo4 objects directly.". See in https://www.rdocumentation.org/packages/phylobase/versions/0.6.8/topics/phylog-class