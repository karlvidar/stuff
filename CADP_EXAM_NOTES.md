# T-419-CADP EXAM NOTES - COMPREHENSIVE REFERENCE
**Concurrent and Distributed Programming**  
*Quick reference for open-book exam*

---

## TABLE OF CONTENTS
1. [CONCURRENCY FUNDAMENTALS](#1-concurrency-fundamentals)
2. [DEADLOCKS](#2-deadlocks)
3. [SYNCHRONIZATION PRIMITIVES](#3-synchronization-primitives)
4. [CONSISTENCY MODELS](#4-consistency-models)
5. [CLASSIC CONCURRENCY PROBLEMS](#5-classic-concurrency-problems)
6. [MONITORS](#6-monitors)
7. [DISTRIBUTED SYSTEMS FUNDAMENTALS](#7-distributed-systems-fundamentals)
8. [FAULT TOLERANCE](#8-fault-tolerance)
9. [CONSENSUS ALGORITHMS](#9-consensus-algorithms)
10. [DISTRIBUTED HASH TABLES](#10-distributed-hash-tables)
11. [CLOCKS AND TIME](#11-clocks-and-time)
12. [QUICK FORMULAS & FACTS](#12-quick-formulas--facts)

---

## 1. CONCURRENCY FUNDAMENTALS

### Happened-Before Relation (→)
**Definition**: Event a → b means a causally precedes b
- **Rules**:
  1. Program order: a → b in same thread
  2. Synchronization: unlock(m) → lock(m)
  3. Transitivity: if a → b and b → c, then a → c

**Data Race**: Two operations on same variable where:
- At least one is a write
- NOT related by happens-before
- No synchronization between them

### Notation for Events
- **R₁(x, 5)**: Thread 1 reads x, value is 5
- **W₂(y, 3)**: Thread 2 writes y with value 3

### Testing Concurrent Programs - Key Challenges
**Why hard?**
- **Non-determinism**: Different interleavings each run
- **Heisenbugs**: Bugs that disappear when you debug
- **State space explosion**: n threads, k operations → k^n interleavings
- **Timing dependencies**: Race conditions only appear under specific timing

---

## 2. DEADLOCKS

### Coffman's Four Conditions (ALL must hold for deadlock)
1. **Mutual Exclusion**: Resources cannot be shared
2. **Hold and Wait**: Process holds resources while waiting for more
3. **No Preemption**: Resources cannot be forcibly taken
4. **Circular Wait**: P₁ waits for P₂, P₂ waits for P₃, ..., Pₙ waits for P₁

### Deadlock Prevention (Break ONE condition)
- **Break Mutual Exclusion**: Make resources shareable (not always possible)
- **Break Hold & Wait**: Acquire all resources at once, or release all if can't get all
- **Break No Preemption**: Allow resource preemption
- **Break Circular Wait**: **Resource ordering** - always acquire in same order
  - Example: Lock m1 before m2 everywhere → no cycle possible

### Deadlock Avoidance: Banker's Algorithm
**Safe State**: System can allocate resources to all processes in some order

**Algorithm Steps**:
1. Calculate **Need[i] = Max[i] - Allocated[i]** for each process
2. Calculate **Available = Total - Sum(Allocated)**
3. Find process i where **Need[i] ≤ Available**
4. Assume i finishes, add Allocated[i] back to Available
5. Repeat until all processes finish (safe) or stuck (unsafe)

**Example Problem Pattern**:
```
Resources: 8 plates, 12 bowls
Process | Max (P,B) | Allocated (P,B) | Need (P,B)
------------------------------------------------------
P1      | (7,7)     | (2,3)           | (5,4)
P2      | (6,10)    | (3,5)           | (3,5)
P3      | (1,2)     | (0,1)           | (1,1)
P4      | (2,4)     | (1,2)           | (1,2)

Available = (8,12) - (6,11) = (2,1)

Safe sequence: Find process where Need ≤ Available
P3: Need (1,1) ≤ (2,1) ✓ → After P3: Available = (2,2)
P4: Need (1,2) ≤ (2,2) ✓ → After P4: Available = (3,4)
P2: Need (3,5) ≤ (3,4) ✗
P1: Need (5,4) ≤ (3,4) ✗
UNSAFE - P2 and P1 cannot complete!
```

---

## 3. SYNCHRONIZATION PRIMITIVES

### Semaphores
**Binary Semaphore**: Values {0, 1} (like mutex)
**Counting Semaphore**: Values {0, 1, 2, ...}

**Operations** (ATOMIC):
- **P(s) / wait(s) / down(s)**: 
  ```
  while s ≤ 0 do wait
  s := s - 1
  ```
- **V(s) / signal(s) / up(s)**:
  ```
  s := s + 1
  wake one waiting process
  ```

**Types by fairness**:
- **Weak**: No starvation guarantee
- **Strong**: FIFO order (guarantees progress)

**Common Patterns**:
```go
// Mutual Exclusion
mutex := semaphore(1)
P(mutex)
  // critical section
V(mutex)

// Bounded Buffer (producer/consumer)
empty := semaphore(N)  // N slots available
full := semaphore(0)   // 0 items available
mutex := semaphore(1)

Producer:
  P(empty)      // wait for empty slot
  P(mutex)
    add item
  V(mutex)
  V(full)       // signal item available

Consumer:
  P(full)       // wait for item
  P(mutex)
    remove item
  V(mutex)
  V(empty)      // signal slot available
```

### Await Statements
**Syntax**: `await (condition) statement`
- **Atomic execution**: When condition true, execute statement atomically
- **Busy waiting or blocking** depending on implementation

**Example - Bounded Buffer**:
```go
var buf [N]item
var front, rear int = 0, 0

Producer:
  await (rear - front < N) {
    buf[rear % N] = item
    rear++
  }

Consumer:
  await (rear > front) {
    item = buf[front % N]
    front++
  }
```

### Passing the Baton Pattern
**Transform await → semaphore systematically**

**Key idea**: Process that signals gives up mutex (passes the baton)

**Template**:
```
mutex := semaphore(1)
cond := semaphore(0)   // for each await condition

P(mutex)
if not condition then
  V(mutex)
  P(cond)
  // when signaled, we have mutex
  
// critical section

if another process can proceed then
  V(cond)  // pass baton
else
  V(mutex) // return baton
```

**Which Coffman condition does this break?**
→ **Hold and Wait** (process releases mutex while waiting)

---

## 4. CONSISTENCY MODELS

### Sequential Consistency (Lamport 1979)
**Definition**: 
"Result of execution is same as if operations of all processes were executed in some sequential order, and operations of each process appear in this sequence in program order"

**Two requirements**:
1. **Program order**: Each process's operations stay in order
2. **Single interleaving**: Exists some total order on all operations

**Example**:
```
P1: W(x,1)  W(x,2)
P2: R(x,1)  R(x,2)
```
Valid if R(x,1) → W(x,2), but NOT if R(x,1) and R(x,2) both happen before W(x,2)

### Data Race Free (DRF) Consistency
**Definition**: If program has no data races (under SC), then execution is SC

**Data race**: Two conflicting accesses (read/write or write/write) to same location from different threads with no synchronization between them

**Key insight**: Properly synchronized programs behave sequentially consistently

### Release Consistency
**Acquire/Release semantics**:
- **Acquire**: All previous writes visible after acquire
- **Release**: All writes before release visible to next acquire

**Weaker than SC, but more efficient**

### Entry Consistency
**Associate each shared variable with synchronization variable**
- **acquire(lock)**: Get exclusive/shared access to data
- **release(lock)**: Synchronize data back to memory

**Properties**:
- Acquire → make updates visible
- Release → propagate local changes
- **More fine-grained** than release consistency

**Why prefer over SC?**
- Better performance (less synchronization)
- Allows concurrent access to different data
- Explicit synchronization points

---

## 5. CLASSIC CONCURRENCY PROBLEMS

### Readers-Writers Problem
**Constraint**: Multiple readers OR one writer, never both

**Solution Pattern (semaphores)**:
```go
var nr, nw int = 0, 0        // number of readers/writers
var mutex semaphore = 1       // protect counters
var readers, writers semaphore = 0, 0

Reader:
  P(mutex)
  while nw > 0 {
    V(mutex)
    P(readers)
    P(mutex)
  }
  nr++
  V(mutex)
  
  // READ
  
  P(mutex)
  nr--
  if nr == 0 { V(writers) }
  V(mutex)

Writer:
  P(mutex)
  while nr > 0 || nw > 0 {
    V(mutex)
    P(writers)
    P(mutex)
  }
  nw++
  V(mutex)
  
  // WRITE
  
  P(mutex)
  nw--
  V(writers)  // wake one writer
  broadcast(readers)  // wake all readers
  V(mutex)
```

### Dining Philosophers
**Problem**: 5 philosophers, 5 forks, need 2 forks to eat

**Deadlock solution**: Resource ordering
```go
// Asymmetric solution - one philosopher picks in different order
for i := 0 to 3:
  P(fork[i])
  P(fork[i+1])
  eat
  V(fork[i+1])
  V(fork[i])

// Philosopher 4 (break symmetry)
P(fork[0])
P(fork[4])
eat
V(fork[4])
V(fork[0])
```

### Producer-Consumer (Bounded Buffer)
See semaphore section above for full solution

**Key components**:
- `empty` semaphore: counts empty slots
- `full` semaphore: counts full slots  
- `mutex`: protects buffer access

### Sleeping Barber
**Setup**: Barber sleeps until customer arrives, limited waiting chairs

```go
var customers int = 0
var mutex, barbers, customers_sem semaphore

Barber:
  while true:
    P(customers_sem)  // sleep until customer
    P(mutex)
    customers--
    V(barbers)        // ready to cut
    V(mutex)
    cut_hair()

Customer:
  P(mutex)
  if customers < CHAIRS:
    customers++
    V(customers_sem)   // wake barber
    V(mutex)
    P(barbers)         // wait for barber
    get_haircut()
  else:
    V(mutex)
    leave()
```

### Senate Bus Problem
**Constraints**:
- Bus capacity: 50
- All waiting riders board before new arrivals
- Bus departs when full or no more waiting

```go
var waiting int = 0
var mutex semaphore = 1
var bus, boarded channel

Bus:
  while true:
    P(mutex)
    n := min(waiting, 50)
    for i := 0 to n-1:
      bus <- signal
      <-boarded
    waiting -= n
    V(mutex)
    depart()

Rider:
  P(mutex)
  waiting++
  V(mutex)
  <-bus
  board()
  boarded <- signal
```

---

## 6. MONITORS

### Monitor Basics
**Definition**: Abstract data type with:
- **Encapsulated data**
- **Procedures** (only way to access data)
- **Mutual exclusion**: Only one process in monitor at a time
- **Condition variables**: For waiting/signaling

**Go Implementation Issues**:
```go
type Monitor struct {
    data    int
    mutex   sync.Mutex
    condVar *sync.Cond
}

// CRITICAL FLAW: mutex.Lock()/Unlock() not enforced by compiler
// Programmer must remember to lock - easy to forget!
```

### Condition Variables
**Operations**:
- **wait(cv)**: Release mutex, sleep, reacquire mutex when signaled
- **signal(cv)**: Wake one waiting process
- **broadcast(cv)**: Wake all waiting processes

### Signal Semantics
**Signal-and-Continue** (Go, Java):
- Signaler continues, signaled process waits for mutex
- Need `while condition` not `if condition`

**Signal-and-Wait** (Mesa style):
- Signaler gives up mutex to signaled process
- Can use `if condition`

**Signal-and-Urgent-Wait** (Hoare style):
- Signaler moves to urgent queue
- Signaled process runs immediately

### Fragile Base Class Problem
**Problem**: Subclass breaks when base class changes implementation

**Example**:
```java
class Counter {
    private int count = 0;
    public void increment() { count++; }
    public void add(int n) {
        for (int i = 0; i < n; i++)
            increment();  // calls increment()
    }
}

class InstrumentedCounter extends Counter {
    private int totalAdds = 0;
    public void increment() {
        super.increment();
        totalAdds++;  // BUG: double counts in add()
    }
}
```

**Solution: Delegation**
```java
class InstrumentedCounter {
    private Counter counter;  // HAS-A not IS-A
    public void increment() {
        counter.increment();
        totalAdds++;  // Now works correctly
    }
}
```

---

## 7. DISTRIBUTED SYSTEMS FUNDAMENTALS

### Why Distributed?
**Advantages**:
- **Scalability**: Add more machines
- **Fault tolerance**: Redundancy
- **Geographic distribution**: Reduce latency
- **Resource sharing**: Access remote data/services

**Challenges**:
- **No shared memory**: Must use messages
- **Partial failures**: Some nodes fail, others continue
- **Asynchrony**: Unknown message delays
- **Concurrency**: Many things happen simultaneously

### Synchronization Challenges
**No global clock**: Cannot timestamp events across machines
**Network delays**: Unbounded message latency
**Order uncertainty**: Message A sent before B might arrive after B

### Failure Detection Problem
**Difficulty**: Cannot distinguish:
- Crashed node
- Slow node
- Network partition

**Timeout approach**:
```
send message to node
wait T seconds
if no response: assume failed?
```
**Problem**: What if node slow or network congested?
→ False positives (mark alive node as dead)
→ False negatives (don't detect actual failure)

**Example**: Leader election timeout - too short causes thrashing, too long delays recovery

---

## 8. FAULT TOLERANCE

### Failure Types (ordered by severity)

**1. Crash Failure**
- Process stops, never recovers
- **Detectable** (eventually) via timeout
- **Clean failure**: No corrupt output after crash

**2. Omission Failure**
- **Send omission**: Msg sent but never arrives
- **Receive omission**: Msg arrives but not processed
- **Cannot distinguish** between the two from receiver's perspective
- Both look like: "I didn't get the message"

**3. Timing Failure** 
- Response too slow or too fast
- Violates real-time constraints
- Example: Missed deadline in real-time system

**4. Response Failure**
- Incorrect response to request
- **Value failure**: Wrong value returned
- **State transition failure**: Enters wrong state

**5. Byzantine/Arbitrary Failure** (worst)
- Arbitrary, malicious behavior
- Can send contradictory messages to different nodes
- Example: Tell node A "value is 5", tell node B "value is 7"

### k-Resilient Process Group
**Definition**: Group can tolerate k failures and still operate correctly

**For crash failures**: Need k+1 replicas to tolerate k failures

**For Byzantine failures**: Need 2k+1 for detection, **3k+1 for correction**

### Byzantine Fault Tolerance Bound: n ≥ 3f+1

**Proof sketch**:
```
Client sends command to n servers
Waits for responses
Up to f servers Byzantine (lie)
Up to f servers slow/crashed (no response)

Worst case:
- f Byzantine servers all say "result = A"
- f slow servers haven't responded yet
- Remaining n-2f servers say "result = B"

To identify correct result:
Need: n - 2f > f
Therefore: n > 3f
Minimum: n ≥ 3f + 1
```

**Example**: f=1 Byzantine → need n=4 total servers
- 1 Byzantine (lies)
- 1 slow (no answer yet)  
- 2 correct (tell truth) → majority!

### CAP Theorem
**States**: Distributed system can have at most 2 of:
- **Consistency**: All nodes see same data
- **Availability**: Every request gets response
- **Partition tolerance**: System works despite network split

**Practical implication**: Network partitions happen, so choose:
- **CP**: Consistency + Partition tolerance (sacrifice availability)
  - Example: Banking - better unavailable than inconsistent
- **AP**: Availability + Partition tolerance (sacrifice consistency)
  - Example: Social media - better show stale data than nothing

**NOT CA**: You must handle partitions!

### Remote Procedure Call (RPC) Semantics

**At-least-once**: 
- Retry until success
- **Idempotent operations OK**: read, write with same value
- **Non-idempotent BAD**: increment, append

**At-most-once**:
- Use request IDs, cache results
- Never execute same request twice
- **Problem**: Request might not execute at all!

**Exactly-once**: 
- **IMPOSSIBLE** to guarantee in general case
- Cannot distinguish:
  - Server crashed before executing
  - Server executed but crashed before responding
  - Server responded but network lost reply

---

## 9. CONSENSUS ALGORITHMS

### Paxos (Basic)

**Roles**:
- **Proposers**: Propose values
- **Acceptors**: Vote on proposals  
- **Learners**: Learn chosen value

**Two phases**:

**Phase 1 - Prepare**:
1. Proposer picks unique proposal number n
2. Sends PREPARE(n) to majority of acceptors
3. Acceptor responds:
   - Promise to ignore proposals < n
   - If accepted any proposal, return highest numbered one

**Phase 2 - Accept**:
1. If majority respond OK to PREPARE:
   - If any returned accepted proposal: use that value
   - Else: use own value
2. Send ACCEPT(n, value) to acceptors
3. Acceptor accepts if hasn't promised higher n

**Guarantees**:
- **Safety**: At most one value chosen
- **Liveness**: Eventually some value chosen (if majority alive)

**Why wait for majority?**
- Ensures any two quorums overlap
- Overlap ensures consistency

**Breaking Paxos**:
```
If leader waits for LESS than majority:
- Leader1 gets OK from {A1, A2}
- Leader2 gets OK from {A2, A3}  
- They pick different values
- BOTH could be accepted! ✗
```

**Allowing same proposal numbers**:
```
Leader1: PREPARE(5), accepts value "A"
Leader2: PREPARE(5), accepts value "B"
Both get majority → TWO values accepted! ✗
```

### Raft Consensus

**Key components**:
- **Log**: Ordered sequence of commands
- **Term**: Election round number
- **State**: Follower, Candidate, or Leader

**Leader Election**:
1. Follower timeout → becomes Candidate
2. Increment term, vote for self
3. Send RequestVote to all
4. If gets majority → become Leader
5. If sees higher term → become Follower

**Log Replication**:
1. Leader gets command from client
2. Append to local log
3. Send AppendEntries to followers
4. When majority replicate → commit
5. Apply to state machine

**Safety properties**:
- **Election Safety**: At most one leader per term
- **Leader Append-Only**: Leader never deletes/overwrites
- **Log Matching**: Same index+term → same command
- **Leader Completeness**: If command committed, all future leaders have it
- **State Machine Safety**: If applied entry i, no other node applies different entry i

**RequestVote RPC**:
```
Arguments:
  term: candidate's term
  candidateId
  lastLogIndex, lastLogTerm

Results:
  term: current term (for candidate to update)
  voteGranted: true if vote given

Receiver:
  1. Reply false if term < currentTerm
  2. If votedFor is null/candidateId AND 
     candidate's log is up-to-date:
     → grant vote
```

**AppendEntries RPC**:
```
Arguments:
  term: leader's term
  leaderId
  prevLogIndex, prevLogTerm
  entries[]
  leaderCommit

Results:
  term: current term
  success: true if follower contained matching entry

Receiver:
  1. Reply false if term < currentTerm
  2. Reply false if log doesn't contain entry 
     at prevLogIndex with prevLogTerm
  3. Delete conflicting entries, append new ones
  4. If leaderCommit > commitIndex:
     commitIndex = min(leaderCommit, index of last new entry)
```

**RPC semantics**: **At-least-once** (retries on failure)

**Breaking Raft with Byzantine faults**:
```
Byzantine leader L sends to 3 followers:
- Send "commit value A" to F1
- Send "commit value B" to F2  
- Send nothing to F3

F1 and F2 both think majority committed
But they committed DIFFERENT values! ✗

Raft assumes non-Byzantine (crash) faults only
```

---

## 10. DISTRIBUTED HASH TABLES

### Chord

**Key space**: m-bit identifiers → ring of size 2^m  
**Node ID**: hash(IP address)  
**Key ID**: hash(key)

**Successor**: First node ≥ key on ring (clockwise)

**Finger table** (for node n):
```
Entry i: successor of (n + 2^i) mod 2^m
Where i ∈ [0, m-1]
```

**Example**: 5-bit key space (0-31), nodes at {0, 2, 9, 14, 17, 22, 29}

**Finger table for node 9**:
```
i | start     | successor
--+-----------+----------
0 | (9+1)=10  | 14
1 | (9+2)=11  | 14  
2 | (9+4)=13  | 14
3 | (9+8)=17  | 17
4 | (9+16)=25 | 29
```

**Lookup algorithm**:
```
lookup(key):
  if key ∈ (n, successor]:
    return successor
  else:
    n' = closest_preceding_node(key)
    return n'.lookup(key)

closest_preceding_node(key):
  for i = m-1 down to 0:
    if finger[i] ∈ (n, key):
      return finger[i]
  return n
```

**Complexity**:
- **Lookup**: O(log n) hops
- **Space**: O(log n) per node
- **Join/Leave**: O(log² n) messages

**Example lookup**: Find key 29 from node 2 (with above nodes)
```
Node 2 finger table:
i | start  | successor
--+--------+----------
0 | 3      | 9
1 | 4      | 9
2 | 6      | 9
3 | 10     | 14
4 | 18     | 22

Step 1: At node 2, key 29 not in (2,9]
        Largest finger < 29 is finger[4]=22
        Forward to node 22

Step 2: At node 22, key 29 in (22,29]
        Return node 29
        
Path: 2 → 22 → 29 (2 hops)
```

---

## 11. CLOCKS AND TIME

### Physical Clocks

**Clock drift**: Clocks run at different speeds
- Quartz crystal: ±10^-6 seconds/second
- Over 1 day: ±86.4 seconds

**Clock skew**: Difference between two clocks at same instant

**Cristian's algorithm** (sync with time server):
```
1. Client sends request at time T0
2. Server responds with time S
3. Client receives at time T1
4. Client sets clock to S + (T1-T0)/2

Assumes symmetric latency
Error bounded by (T1-T0)/2
```

**Berkeley algorithm** (coordinator averages all clocks):
```
1. Coordinator asks all for time
2. Computes average
3. Tells each node adjustment needed
```

### Logical Clocks

**Lamport clocks**: L(a) < L(b) if a → b, BUT NOT VICE VERSA

**Algorithm**:
```
Each process p maintains counter Lp

Rule 1 (local event):
  Lp = Lp + 1

Rule 2 (send):
  timestamp message with Lp
  Lp = Lp + 1

Rule 3 (receive message with timestamp t):
  Lp = max(Lp, t) + 1
```

**Problem**: L(a) < L(b) doesn't mean a → b
- Concurrent events can have different Lamport times

**Example showing causality not captured**:
```
P1: a(1) -------- b(2)
P2:      c(1) -------- d(2)

L(a)=1, L(c)=1, but a and c are concurrent (a ∦ c)
Yet L(a) = L(c), so can't tell they're concurrent
```

### Vector Clocks

**Captures causality**: V(a) < V(b) ⟺ a → b

**Algorithm**:
```
Each process p maintains vector Vp[1..n]
Vp[p] = local counter
Vp[q] = last known time at process q

Rule 1 (local event at p):
  Vp[p] = Vp[p] + 1

Rule 2 (send from p):
  timestamp message with Vp
  Vp[p] = Vp[p] + 1

Rule 3 (receive at p with timestamp Vm):
  Vp[i] = max(Vp[i], Vm[i]) for all i
  Vp[p] = Vp[p] + 1
```

**Comparing vectors**:
```
V = V'  iff  V[i] = V'[i] for all i
V < V'  iff  V[i] ≤ V'[i] for all i AND V ≠ V'
V || V' iff  neither V < V' nor V' < V (concurrent)
```

**Example**:
```
P1: a[1,0,0] --send--> b[2,0,0]
P2:           c[0,1,0] --recv--> d[2,2,0]
P3:                     e[0,0,1] --recv--> f[2,2,2]

a → d because [1,0,0] < [2,2,0]
c → d because [0,1,0] < [2,2,0]
a || c because [1,0,0] || [0,1,0]
```

---

## 12. QUICK FORMULAS & FACTS

### Key Numbers

**Deadlock**: Need ALL 4 Coffman conditions  
**Byzantine tolerance**: n ≥ 3f+1  
**Crash tolerance**: n ≥ f+1  
**Chord lookup**: O(log n) hops  
**Chord storage**: O(log n) entries per node  

### Common Exam Patterns

**Pattern 1**: Given code with mutex/channels → Show happened-before diagram  
**Pattern 2**: Given sync problem → Write semaphore/await solution  
**Pattern 3**: Banker's algorithm → Check if safe, compute minimum resources  
**Pattern 4**: Chord ring → Compute finger tables, trace lookup path  
**Pattern 5**: Paxos/Raft → Show how Byzantine/incorrect implementation breaks  
**Pattern 6**: Lamport/Vector clocks → Label diagram, identify concurrent events  

### Semaphore → Await Conversion

```
await (condition) statement
```
Becomes:
```
P(mutex)
while not condition:
  V(mutex)
  P(delay_queue)
  P(mutex)
statement
if other_process_can_proceed:
  V(delay_queue)
else:
  V(mutex)
```

### Quick Problem Checks

**Is it deadlock-free?**
- Check if can form cycle in wait-for graph
- Check which Coffman condition is broken

**Is it starvation-free?**
- With strong semaphores: usually yes
- With weak semaphores: might not be

**Is access mutually exclusive?**
- Trace all paths that access shared data
- Verify all hold same lock

**Does it satisfy the constraint?**
- Write down the invariant
- Check invariant true before/after each operation

---

## EXAM TIPS

### Time Management
- **Read ALL questions first** (5 min)
- **Do easy ones first** to bank points
- **Show work** on calculations (partial credit!)
- **Reference line numbers** when discussing code

### Coffman Questions
Always state all 4, explain each:
1. **Mutual exclusion**: Resource can't be shared
2. **Hold and wait**: Holding resources while waiting
3. **No preemption**: Can't forcibly take resources
4. **Circular wait**: Cycle in wait-for graph

### Banker's Algorithm
- **Show intermediate steps** or get 0 points!
- Create table with Max, Allocated, Need, Available
- Show each process that finishes and updated Available
- If stuck, state UNSAFE

### Happened-Before Diagrams
- Use arrows for causality
- Label events: R₁(x,1), W₂(y,3)
- Show Lock/Unlock pairs
- Mark concurrent events (no arrow)

### Raft/Paxos Questions
- Know the RPCs: RequestVote, AppendEntries
- Know when to reject (term too low, log not up-to-date)
- For Byzantine breaks: show 2 different values chosen

### Chord Lookups
- **Always show finger table** first
- **Show each hop** with index used
- Example: "At node 2, use finger[4]=22 to get closer to key 29"

### Monitor Code Analysis
- **Critical flaw**: Library monitors don't enforce locking
- **Signal-and-continue** vs **Signal-and-wait**
- Does it work for both? Usually needs `while` not `if`

### Final Checklist
✓ Name and kennitala on every page  
✓ Calculations show intermediate steps  
✓ Code references line numbers  
✓ Diagrams labeled clearly  
✓ Definitions precise (not vague)  
✓ Examples provided when helpful  

---

**END OF NOTES** - Good luck on the exam!
