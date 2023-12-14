# Raft

Raft is a consensus algorithm. A consensus algorithm is used to get a group of servers/nodes/state machines to arrive at an agreement (consensus) about a set of values. The algorithm itself is just a set of rules/logic/protocols designed for distributed systems by taking into account their ability to fail or fault at any given time (addressing fault-tolerance).

Raft's approach in its algorithm is to have it be easy to understand, yet still provide the same correctness and fault-tolerance found in other consensus algorithms. In fact, Raft makes comparisons to Paxos in the paper itself.

Paper: https://raft.github.io/raft.pdf

Raft visualization #1 (personal favourite): https://observablehq.com/@stwind/raft-consensus-simulator

Raft visualization #2: https://raft.github.io/

Raft visualization #3: https://thesecretlivesofdata.com/raft/

**NOTE:** The original Raft paper and the one we'll be discussing in this document is **not** byzantine fault-tolerant. For a byzantine fault-tolerant Raft paper, please refer to: https://www.scs.stanford.edu/14au-cs244b/labs/projects/copeland_zhong.pdf or others like it.

## How is it different than Paxos?
- Raft uses strong leadership, which means it tries to put as much functionality as possible on the leader. The leader node plays an important role in the algorithm.
-  A Raft follower node will only vote for a candidate if the candidate's log is atleast up to date plus the other criterias listed here: [Rules of the Raft Algorithm](#rules-of-the-raft-algorithm). Whereas, a Paxos follower node will vote for any candidate as long as it hasn't case a vote yet.
- If there are uncommitted log entries from a previous term, Raft will replicate the logs in the log's original term (the term it was applied in), whereas Paxos will replicate them in the current term. You can read more into this from section 5.4.2 from the paper (Committing entries from previous terms).

Products using Raft and Paxos:

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/27a353cf-e5e9-4bfa-8eb4-8d2e15ea69ef)

source: https://downloads.ctfassets.net/oxjq45e8ilak/1p0DAyba3tO5zoYlRb4QXM/cb9bc9f0ab2595427f2d5dd88cb22c95/PaxosVsRaft_long_version__1_.pdf

## Nodes and their roles in Raft
You can think of nodes as servers/proccesses/state machines. These nodes would have the same Raft algorithm code deployed and can be thought of to be completely identical in terms of the server logic/implementation.

You will see throughout the algorithm that these nodes take on certain states, and these states allow them to efficiently come to consensus on a particual proposed value.

A node can be one of these types:

1. **Leader**.
   - All proposed values and log entries only flow from this type of node (current leader node) to all other raft nodes.
   - Strong form of leadership. Very leader dependant algorithm.
   - Any candidate type node can vote for itself to become a leader during an election, more information about this in the [Raft Consensus Algorithm](#raft-consensus-algorithm) section.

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

Below are some pictures to help understand what this setup might look like and to also shed light on what the examples used in this doc will look like.

The circle in the image that is orange, represents the current leader node. The other circles coloured blue are representing follower nodes. Each node has a state representing their type, log entries, current term recorded, and voted for last term. In the next section you will see what these terms are and how they function within the Raft algorithm.

The thin white circular bar on the outest inner part of the circles, is the election timeout. Its a random timer on each node that runs down, once it runs down the node tries to become a leader (by becoming a candidate first). But this timeout can be continually reset by a request from another node.

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/fba0e196-c7da-4bd1-a7e4-f47f017c637a)

The candidate node is represented by the green colored circle. The circles with the letter "R" in them are the RPC requests to ask the other nodes to vote for this candidate node (termed RequestVote RPC in the paper). We'll talk more about the RPC requests messages in the later sections.

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/54ac7fc7-2f4e-40d2-b07e-c83a35769e0e)

You can even have 2 candidates!

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/dca0e3a7-c888-4779-9304-9f9685514246)

You can even end up with all 3 types of nodes!

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/e8226b43-dcda-45a5-add8-e07305d57ca9)

Our favourite state, the happy state. We have 1 leader, all other nodes are followers, election timeouts are being reset, nodes are all up, and no connectivity issues. Log replication in this state will be the fastest.

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/66b6b49b-95db-4e6a-980e-7346ddd83318)

We'll discuss more about these scenarios in the later sections.

## Raft state of all nodes
![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/03d383ab-5c2f-495f-b9ff-723b64d17db5)

