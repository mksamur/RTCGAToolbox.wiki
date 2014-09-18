### Release 1.1.2 published (2014-09-15)
* RNASeq, RNASeq2, mRNA_array data matrix structures have been updated.
* New parameter has been added into differentially gene expression function. "meanfilter" parameter can be used to filter raw count matrix. Any row (genes) which median value smaller than "meanfilter" won't be included for analysis.
* Various coding bugs fixed.

> Warning: Due to high data volume methylation data may throw warnings or errors.