# Data Mining

Two pattern-mining algorithms implemented in plain Python.

- **Frequent itemset mining (Apriori):** level-wise candidate generation with subset pruning, run on the category lists of 77,185 places at 1% minimum support. Finds 101 frequent category sets (50 single categories, 44 pairs, 7 triples). Results were cross-checked against a brute-force count.
- **Contiguous sequential pattern mining:** finds word sequences that appear consecutively in at least 1% of 10,000 stemmed Yelp reviews, growing patterns one word at a time and only extending ones that are already frequent. Finds 1,040 patterns (977 single words, 63 two-word phrases such as "pretty good" and "first time").

Each folder holds the notebook (with outputs), its input data and the mined `patterns.txt`.
