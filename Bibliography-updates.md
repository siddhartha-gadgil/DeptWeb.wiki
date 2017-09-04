The build process for the bibliography is a little more complicated than other pages.

### Sources
The bibliographic entries are built from two sources:
* A [BibTeX file](https://github.com/siddhartha-gadgil/DeptWeb/blob/master/_data/publications.bib), originally generated from MathSciNet.
* A [yaml file](https://github.com/siddhartha-gadgil/DeptWeb/blob/master/_data/extrapubs.yaml) to which one can directly add bibliographic entries.

### The build script 
The [build script](https://github.com/siddhartha-gadgil/DeptWeb/blob/master/bib2yaml.sc) is a so-called `ammonite` script, which is a simple script runner in the scala language. To run this, install the [Ammonite-REPL](http://ammonite.io/#Ammonite-REPL). Note that you need to install Java 8 if it is not installed.