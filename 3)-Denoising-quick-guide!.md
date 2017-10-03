JAMP comes with a denoising module `Denoise()` which can be used to extract haplotype sequences from metabarcoding datasets ([See PeerJPrePrint](https://peerj.com/preprints/3269/)). Instead of clustering reads and obtaining centroids, sequences are denoised using [Unoise3](https://www.drive5.com/usearch/manual/cmd_unoise3.html) followed by additional abundance based filtering steps (Figure 1).


![Figure 1:](https://raw.githubusercontent.com/VascoElbrecht/JAMP/master/images/denoising_flow_v1.png)
**Figure 1** Comparison of commonly used clustering based sequence processing (generating only one centroid sequence per OTU) with the denoising based approach implemented in JAMP, which can extract the common haplotypes from the dataset.

The haplotyping approach implemented in JAMP can use the same prefiltered data sets which are used for OTU clustering in common metabarcoding pipelines. However, two additional filtering steps are recommended: A) More stringent error filtering can be useful to further reduce false positive sequences (`U_max_ee(max_ee=0.2)`). B) All reads longer or shorter than the expected amplicon length should be discarded, as they likely represent sequences affected by insertions or deletions (`Minmax(min=421, max=421)`). This means that this approach can only be applied on coding genes (not ribosomal), and even there only taxa with the common amplicon length can be detected (e.g. will also discard true sequences of taxa which have an codon insertion or deletion).
The input files are a single undereplicated fasta file for each sample. The `Denoise()` function will apply all additional filtering steps. To remove decrease noise in the data, within each sample reads are dereplicated and low abundant reads are discarded. The minimum number of each sample to keep can be modified with `minsize = 10`, and the relative abundance `minrelsize = 0.001`