Storing the variables in stable storage means that you store the variables somewhere where the values can be retrieved even after a crash or reboot. Typically these would be your hard drives (SSD/HDD).

Volatile means you store the variables in memory. The values for these variables can be lost after a crash or reboot and will not cause the Raft algorithm to break if they are lost.

Term: A monotonically increasing number, starts at 0. "Terms act as a logical clock in Raft, and they allow servers to detect obsolete information such as stale leaders". Terms are only incremented during a leader election.

**In stable storage:**

CurrentTerm: A monotonically increasing number, starts at 0. These are exchanged on every request type.

VotedFor: What node did this node vote for in the current term.

log[]: A list of log entries where each log entry contains data/command for the node and the term that the entry was received by the leader.

**In memory:**

lastApplied: A monotonically increasing number, starts at 0. Index of highest log entry known to be applied.

commitIndex: A monotonically increasing number, starts at 0. Index of highest log entry known to be committed.

**If the node is also a leader, it keeps 2 extra fields in memory:**

nextIndex[]: List of log entry indexes to send next to each node.

matchIndex[]: List of highest log entry known to be replicated to each node.

**Important**: One other in-memory object each node has is its election timeout timer. Everytime the timer resets, the node picks a new **random** time to wait before making an action. If this timer keeps getting reset on a follower node, the follower node will just keep remaining as a follower. This timer is reset anytime the node receives requests from another node. Again, each and every node has their **own random** election timeout. The randomness for the timer is to help reduce the duration of split votes, which we'll discuss more in the scenarios.

As a recap lets look back at our visualizer:
<img width="1835" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/f73eefb3-8575-48a5-9d98-74161b40f0c5">

The leader node which is marked as orange, has a currentTerm of 1 and it voted for itself in term 1 (votedFor: n3).

<img width="207" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/5fd089a8-ee95-411b-88d6-a36d2d3c6237">

The follower nodes, marked as blue, have their currentTerm values the same as the leader, 1,  and they voted for the current leader in this term (votedFor: n3).

<img width="469" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/7236505c-cdb8-4196-8633-d9101dd58ec7">

## Raft types of requests/messages

Now lets take a look at what kind of messages are being sent back and forth between these nodes. The Raft paper does a great job of actually defining what the messages consist of, and which nodes can send each type of request.

Our current state.
<img width="1842" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/1db03ff7-cb9a-4593-9eb8-7e06aec3ea70">

As you can see on the bottom right, there are currently no log entries.

<img width="216" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/2613b970-8387-4ae2-918f-eb79fa1020fb">

Now, lets see what the system does without a client submitting a request. You can see below that the timer is going to run out on the leader.

<img width="1838" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/c83ae472-4f62-42ce-93dc-6ca2f9891c53">

The leader node now sends an AppendEntries RPC message once its timer elapses/runs out.

<img width="1839" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/0d6df911-1127-4126-b4a7-c4256da96f7c">

This AppendEntries RPC message is a common message type used by the Raft algorithm. The message acts both as a heartbeat write and a log replication message (to replicate log entries/data to other nodes). This AppendEntries RPC message can only be sent by the leader. In our visualizer these AppendEntries Request RPC messages are marked as white circles with the letter "A" inside.

<img width="218" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/0cb87e97-0f13-4750-8958-2e4b24530c0e">

Now lets see what happens when the follower nodes receive this AppendEntries RPC request message.

<img width="1846" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/62c8812d-f907-4734-b04f-9536411866cb">

<img width="1859" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/cd1954a3-3167-43f5-a96f-fac48962f75a">

As you can see, the follower nodes receive the request, accept the request (this time around), reset their timers, and send back a AppendEntries RPC response message. The AppendEntries response message is denoted in our visualizer by a white circle with the letters "Ar" inside of them.

<img width="237" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/888e3eb8-a74d-4110-90aa-0bcdce083a3e">

Once the responses come back to the leader, nothing else happens for this AppendEntries request/response interaction.

<img width="1864" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/cfcc997e-4337-4a18-ab77-9a08604d5bb3">

<img width="1853" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/ad67db0e-1253-4d58-8f84-cbb7976b28fd">



Lets revisit the paper and see what is actually contained in this AppendEntries message.

### AppendEntries RPC message

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/de15afe5-0dc1-4c59-9cd9-51170c1ec4f2)

