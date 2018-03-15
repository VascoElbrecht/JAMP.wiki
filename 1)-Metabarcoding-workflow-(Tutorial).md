JAMP follows a [Usearch](https://www.drive5.com/usearch/manual/) based workflow but allows to apply additional filtering in the OTU clustering process, that is optimized for metazoan bulk samples, where specimens often vary in biomass ([Elbrecht et al. 2017](http://onlinelibrary.wiley.com/doi/10.1002/ece3.3192/full)). The R package is optimized for Illumina amplicon data, using a fusion primer system (For a wet lab guide, have a look at this [recent preprint](https://peerj.com/preprints/3456/)). 

_Make sure to check out the more extensive documentation in the [Tutorial folder](https://github.com/VascoElbrecht/JAMP/tree/master/Tutorial)!_


**1) Demultiplexing and Prefiltering**

Usually, several samples are multiplexed on the same sequencing run, which have to be demultiplexed based on inline tags `Demultiplexing_shifted()` or might already be separated if Illumina Indexing is used. Demultiplexing with JAMP requires a csv table containing tags and an additional table indicating the used primer combinations.





