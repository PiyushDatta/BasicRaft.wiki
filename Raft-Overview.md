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

## Raft consensus algorithm 
(after proposing a value to the cluster)

## Raft leader election

## Raft node topology change 
(cluster membership change)

Sources:

1. https://raft.github.io/raft.pdf
2. https://raft.github.io/
