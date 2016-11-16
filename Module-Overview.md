The JAMP pipeline works by running nodules. The following gives a short overview and description of the respective modules. Which modules are needed might depend on your dataset.

## Demultiplexing_shifted()
* Demultiplex one or several Illumina metabarcoding datasets using inline fusion primer derived tags.
* Includes tagging tables for commonly used primer sets at Leeselab (`tags="BF_BR"`).

## U_merge_PE()
* Merge PE reads (does not include filtering of low quality reads).

## U_revcomp()
* Build reverse complement of selected reads (`RC= ...`).

