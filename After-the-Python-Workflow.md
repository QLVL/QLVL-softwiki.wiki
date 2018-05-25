This is some R code to recover the cosine similarity matrix from the two files generated in the workflow (type and token level). The matrix in the .npy file is loaded and the row and column names are extracted from the .meta file.

```
library(RcppCNPy)
library (rjson)
setwd(...your directory if you feel like it...)
tokvecs <- npyLoad("YOURFILENAME.cos.npy")
metadata <- fromJSON(file = "YOURFILENAME.cos.meta")
dimid2item <- metadata$`matrix-data`$`dim-dict`$dimid2item
dimnames(tokvecs) <- list(dimid2item, dimid2item)
```

In the token vector there is a bug (for now) and some tokens get only zero values (even though they do have words in the context that should've been counted). Until that's fixed, we want to ignore them (hopefully this doesn't imply that some other vectors are incomplete).

```
tokvecs <- tokvecs[which(rowSums(tokvecs)!=0), which(colSums(tokvecs) !=0)]
```