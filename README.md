# Clustering Economies with K-Means

## Objective
I grouped the world's economies by 10 World Bank development indicators with K-Means and compared the groups with the World Bank's income groups.

## Methodology
- I loaded a saved copy of 10 World Development Indicators, removed the 47 World Bank aggregates and kept the 209 economies with at least 6 of the 10 indicators.
- I filled each missing value with its column's median and recorded which values were filled. The Gini index had the most missing values, so 18.2% of its values are the median.
- I standardized the indicators with StandardScaler and fitted K-Means with K = 4 (k-means++, one start, random_state=42).
- I compared K from 2 to 10 with the elbow (WCSS) and the silhouette.
- I drew the clusters on the first two principal components.
- I cross-tabulated the clusters against the World Bank's four income groups.
- I wrote my own prompt asking an AI for a function, choose_k(), that chooses K by silhouette, and checked its numbers against mine.
- I ran the same pipeline on the California Housing block groups.

## Key Findings
- K = 4 gave clusters of 53, 11, 51 and 94 countries.
- The silhouette was highest at K = 2 (0.2729), against 0.2065 at K = 4, so the groups overlap a lot.
- The first two principal components keep 54.8% of the variance.
- Cluster 2 is 50 High-income economies and 1 Upper-Middle one, but the 94-country cluster mixes 27 High-income economies with 50 Upper-Middle and 16 Lower-Middle ones, and 15 of those 27 had at least one value filled with the median.
- My AI function took 1 round, and every line of the check said yes, matching my silhouettes in every printed digit. When I changed it to the best of ten starts (n_init=10), it chose K = 5 instead of 4 for K from 3 to 10.
- On California Housing the silhouette was highest at K = 2, and the two clusters split Southern California from Northern California with almost the same average income, so they show a place, not an income level.
