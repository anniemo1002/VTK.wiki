I. CSC 477 Final Project: Assignment 3 Extension

II. Abstract: Visualize multivariate data using parallel coordinates and principal component analysis (PCA), and visualize six data set using nine cluster methods, including k-means, affinity propagation, mean-shift, spectral clustering, ward hierarchical clustering, agglomerative clustering, DBSCAN, gaussian mixtures, and birch. 

III. Demo will be perform during office hours on 12/8.

IV. Figures with Captions

<img src="https://preview.ibb.co/dppRPb/Screen_Shot_2017_12_05_at_10_56_53_PM.png" />
><img src="https://preview.ibb.co/e4NrqG/Screen_Shot_2017_12_05_at_10_56_51_PM.png" />
<img src="https://preview.ibb.co/nqURPb/Screen_Shot_2017_12_05_at_10_56_48_PM.png"/>

<img src="https://preview.ibb.co/fBLxxw/Screen_Shot_2017_12_05_at_11_11_20_PM.png" />
Mean-shift Clustered data in PCA Space (Unemployment rate dataset)

<img src="https://preview.ibb.co/fqjeAG/Screen_Shot_2017_12_05_at_11_11_00_PM.png" />
        DBSCAN Clustered data in PCA Space (Unemployment rate dataset)

<img src="https://preview.ibb.co/dQ7o4b/Screen_Shot_2017_12_05_at_11_15_47_PM.png" />
         Treemap of Death Cause dataset


VI. Summary
We can see that cluster of original data is similar to the cluster of data in PCA space. However, we can see that PCA did a good job in dimensional reduction: it reduces the dimension to two, yet tries to keep the data's characteristic. When changes of clusters' parameters, the plots using PCA space are less affected than the plot using original data. Finally, I was successfully visualize the datasets using nested sort treemaps and PCA plots with different colors. Based on the characteristics of the datasets, we have different choices of visualizing them.

VII. References
Methods of Clustering Data
http://scikit-learn.org/stable/modules/clustering.html#spectral-clustering