The arguments of the message are what the Leader must provide for the message before sending it to the followers. The fields under results are the fields the followers must send as a response.

As noted in the image from the paper, AppendEntries RPC message can be used both as a heartbeat request and a request to replicate log entries. Until now, we saw a heartbeat request, now lets take a look at how replication log entries works - this is the heart of the Raft algorithm. Being able to replicate log entries to a majority of the nodes.

Lets start with our original state, where node n3 in term 1 is the leader. No log entries are currently present.

<img width="1874" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/c67014c1-9f5a-405d-8d06-dfd4d4431493">

We then send a log entry request to the leader. As you can see in the bottom right of the image below, there is now a new log entry for the leader node (node n3). This log entry has been applied on the leader (not committed) and now we expect to see the leader node (n3) send a AppendEntries RPC request to the other follower nodes.

<img width="1851" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/d7800270-81c0-4c73-86f0-f5099eda1d79">

As expected, the leader node applied the log entry and sends a AppendEntries request to the follower nodes.

<img width="1848" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/35347d98-11fc-401d-9f3b-3f9f29dc1458">

<img width="1840" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/f7872bed-e3f2-4c7e-a0bd-94848cb2929e">

Once the followers receive the request, they decide whether to accept and apply the log entry, or reject this request completely and not apply the entry. In our scenario they accepted and applied the log entry. 

**But how does a follower know whether to accept or reject an AppendEntries request?**

<img width="1843" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/09e82dee-8f9c-4865-a037-9d178b9f6e6e">

Raft specifies certain conditions for followers to follow when determining whether to accept or reject a AppendEntries RPC request. Straight from the paper:

<img width="365" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/2c3b1df7-a2a9-4434-bc6e-13a105f49fcb">

Lets use our visualization/example from above to answer these questions ourselves.

1. Reply false if term < currentTerm
    - Follower currentTerm is 1 and Leader currentTerm is 1, don't reply yet, move to the next condition
2. Reply false if log doesn’t contain an entry at prevLogIndex whose term matches prevLogTerm
    - Follower prevLogIndex is 0 and prevLogTerm is 0, since no log entries have been applied and committed. 
    - Follower prevLogIndex is 0 and prevLogTerm is 0, since no log entries have been applied and committed.
    - Don't reply yet, move to the next condition.
3. If an existing entry conflicts with a new one (same index but different terms), delete the existing entry and all that
follow it
    - Follower doesn't have any log entry conflicts with the Leader's log entries
    - Don't reply yet, move to the next condition.
4. Append any new entries not already in the log
    - Follower doesn't have the new entry that the Leader applied, so therefore, the follower must now apply this entry to its log entries.
    - Don't reply yet, move to the next condition.
5. If leaderCommit > commitIndex, set commitIndex = min(leaderCommit, index of last new entry)
    - Leader's commit index has not moved yet, its still 0. Remember the leader has only applied this log entry, it hasn't committed it yet. 
    - Don't reply yet, move to the next condition.

We've made it past the 5 conditions and have applied the logs during condition 4. Since we made it this far, it means that the request has gone through successfully and we can now reply back to the Leader with a success and current term number (term = 1 in our example).

This is why in our example, all the followers applied the log entry in term 1 and replied successfully for the AppendEntries request.

<img width="1839" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/dc1b86c7-ea76-420c-b0bd-32424b808c4a">

Once the leader node (n3) receives the successful AppendEntries response, it knows that the **majority** of the follower nodes have received and applied the log entries to their logs. Once the leader node receives the successful response, the leader node commits this log entry. The leader also updates its own commitIndex.

Note that committing this entry also ensures that all preceding entries in the leader’s log, including entries created by previous leaders, are also committed. Example, if a previous term had another leader (e.g. node n2) that has a log entry that was applied in the previous term but not committed, then this new leader, node n3, will commit the log in the previous term as well (it will commit it marked with the previous term number and not the current term number).

**Important:** Raft guarantees that committed entries are durable and will eventually be executed by all of the available state machines. The leader keeps track of the highest index it knows to be committed, and it includes that index in future AppendEntries RPCs (including heartbeats) so that the other servers eventually find out. Once a follower learns that a log entry is committed, it applies the log entry to its own log entries (in log order).

Going back to our example, we see the successful AppendEntries responses by the majority of nodes has been received by the leader node (n3) and the leader node then commits the log entry in its own log and gives a successful response to the client. The leader node (n3) will send the updated commit index to the follower nodes on the next AppendEntries request (heartbeat or log replication).

