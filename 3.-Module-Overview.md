The JAMP pipeline works by running nodules. The following gives a short overview and description of the respective modules. Which modules are needed might depend on your dataset.

Modules starting with **U** are relying on [Usearch](http://drive5.com/usearch/).

# Processing Modules
### Empty_folder()
* Generates an empty folder, in which in the `_data` section files can be placed. This is useful if you want to for example process data that is already demultiplexed or pool data from several runs.

### Remove_last_folder()
* You can remove the last generated folder and also remove it's entry from the log file (e.g. if there was a mistake and you want to rerun the analysis)
* By setting `DoAsk=F` you can delete the folder without requiring confirmation (Dangerous!). Can be useful if you run several iterations with a loop and just want to grab the output file of each.

### Demultiplexing_shifted()
* Demultiplex one or several Illumina metabarcoding datasets using inline fusion primer derived tags.
* Includes tagging tables for commonly used primer sets at Leeselab (`tags="BF_BR"`).

### U_merge_PE()
* Merge PE reads (does not include filtering of low quality reads).

### U_revcomp()
* Build reverse complement of selected reads (`RC= ...`).

### Cutadapt()
* Use [Cutadapt](http://cutadapt.readthedocs.io/en/stable/installation.html) to trim away primers from the sequences.
* Does include primer sequences for commonly used primers (use the primer name instead of the sequence).
* You can provide a single primer for `forward` or `reverse` or a list of primers for all samples if multiple primers are used in the library.
* If the sample has been sequenced from forward and reverse direction in parallel, activate `bothsides=T` to detect primers in both directions and orient all reads the same way. This will be the case with e.g. TruSeq library preparation methods.

### U_truncate()
* Remove X base pairs from the left and / or right of all sequences in the files.

### Minmax()
* Uses Cutadapt to discard sequences blow `min` or above 'max' sequence length.
* Can also define a range around a expected size with `plusminus=c(250, 10)`.

### U_max_ee()
* Quality filter sequences based on expected errors (superior to mean Phred score filtering!)

### U_subset()
* Generate sequence subset (to have all samples on the same sequencing depth `sample_size`).
### U_fastq_2_fasta()
* Convert fastq files to fasta files (will also count your sequences!).

### U_cluster_otus()
All in one clustering script, outputs a cleaned up OTU table!
* performs dereliction of reads (for mapping against OTUs).
* All samples are pooled, dereplicated, `minsize` applied and reads clustered with Usearch `cluster_otus`(includes chimera removal).
* All reads (inc singletons) are mapped against the OUTs to generate an initial OTU table.
* A subset of OTU table can then generated (e.g. `filter=0.01`% min abundance of OTUs in at least one sample) with additional consideration of replicates.

### Denoise()
* Performs read denoising to extract haplotype level sequence information.
* Low abundant reads are removed from each sample as specified with `minsize = 10`, `minrelsize = 0.001`(%).
* All samples are pooled and denoised with unoise3 (lower `unoise_alpha` value = more strict filtering)
* To group the obtained haplotypes together, they are clustered into OTUs (cluster_otus, 3% similarity)
* `minrelsize=0.001` can be used for initial filtering, by discarding low abundant haplotypes.
 