# Abstract
* we found two important issues which highly affects the performance of evaluated systems, and results in a very poor evaluation of anomaly detection approaches.
* we have proposed a new data set, NSL-KDD, which consists of selected records of the complete KDD data set and does not suffer from any of mentioned shortcomings.
# Introduction
* While misuse-based detection is generally favored in commercial products due to its predictability and high accuracy, in academic research anomaly detection is typically conceived as a more powerful method due to its theoretical potential for addressing novel attacks.
* Our study shows that there are some inherent problems in the KDDCUP’99 data set [3], which is widely used as one of the few publicly available data sets for network-based anomaly detection systems.
* Analyzing KDD train and test sets, we found that about 78% and 75% of the records are duplicated in the train and test set, respectively.
* In addition, to analyze the difficulty level of the records in
KDD data set, we employed 21 learned machines (7 learners,
each trained 3 times with different train sets) to label the
records of the entire KDD train and test sets, which provides
us with 21 predicted labels for each record. Surprisingly,
about 98% of the records in the train set and 86% of the
records in the test set were correctly classified with all the
21 learners. The reason we got these statistics on both KDD
train and test sets is that in many papers, random parts of
the KDD train set are used as test sets. As a result, they
achieve about 98% classification rate applying very simple
machine learning methods. Even applying the KDD test set
will result in having a minimum classification rate of 86%,
which makes the comparison of IDSs quite difficult since
they all vary in the range of 86% to 100%.
* 