# Raft

Raft is a consensus algorithm. A consensus algorithm is used to get a group of servers/processes/nodes to arrive at an agreement (consensus) about a set of values. The algorithm itself is just a set of rules/logic/protocols designed for distributed systems by taking into account their ability to fail or fault at any given time (fault-tolerance).

Raft's approach in its algorithm is to have it be easy to understand, yet still provide the same correctness and fault-tolerance found in other consensus algorithms. In fact, Raft says in their paper that its equivalent to (multi-)Paxos with the same efficiency.

Paper: https://raft.github.io/raft.pdf

## How is it different than Paxos?
- Raft uses strong leadership, which means it tries to put as functionality as possible on the leader. The leader node plays an important role in the algorithm.

## Nodes and their roles in Raft
You can think of nodes as servers/proccesses/state machines. These nodes would have the same Raft algorithm code deployed and can be thought of to be completely identical in terms of the server logic/implementation.

You will see throughout the algorithm that these nodes take on certain states, and these states allow them to efficiently come to consensus on a particual proposed value.

A node can be one of these types:
1. **Leader**.
- All proposed values and log entries only flow from this type of node (current leader node) to all other raft nodes.
- Strong form of leadership. Very leader dependant algorithm.
- Any node can vote for itself to become a leader, more information about this in the [Raft Consensus Algorithm](#raft-consensus-algorithm) section.

2. **Follower**.
- Respond to requests from leader and candidate type nodes.
- If this type of node does not receive any request from the leader or a candidate in a certain duration (election timeout), then it will convert its type to a candidate.

3. **Candidate**.
- This type of node is trying to become a leader, but needs votes/consensus from the group before becoming the leader
- As soon as a node becomes a candidate, it must:
       
     - Reset election timer
     - Increment currentTerm
     - Vote for self
     - Send requests to all other nodes to vote for this candidate node

## Raft consensus algorithm 

We'll start by showing the starting state of the different nodes (total 5) and go step by step through the algorithm. We'll **try** to cover all the different scenarios that the raft group can be in. If any are missed, please feel free to add to this documentation.

### Scenario 1 - Startup state

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/3fc7336c-aa09-4bcb-9ded-51fe5c0e2ec2)

As you can see all nodes have started up, and the starting state is a follower. So all 5 nodes right now are acting as a follower.

Raft nodes have something called an election timeout, this is a number representing the amount of time the node will wait to hear back from other nodes. This time can be its own local time, does not need to be an atomic system clock, we're not worried about clock drift.

Once this time passes, the follower will become a candidate and try to become the leader.

#### Important
Each node uses a random time as their election timeout value (e.g., 150–300ms). This helps reduce the number of split votes we encounter. A split vote is just when neither side has the majority of votes, and therefore we can't reach consensus.

If you take for example our 5 nodes, and assume we're in a scenario where 3 of the nodes become candidates at the same time. Candidate a, candidate b, and candidate c. Candidate a votes for itself, candidate b votes for itself, and candidate c votes for itself. Then the remaining nodes must be followers, nodes d and e. Node d votes for node a, and node e votes for node b. 

If you tally up the votes you get:
| Node id | Number of nodes voted for this node |
| :---------------- | ----: |
| a |  2 |
| b |  2 |
| c |  1 |
| d |  0 |
| e |  0 |

As you can see from the tally above, we have a split vote. We cannot progress or move forward with the election of the new leader because no node has a majority vote (3 nodes in this example, or (N/2)+1 total nodes in cluster - regardless if some nodes are avaiable or not).

Now if you have random timeouts, then you are less likely to hit this type of scenario because the hope is that only 1 node (e.g. node a) will become leader and the other nodes would have a higher timeout and still be waiting for communication. In that waiting period the node that is the leader (node a) can send request votes to all nodes waiting which does two things for those nodes. One, it resets the other nodes' election timeout, so they don't become a leader and have to wait another election timeout wait. Two, they give their vote to the current leader (node a) and hopefully come to consensus on who the leader should be. The faster we can elect a leader, the faster we can process requests.

**So the Raft algorithm specifies to have each node randomize its election timeout each time a node waits to reduce the number of split votes and resolve time spent in a split vote.**

### Scenario 2 - All nodes are followers and waiting to receive communication from other nodes

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/79815cea-3178-44b9-8a70-24e503c2e53a)


## Raft leader election

## Raft node topology change 
(cluster membership change)

Sources:

1. https://raft.github.io/raft.pdf
2. https://raft.github.io/
