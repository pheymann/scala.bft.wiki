## BFT And Its Parallelization
This page give a rough overview about Byzantine Fault Tolerance (BFT) and how the parallelization is done.

Fore a detailed description of the BFT protocol read the paper [Practical Byzantine Fault Tolerance](http://pmg.csail.mit.edu/papers/osdi99.pdf).

### Short Introduction Into the BFT protocol
The number of online services which are used in the daily life is largely increasing, just like the
requirements the provider and customers lay down on them. Many of these systems consist of critical
data, e.g. user information or monetary transactions, which specifically demand for:

 - higher robustness,
 - higher availability,
 - stronger consistency.

To deal with them the [state machine](https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf) (SM) approach combined with replication technologies was developed. The basic principle is to build up a service as SM and replicate it multiple times. The downside of this solution is, that it isn't fault tolerant at all. While it increases ...
   