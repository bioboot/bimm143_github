# Class 7: Machine Learning 1
Barry

## Background

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionallity reduction**.

## K-means

The main function in “base R” for K-means clustering is called
`kmeans()`

Before we go too deep let’s make up some “simple” data that we can
cluster and know if we are getting good results or not. To do this we
can use the `rnorm()` function:

``` r
rnorm(10)
```

     [1]  1.58450320 -0.08111156 -0.32578396 -1.64609909  0.41785574  0.19255501
     [7] -0.13541118 -0.15404245  0.53265323  0.85041130

``` r
hist( rnorm(100000) )
```

![](class7_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at -3 and a second set with a mean of +3

``` r
tmp <- c( rnorm(30, mean=-3), rnorm(30, mean=+3) )

x <- cbind(x=tmp, y=rev(tmp))
x
```

                   x          y
     [1,] -2.8212216  0.9213281
     [2,] -3.2761352  3.5999485
     [3,] -1.9517003  3.3811047
     [4,] -3.0142358  2.3061866
     [5,] -2.6925986  3.3150379
     [6,] -3.4033724  3.2345067
     [7,] -3.8552292  5.2969390
     [8,] -2.8359100  3.6701759
     [9,] -3.8144335  2.8311134
    [10,] -2.4926832  1.9835626
    [11,] -4.2359364  1.6583412
    [12,] -0.9562009  2.8536138
    [13,] -2.1510421  4.1125394
    [14,] -3.6343781  2.9420986
    [15,] -3.6164507  3.1627646
    [16,] -3.4581267  5.6410519
    [17,] -3.2219514  2.2821602
    [18,] -3.2737112  3.7535209
    [19,] -4.3599372  2.9598647
    [20,] -1.6341587  4.5008387
    [21,] -1.7646677  4.0365877
    [22,] -3.8106975  2.9120934
    [23,] -2.2852249  3.0219848
    [24,] -2.1040746  2.3518621
    [25,] -3.2001657  2.2686302
    [26,] -3.4454069  4.2931792
    [27,] -3.8994647  3.8498859
    [28,] -2.8619992  4.1935808
    [29,] -2.5882915  4.1936507
    [30,] -1.9938332  3.4032587
    [31,]  3.4032587 -1.9938332
    [32,]  4.1936507 -2.5882915
    [33,]  4.1935808 -2.8619992
    [34,]  3.8498859 -3.8994647
    [35,]  4.2931792 -3.4454069
    [36,]  2.2686302 -3.2001657
    [37,]  2.3518621 -2.1040746
    [38,]  3.0219848 -2.2852249
    [39,]  2.9120934 -3.8106975
    [40,]  4.0365877 -1.7646677
    [41,]  4.5008387 -1.6341587
    [42,]  2.9598647 -4.3599372
    [43,]  3.7535209 -3.2737112
    [44,]  2.2821602 -3.2219514
    [45,]  5.6410519 -3.4581267
    [46,]  3.1627646 -3.6164507
    [47,]  2.9420986 -3.6343781
    [48,]  4.1125394 -2.1510421
    [49,]  2.8536138 -0.9562009
    [50,]  1.6583412 -4.2359364
    [51,]  1.9835626 -2.4926832
    [52,]  2.8311134 -3.8144335
    [53,]  3.6701759 -2.8359100
    [54,]  5.2969390 -3.8552292
    [55,]  3.2345067 -3.4033724
    [56,]  3.3150379 -2.6925986
    [57,]  2.3061866 -3.0142358
    [58,]  3.3811047 -1.9517003
    [59,]  3.5999485 -3.2761352
    [60,]  0.9213281 -2.8212216

``` r
plot(x)
```

![](class7_files/figure-commonmark/unnamed-chunk-4-1.png)

Now try `kmeans()` on this input data `x`

``` r
k <- kmeans(x, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  3.297714 -2.955108
    2 -2.955108  3.297714

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 50.52045 50.52045
     (between_SS / total_SS =  92.1 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get to the results we can use `k$size` etc. to access each component
result:

> Q. How many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results object details cluster membership?

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. What “component” of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1  3.297714 -2.955108
    2 -2.955108  3.297714

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col=c(1, 2) )
```

![](class7_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
plot(x, col=k$cluster)
points(k$centers, col="blue", pch=15)
```

![](class7_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster centers?

``` r
k4 <- kmeans(x, centers = 4)
plot(x, col=k4$cluster)
points(k4$centers, col="blue", pch=15)
```

![](class7_files/figure-commonmark/unnamed-chunk-11-1.png)

> **N.B.** You need to tell K-means the number of clusters (i.e. set
> `centers=2`)!!

One approach is to try different values for `centers` and then pick the
best one:

``` r
ans <- NULL

for(i in 1:10) { 
  #cat(i, "\n")
  km <- kmeans(x, centers = i)
  ans <- c(ans, km$tot.withinss)
}
```

``` r
plot(ans, typ="o",
     xlab="Number of clusters",
     ylab="Total sum of Squares Distance")
```

![](class7_files/figure-commonmark/unnamed-chunk-13-1.png)

## Hierarchical Clustering

The main function in “base” R for Hierarchical Clustering is called
`hclust()`

This function does not take your “raw” data for clustering. You must
first build a “distance matrix” from your data and pass this as input
for `hclust()`.

``` r
d <- dist(x)
hc <- hclust(d)
hc
```


    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="red")
```

![](class7_files/figure-commonmark/unnamed-chunk-15-1.png)

Once we have our `hclust` object (our “tree” or “cluster dendrogram”) we
can “cut” the tree to reveal the clustering pattern:

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=` or `k=` arguments to `cutree()`

``` r
cutree(hc, k=4)
```

     [1] 1 2 2 1 2 2 2 2 2 1 1 2 2 2 2 2 1 2 2 2 2 2 2 1 1 2 2 2 2 2 3 3 3 3 3 4 4 3
    [39] 3 3 3 3 3 4 3 3 3 3 3 4 4 3 3 3 3 3 4 3 3 4

> Q. Make a plot of inpuyt data `x` with your clusters from `hclust()`
> (i.e colored by cluster membership from cutting the tree)?

``` r
grps <- cutree(hc, h=8)
```

## Principal Component Analysis (PCA)

PCA is a dimensionality reduction method that is popular for revealing
patterns in complex datasets.

### Analysis of UK food data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

### Data import

The data is made available in CSV format so we can use `read.csv()`:

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names=1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in your new data frame named x?

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

Some plots:

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](class7_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q3: Changing what optional argument in the above barplot() function
> results in the following plot?

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class7_files/figure-commonmark/unnamed-chunk-22-1.png)

### Pairs plots and heatmaps

One plot that can be useful for relatively small datasets is a `pairs()`
plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class7_files/figure-commonmark/unnamed-chunk-23-1.png)

> **Key-point**: Even relatively small datasets can prove challenging to
> interpret

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

## PCA to the rescue!

The main function in “base” R for PCA is called `prcomp()`:

This function will require the transpose of our dataset

``` r
pca <- prcomp( t(x) )
```

We can see how well or PCA results are doing in terms of the *variance
captured* form the original data in each PC.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot (or score-plot).

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.4.3

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c("orange","red", "blue","darkgreen"))
```

![](class7_files/figure-commonmark/unnamed-chunk-28-1.png)

A “loadings plot” can show us how the original dimensions/variables
contribute to our new PC axis. This is detailed in the `pca$rotation`
component of our result object:

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](class7_files/figure-commonmark/unnamed-chunk-30-1.png)

Answer Q1-9