<img width="1836" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/5ec7da3d-8a11-415e-87aa-3a71f57e4bb8">

To make sense of this on our visualizer, the line after the entry log (as shown for node 3) means the entry has been committed. The line before the entry log means the entry has been applied. So from below, you can see the entry log has been applied on all the followers but only committed on the leader.

<img width="129" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/ca479110-3087-4596-a777-27e077d68fe3">

Next we'll see what happens on the next AppendEntries request (this time it will be a heartbeat request since we didn't receive a new client request for a new log entry).

<img width="1848" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/bff1f859-bdfb-4c01-8232-3783b11c3845">

<img width="1839" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/d454fa88-5951-4d9c-b29f-408c8fd77c6a">

You can see from below, once the new AppendEntries request is received and accepted by the follower nodes, the follower nodes update their commit index (based on rule/condition 5 from above). And once they update their commit index, you can see from our visualizer that the line is after the number.

<img width="1835" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/05781d5b-dfa2-46cd-88b3-f699464ac157">

<img width="1847" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/8f16de36-9453-473c-a47c-10a3caea69f8">

Our final state - all log entries are durable and committed on all nodes.
<img width="1841" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/16611477-62f2-443d-96ea-83c96db3063c">

Now we have a general idea of how consensus works in the Raft algorithm. Now we know the steps to send and accept/reject heartbeat requests, send and accept/reject commit requests for a new log entries, and even how these log entries are applied and then later committed on all the Raft nodes.

So we know the regular operations of Raft when theres a leader present. We also know that the Raft algorithm can't accept new log entries without a leader being present. 

**But how do we elect a new leader in the first place?**

This is what we'll explore in the next section.

### RequestVote RPC message

Before diving into how leader election works in Raft, lets first look at the RPC message used to elect a leader.

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/fadd1422-2f49-49cc-8876-0b24fcaf5058)

We're not going to cover the terms here, since we've already covered these terms earlier. If you are still unfamiliar with this terms please leave a comment or look back at the earlier parts of this doc.

All nodes start as followers when you first start the system. When a follower's election timeout elapses/times out and it hasn't received any requests from any other node, it changes its own type to become a candidate and votes for itself to become a leader. Note, it only votes for itself, meaning its vote count is at 1 as a candidate. This candidate node cannot become a leader node without a majority of the votes. So in a system of 5 nodes, the candidate node needs a total of 3 votes to be able to become a leader. It has 1 vote from itself, so its needs 2 more nodes from the other nodes. Also important to note, any node in the system can only vote once (for one node including itself) in the given term.

<img width="1847" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/25566f3d-17c4-45af-a66c-47efc4827888">

Okay so lets see this in action once the election timeout passes. Node n5 should be the first one to become a candidate since the node's election timeout is about to run out.

<img width="1844" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/4445c5aa-9882-4239-af0b-53fd59bfbbd0">

As we suspected, from the image below, node n5 becomes a candidate and sends this RequestVote request RPC message to all other follower nodes. This node n5, which is a candidate, also followed the steps before becoming a candidate which are:
  - Reset election timer (it did)
  - Increment currentTerm (incremented from term 0 to term 1)
  - Vote for self (votedFor went from blank to n5, which is itself)
  - Send requests to all other nodes to vote for this candidate node (it did)

<img width="1838" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/e9c67606-13f4-436d-89b8-c48cff5d7e5d">

The RequestVote RPC request is denoted in our visualizer as a white circle (similar to AppendEntries message) but with the letter "R" in the middle.

<img width="93" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/0448a4c1-dd93-430c-807c-67b19569f0a3">

Lets keep going and see what happens.

<img width="1844" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/2299947b-ae52-44d0-afc5-b472eb931301">

So now the followers all did their checks to see if they can vote for node n5, once their checks passed, they reset their election timeouts, set votedFor as n5 incase some other node tries to elect itself as the leader, and finally send a successful RequestVote response message to the candidate node it voted for (node n5).

The RequestVote response is denoted as a white circle with letters "Rr" written inside of it.

<img width="333" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/726f12dc-e20e-40d1-afaa-6ccb5dd0e4f2">

Once the candidate node (n5) receives a majority of the votes, it send a AppendEntries request right away (heartbeat request) to all the follower nodes.

