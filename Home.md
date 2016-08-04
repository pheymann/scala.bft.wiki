## BFT And Its Parallelization
This page give a rough overview about Byzantine Fault Tolerance (BFT) and how the parallelization is done.

Fore a detailed description of the BFT protocol read the paper [Practical Byzantine Fault Tolerance](http://pmg.csail.mit.edu/papers/osdi99.pdf).

## Table of Contents
 - [Introduction](#short-introduction)
 - [BFT in a Nutshell](#bft-in-a-nutshell)

### Short Introduction
The number of online services which are used in the daily life is largely increasing, just like the
requirements the provider and customers lay down on them. Many of these systems consist of critical
data, e.g. user information or monetary transactions, which specifically demand for:

 - higher robustness,
 - higher availability,
 - stronger consistency.

To deal with them the following two approaches were developed:
  
 - [state machine](https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf) (SM) approach:<br>
   A service is represented as state machine consisting of a state `S` and a distinct number of operations `o_i` to modifiy the state.
 - replication technology:<br>
   A number of `n` replicas (mirrors) are created from a state machine acting like a single service to the client.

Thus, the robustness and availability can be increased as the service doesn't fail when on replica is going down. On the other hand it doesn't give any guarantees on the consistency of the underlying data, introducing two types of possible failures to the system:

 - *fail-stop* failure:<br>
   A replica may shutsdown and doesn't receives the latest changes on the state. When coming back to production it runs in a different state as the rest of the system, violating the consistency. Reasons for that may by network separations, resource management (e.g. process doesn't get cpu for a certain amount of time), etc.
 - *byzantine* failure:<br>
  An even worse scenario leads to a replica which continues to work but doesn't follow its specification. Reasons for that may attacks on the systems, programming erros (bugs) or hardware glitches. 

Therefore the replicate state machine service has to become *fault tolerant* and be able to agree on a state consens. One general concept for handling *fail-stop* and *byzantine* failures is the **B**yzantine **F**ault **T**olerance protocol.

### BFT In A Nutshell
A BFT system consists of a single leader `L` and a number of follower `F_j` machines. When a client `C` requests  an operation `o_i`, the request `r` is sent to the leader which starts the three consensus rounds.

...