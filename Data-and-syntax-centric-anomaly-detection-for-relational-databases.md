# Abstract
* Protecting against attacks aim at exfiltrating data requires complementing existing security techniques, such as access control and encryption, with tools able to detect anomalies in data accesses. 
* Our technique extracts users’ access patterns based on both the syntax of the input queries and the amount of data in their output results.
* RBAC -> naive baysian classifier. And multi-labeling classifier to enhance accuracy when the access patterns are common to multiple roles.
* when the DBMS does not apply RBAC we apply the COBWEB clustering method.
# Introduction
* 