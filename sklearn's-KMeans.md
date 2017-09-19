While experimenting with sklearn (0.19.0) KMeans I ran into some unexpected results, the causes of which I've narrowed down to: 

1) "k-means++" is not exactly K-Means++. Instead of simply selecting the next centroid proportional to squared distance as in the standard K-Means++, they sample O(log K) points from the squared distance distribution and the one which reduces the overall energy the most is selected. This does help sometimes, hence my head scratching when zentas K-Means++ was outperformed in MSE by sklearn's "k-means++". There is a comment 
[here](https://github.com/scikit-learn/scikit-learn/blob/ef5cb84a805efbe4bb06516670a9b8c690992bd7/sklearn/cluster/k_means_.py#L83) describing this. 

2) When a cluster is empty, its centroid is re-initialised. I haven't dug into the code, but when clusters are empty the number of rounds until convergence differs from other zentas and other implementations such as [eakmeans](https://github.com/idiap/eakmeans).      