<img width="1840" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/f27e9619-977e-4989-ad82-187515890f1b">

<img width="1846" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/d2375c38-b3f8-416f-b593-bc8ff89f6bfe">

And once the new leader (node n5) of term receives success responses for the AppendEntries, we've established a leader and client requests can flow through.

<img width="1845" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/5a192dc3-ffa5-48ce-bf7d-3c193fcb3fd1">

**Important:** When the candidate receives a RequestVote RPC request message, it checks the below conditions before sending back a successful response message.

<img width="363" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/fcdb4f10-b125-4cd2-b219-3c0f783ed1f4">

## Rules of the Raft Algorithm

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/ad68a797-5e3c-40c2-83bf-cae858f9ec31)

Notes on timing

<img width="386" alt="image" src="https://github.com/PiyushDatta/BasicRaft/assets/114387298/40100cd6-87c4-4c58-907b-8a3b3fed5f5c">


## Raft consensus algorithm 

We'll start by showing the starting state of the different nodes (total 5) and go step by step through the algorithm. We'll **try** to cover all the different scenarios that the raft group can be in. If any are missed, please feel free to add to this documentation.

### Scenario 1 - Startup state

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/3fc7336c-aa09-4bcb-9ded-51fe5c0e2ec2)

As you can see all nodes have started up, and the starting state is a follower. So all 5 nodes right now are acting as a follower.

Raft nodes have something called an election timeout, this is a number representing the amount of time the node will wait to hear back from other nodes. This time can be its own local time, does not need to be an atomic system clock, we're not worried about clock drift.

Once this time passes, the follower will become a candidate and try to become the leader.

#### Important
Each node uses a random time as their election timeout value (e.g., 150–300ms). This helps reduce the number of split votes we encounter. A split vote is just when neither side has the majority of votes, and therefore we can't reach consensus.

More details about this are described in [Scenario 2 - All nodes are followers and waiting to receive communication from other nodes](#scenario-2-all-nodes-are-followers-and-waiting-to-receive-communication-from-other-nodes)


### Scenario 2 - All nodes are followers and waiting to receive communication from other nodes

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/79815cea-3178-44b9-8a70-24e503c2e53a)

Currently all the nodes are followers and their election timeouts are ticking. Once it election timeout elapses the node will become a candidate and will try to vote for itself to become a leader.

As mentioned before, this election timeout is a random timeout and its random to reduce the number of split votes and reduce the time spent in a split vote.

We can describe the split vote scenario with this example. If you take a cluster of 5 nodes, and assume we're in a scenario where 3 of the nodes become candidates at the same time. This would mean their election timeouts elapsed/ran out at the same time. Now nodes a, b, and c are all candidates. Candidate a votes for itself, candidate b votes for itself, and candidate c votes for itself. 1 vote for each node. The remaining nodes, nodes d and e, have not timed out yet (election timeout not elapsed) and they receive a vote request from the candidate nodes. Node d receives a candidate request vote from node a and votes for a. Node e receives a candidate request vote from node b and votes for b.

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

### Scenario 3 - A node (n4) becomes a candidate and all other nodes are followers

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/6c3ffa9f-753c-4b2f-884f-f1010056514e)

### Scenario 4 - All follower nodes receive a vote request from candidate node (n4)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/be411eee-a663-435a-bd01-54da5a1e785b)

### Scenario 5 - Candidate node (n4) gets majority of votes and becomes leader of raft cluster

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/c516307f-0a48-4230-aa67-03611d091b47)

### Scenario 6 - Leader node (n4) gets majority of votes for Heartbeat request

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/28038cc3-e861-4c5e-8eed-87a78c8eac20)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/5f3a4384-c560-4b49-9675-f0e72e36c990)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/c7de2836-15d7-407a-ad22-72364560346d)

### Scenario 7 - Leader node (n4) gets a request from client to append a value to the log entry

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/52a2b45c-41f9-44f7-868a-2d3330be9985)

### Scenario 8 - Leader node (n4) sends request to other nodes to append the same value to their log entries

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/3559fef9-3adf-468e-9d4c-4ae22afa1e1c)

### Scenario 9 - Follower nodes check requested value and state of their logs and append to their log entries

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/96fbef4a-2205-491e-89ba-33cbea1e7673)

