# Abstract
* Protecting against attacks aim at exfiltrating data requires complementing existing security techniques, such as access control and encryption, with tools able to detect anomalies in data accesses. 
* Our technique extracts users’ access patterns based on both the syntax of the input queries and the amount of data in their output results.
* RBAC -> naive baysian classifier. And multi-labeling classifier to enhance accuracy when the access patterns are common to multiple roles.
* when the DBMS does not apply RBAC we apply the COBWEB clustering method.
# Introduction
* Such technique creates profiles of users’
data access patterns and then uses these profiles to
detect anomalies in new accesses. Approaches for
AD for database systems can be categorized into:
(1) syntax-based approaches2–4 by which the access profiles consist of features extracted from the query
syntax and (2) data-based approaches5 by which the
profiles are created based on the actual data
(or sample of data) returned by the queries. These
approaches have drawbacks, including being specific
to only one DBMS (e.g., PostgreSQL), having overhead at run time for inspecting the returned data, or
being unable to deal with applications that retrieve
data according to a retrieval loop consisting of
several fetch operations.
* An important issue in the design of the system
is how to model and extract information for characterizing the data retrieved by queries. A critical
requirement is that the query has to be analyzed
before being submitted to the monitored database.
Therefore, an approach based on analyzing the data
returned by the query5 would not be suitable. To
address this issue, we rely on the query selectivity as
estimated by the PostgreSQL DBMS optimizer. Such
estimates are included as part of the access profiles.
# METHODOLOGY AND SYSTEM ARCHITECTURE
![](https://github.com/weradsaoud/Intrusion-Detection-System-IDS/blob/master/Capture.PNG)
* It is the mediator’s task to load and
update the parser and optimizer with information on
the schema and statistics of the data stored at the
T-DBMS.
# QUERY REPRESENTATION
![](https://github.com/weradsaoud/Intrusion-Detection-System-IDS/blob/master/query%20representation.PNG)
* SR contains information about the output of the query,
while the others are a representation of the query
syntax as follows. c corresponds to the type of the
command issued by the user. PR indicates the tables
accessed by the query and whose data appear in the
query result. It is a binary array whose length is
equal to the number of tables in the database that
stores the projection relation information. The entries
in the array corresponding to tables accessed in the
query will have the value 1, whereas the others will
be 0. PA contains the projection attribute information in the TARGET_LIST of the query.
# ANOMALY DETECTION
## Role-Based Anomaly Detection
* two different types
of classifiers: (1) the naive Bayesian classifier (NBC)
and (2) the multilabeling classifier (MLC).
### The Naive Bayesian Classifier
[Pattern recognition Book](https://github.com/weradsaoud/Intrusion-Detection-System-IDS/blob/master/Pattern%20RecognitionAn%20Algorithmic%20Approach(Book).pdf)
