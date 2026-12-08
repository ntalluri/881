Batch effects are subgroups of measurements that behave differently across conditions for reasons unrelated to the actual biology being studied, such as samples run on different days, by different people, or with different reagents. Normalization is a standard step in expression analysis, but it only adjusts global properties of each sample. Batch effects instead hit specific subsets of genes and can affect different genes in different ways, so they can survive normalization. This becomes a problem when a batch is confounded with the outcome of interest and there is no way to tell whether a difference is biological or a technical error.

To show how common this is, the authors reanalyzed many different data sets and using processing date or processing group as a surrogate for a batch, they found that ther was batch effects in every data set. 

The authors suggest two fixes. First, design the study well; spread biological groups evenly across processing dates and labs, and record any changes in personnel or reagents. Second, adjust for batch in the analysis. Start by checking whether samples cluster by batch or whether the top principal components track batch. If a known variable like processing date explains the batch effect, add it as a covariate in the model. If not, surrogate variable analysis can estimate the batch effects directly from the data. Then recluster the samples to make sure the batch no longer drives the results. 

I've always been surprised that running samples on two different days is enough to create a batch effect. I assumed the biology would be the strongest signal in the data, but in many of these datasets the processing date explained more of the variation than the biological groups did. It makes a little bit more sense once I considered that the date stands in for things like lab temperature, ozone levels, or reagent quality. 

DISSCUSSION QUESTIONS:
1) Could batch correction remove any real biological signal?

2) Many studies combine public data sets from different labs. Is that safe to do when we have to worry about batch effects?