### Scenario 10 - Leader node receives majority/consensus on appending the value and send requests to commit value

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/0b58706e-a7f4-4961-963e-d92292eebbdb)

### Scenario 11 - Leader node receives majority/consensus on committing the value to the log entry

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/19008eab-f0ab-4073-b3cb-71e05dbb58f3)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/e598ccb6-97fb-4d02-9ef7-2198c0b41fe1)

#### Another scenario where client issues a request to commit a proposed value to the log entries

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/c425de79-1af7-49dc-b8d9-cc920c973a51)

Leader appends value in entries log, and then sends requests to other nodes to append the same value in their entry logs

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/32148a61-687e-4c65-8614-a2ebe1e727fa)

Follower nodes receive the request, reset their election timeout, and append the value in their entry logs

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/3faa762c-5e50-4bb3-a206-60eb60128eca)

Leader node gets consensus (majority vote) and commits the value proposed to its log entries and sends client success

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/274cb921-a2b4-4e94-95a5-7a19490c1161)

The next heartbeat write from the leader updates the commit index for the follower nodes

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/91448b5b-8f7a-41ba-8191-fa0d4ae08a59)

The followers receive the request, reset timer, update commit index, and send vote back for heartbeat (majority respond)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/8896a69c-4550-44ce-a3d9-9640ff047402)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/eb7e9fc1-afcb-4646-9b65-72309490a984)


## Failure scenarios

### Scenario 1 - Leader crashes after getting consensus on proposed log entry/value, but before sending heartbeat to followers to update commit index

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/a119829d-9514-49c0-bd4f-7fd78c200e73)

Crash leader node (n4)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/b604662e-cb9d-40cc-b5b7-1073016b4c2f)

Leader election happens

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/8379d0df-9fa2-4a99-a529-4de7ba876d2e)

Node n5 got majority of votes and becomes leader

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/53e25deb-831a-4775-8918-da3beada0efc)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/a5ff5ee5-cfa1-4a2f-97ba-b6dd0f2f51c8)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/913c79ac-344e-4fe2-b822-9981c3f14f03)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/6c23b164-1b31-4450-b31a-5f2918f9546e)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/60226ac7-e1a4-4b22-91d1-9436e40e2c04)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/cd731443-45b1-4643-adeb-5cdd6d3450ed)

Now all nodes are back to regular state with the commit index of the followers and all nodes become updated.

If we propose a new value now, the term number stamped to the value is 2. Because we increased the term number by 1 because we went through a leader election. Every election we increase the term number by 1.

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/b947e19f-4484-492a-9310-f10502b51b22)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/20cb9274-21d7-447d-83ff-fb275b2508c4)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/4c19ec77-e0e8-4847-b6eb-df151a0bfa62)

After another heartbeat write from leader node, the commit indexes get updated

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/318e46fc-2301-4452-ab82-fcebcf1d4b65)

### Scenario 2 - Catching up nodes that come back up from a crash

From the below state, lets see what happens when we try to bring node n4 back up.

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/142a8fe0-fefc-41a1-9267-f0aca135291a)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/9c561dfb-de8c-4d5d-b721-dd3afcb90d95)

Node n4 is now up and leader node knows, leader node sends regular hearbeat write, but now also sends to node n4

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/f8522af6-011a-4719-a42c-dc3737284ba2)

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/72c8fbef-1135-43e3-b2e1-26dc1f533398)

As shown, the newly up node n4 has updated its entries log and commit index. And sends its vote for the heartbeat write request from the leader node.

![image](https://github.com/PiyushDatta/BasicRaft/assets/23441322/3072f302-8eb0-4541-9741-72d914e54de6)


Upcoming...

## Raft node topology change
## Raft tricks and enhancements

Sources:

1. https://raft.github.io/raft.pdf
2. https://raft.github.io/
3. https://www.scs.stanford.edu/14au-cs244b/labs/projects/copeland_zhong.pdf
4. https://observablehq.com/@stwind/raft-consensus-simulator
5. https://ics.uci.edu/~cs237/reading/Paxos_vs_Raft.pdf
6. https://www.vldb.org/pvldb/vol13/p3072-huang.pdf
7. https://downloads.ctfassets.net/oxjq45e8ilak/1p0DAyba3tO5zoYlRb4QXM/cb9bc9f0ab2595427f2d5dd88cb22c95/PaxosVsRaft_long_version__1_.pdf
