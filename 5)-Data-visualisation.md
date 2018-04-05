
### Denoise_barplot()
Plot the distribution of haplotypes within each OTU as a barplot. This plot is generated automatically as part of the `Denoise()` function (in the `_stats` folder). However, you can also use the `Denoise_barplot()` function and the haplotype table e.g. `E_haplo_table.csv` to further customize the plot.
* Use `table` to import a standard haplotype table csv or directly supply a data.frame with OTU names in the first column.
* By default, samples of a respective OTU are plotted as white cells in the barplot, indicating no haplotypes were detected in x number of samples. If you would like to omit the empty OTUs and only plot the relative proportions of OTUs set `emptyOTUs=T` to `F`. If turned off, no axis labels will be plotted, as the barplots do not indicate the actual distribution of OTUs.
* Specify the name of the PDF to save in out, e.g. `out="MyPlot.pdf"`. The dimensions of the PDF can be adjusted with `height=6` and `width=7`. If out is left on `NA` the plot is returned within R.
* To control the number of plots per row and line use `mfrow=c(5, 40)`.
