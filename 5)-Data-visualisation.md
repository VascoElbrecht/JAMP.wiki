




## Plot rarefaction curves!

```
table <- read.csv("K_U_cluster_otus/5_OTU_table_0.01.csv", stringsAsFactors=F)
table <- table[-nrow(table), -c(1:2, ncol(table))]
OTU_plots(table)
```
