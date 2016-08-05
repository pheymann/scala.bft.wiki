## BFT And Its Parallelization
This page gives a rough overview about Byzantine Fault Tolerance (BFT) and how the parallelization is done.

Fore a detailed description of the BFT protocol read the paper [Practical Byzantine Fault Tolerance](http://pmg.csail.mit.edu/papers/osdi99.pdf).

## Table of Contents
 - [Introduction](#short-introduction)
 - [BFT in a Nutshell](#bft-in-a-nutshell)
 - [Multi-Leader Approach](#multi-leader-approach)

### Short Introduction
The number of online services which are used in the daily life is largely increasing, just like the
requirements the provider and customers lay down on them. Many of these systems consist of critical
data, e.g. user information or monetary transactions, which specifically demand for:

 - higher robustness,
 - higher availability,
 - stronger consistency.

To deal with them the following two approaches were developed:
  
 - [state machines](https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf) (SM):<br>
   A service is represented as state machine consisting of a state `S` and a distinct number of operations `o_i` to modify the state.
 - replication technology:<br>
   A number of `n` replicas (mirrors) are created from a state machine acting like a single service to the client.

Thus, the robustness and availability can be increased as the service doesn't fail when on replica is going down. On the other hand it doesn't give any guarantees on the consistency of the underlying data, introducing two types of possible failures to the system:

 - *fail-stop* failure:<br>
   A replica may shutdown and doesn't receives the latest changes on the state. When coming back to production it runs in a different state as the rest of the system, violating the consistency. Reasons for that may by network separations, resource management (e.g. process doesn't get cpu for a certain amount of time), etc.
 - *byzantine* failure:<br>
  An even worse scenario leads to a replica which continues to work but doesn't follow its specification. Reasons for that may attacks on the systems, programming errors (bugs) or hardware glitches. 

Therefore, the replicated state machine service has to become *fault tolerant* and be able to agree on a state consensus. One general concept for handling *fail-stop* and *byzantine* failures is the **B**yzantine **F**ault **T**olerance protocol.

### BFT In A Nutshell
A BFT system consists of a single leader `L` and a number of follower `F_j` machines with `j = n - 1`. When a client `C` requests  an operation `o_i`, the request `r` is sent to the leader which starts the three consensus rounds shown in figure ??.

 1. **Pre-Prepare**: the request `r_i` is delivered from `L` to all `F_j` (number of messages: n)
 2. **Prepare**: all replicas send a `prepare` message to all other machines and wait for `2f` acknowledgments. Thereby, a total order can be guaranteed. (number of messages: n^2)
 3. **Commit**: again all replicas send a `commit` message to all other machines and wait for `2f + 1`  acknowledgments. Now the system agreed on the same request and is able to execute it. (number of messages: n^2)

Afterwards the replicas returning the result of the operation execution to the requesting client `C`. This is waiting for `f + 1` responses.

As it is easy to see two main problems arise with the protocol:
 - resource consumption: to agree on one request `2n^2 + n` messages are sent within the system. Furthermore `3f + 1` machines have to be provided to hold the consistency guarantees. Compared to `f + 1` machines and `n^2 + n` (?) messages sent for a fail-stop protocol, this is a huge increase.
 - single leader bottleneck (performance): to gain the total order all messages have to be sent through the single leader making him the performance bottleneck. The leader `L` determines the overall system performance.

### Multi-Leader Approach
There are a number of optimizations e.g. avoiding the consensus steps for read only requests, but they all do not reduce the overall number of messages during agreement or machines necessary to provide consistency. But it is possible to improve the performance introducing multiple leader and therefore parallelism into the protocol.

...