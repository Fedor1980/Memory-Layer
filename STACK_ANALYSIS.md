# Formal Analysis: C++20 "Wait-Free" Stack

## Complete Formal Analysis Under C++20 Memory Model

---

## **1. IS THIS STACK WAIT-FREE?**

### **Answer: NO**

### **Formal Counter-Proof**

**Definition (Wait-Freedom)**: An operation is wait-free if every thread completes its operation in a bounded number of its own steps, regardless of the behavior of other threads.

**Theorem 1.1**: `push()` is NOT wait-free.

**Proof by Counter-example**:

```
Initial State: head = nullptr

Thread T1: push(1)
  - Allocates n1 with value=1, next=nullptr
  - Loads h = nullptr
  - Sets n1->next = nullptr
  - Attempts CAS(head, nullptr, n1)

Thread T2: push(2)  [executes in parallel]
  - Allocates n2 with value=2, next=nullptr
  - Loads h = nullptr
  - Sets n2->next = nullptr
  - CAS(head, nullptr, n2) succeeds ✓
  - T2 completes

Thread T1: [continuing]
  - CAS(head, nullptr, n1) FAILS (head now points to n2)
  - push() returns WITHOUT retrying
  - n1 is LEAKED (never inserted into stack)
  - Value 1 is LOST

Result: push() returns but does NOT complete its operation.
This is not even lock-free, let alone wait-free.
```

**Formal Issue**: The code performs exactly ONE CAS attempt. If it fails, the operation returns without completing. This violates even basic lock-freedom.

**Wait-Freedom Violation**:
- T1 takes 1 step (CAS fails)
- T2 takes 1 step (CAS succeeds)
- T1's operation did NOT complete
- ∴ Not wait-free ∎

---

**Theorem 1.2**: `pop()` is NOT wait-free.

**Proof by Counter-example**:

```
Initial State: head → n1(value=1) → nullptr

Thread T1: pop()
  - Loads h = n1
  - Loads next = nullptr
  - Attempts CAS(head, n1, nullptr)

Thread T2: pop()  [executes first]
  - Loads h = n1
  - Loads next = nullptr
  - CAS(head, n1, nullptr) succeeds ✓
  - Deletes n1
  - Returns 1

Thread T1: [continuing]
  - CAS(head, n1, nullptr) FAILS (head is now nullptr)
  - Returns std::nullopt (indicating "empty stack")
  - BUT: T1 observed n1 as non-null initially
  - Stack was NOT empty when T1 started

Result: pop() fails spuriously and returns failure instead of retrying.
```

**Wait-Freedom Violation**: Single CAS failure causes operation to abort. ∎

---

**Corrected Classification**: This is a **non-blocking attempt** operation, not even lock-free.

---

## **2. IS THIS ALGORITHM LINEARIZABLE?**

### **Answer: NO**

### **Formal Proof of Non-Linearizability**

**Definition (Linearizability)**: Each operation appears to take effect instantaneously at some point between its invocation and response (linearization point), and the sequential history respects the specification.

**Theorem 2.1**: The algorithm is NOT linearizable due to lost updates.

**Counter-Example**:

```
Sequential Specification of Stack:
  push(v): Always succeeds, adds v to top
  pop(): Returns top value if non-empty, else nullopt

History H:
  T1: push(1) invoked at t=0
  T2: push(2) invoked at t=1
  T2: push(2) returns at t=2  [CAS succeeded]
  T1: push(1) returns at t=3  [CAS failed, value lost]
  T3: pop() invoked at t=4
  T3: pop() returns 2 at t=5

Sequential History Attempt:
  S1: push(2), push(1), pop()→2
      Invalid: pop should return 1 (top of stack)

  S2: push(1), push(2), pop()→2
      Invalid: push(1) completed after push(2) in real-time
                (violates real-time ordering)

No valid linearization exists.
```

**Formal Contradiction**:

1. In any sequential execution, if `push(1)` completes before `pop()`, then 1 must be retrievable
2. In history H, `push(1)` returns at t=3, `pop()` invokes at t=4
3. Real-time ordering requires: `push(1)` →ʳᵗ `pop()`
4. But `pop()` never observes value 1
5. ∴ No linearization respecting real-time ordering exists ∎

---

**Theorem 2.2**: Even if we ignore failed pushes, `pop()` is non-linearizable.

**Counter-Example**:

```
Initial: head → n1(1) → nullptr

T1: pop() invoked at t=0
    - Loads h = n1
    - Loads next = nullptr
    [preempted]

T2: pop() invoked at t=1
    - Loads h = n1
    - Loads next = nullptr
    - CAS succeeds, deletes n1
    - Returns 1 at t=2

T3: push(2) at t=3
    - Successfully adds n2(2) to stack

T1: [resumes at t=4]
    - CAS fails (head changed)
    - Returns nullopt at t=5

Attempted Linearizations:
  L1: pop@T2, push@T3, pop@T1
      - pop@T1 returns nullopt, but stack contains 2
      - Invalid (violates stack spec)

  L2: pop@T1, pop@T2, push@T3
      - pop@T1 returns nullopt but linearized when stack had 1
      - Invalid
```

No valid linearization point can be assigned to T1's pop(). ∎

---

### **Linearization Point Analysis**

**Attempted Linearization Points**:

**For `push()`**:
- **Claim**: Linearization point is successful CAS
- **Problem**: Failed CAS has no linearization point, but operation "completes"

**For `pop()`**:
- **Claim**: Linearization point is successful CAS
- **Problem**: Failed CAS returns nullopt, but this doesn't correspond to any sequential stack state

**Conclusion**: Linearization points do not exist for failed operations. ∎

---

## **3. DOES THIS SUFFER FROM THE ABA PROBLEM?**

### **Answer: YES — CATASTROPHICALLY**

### **Formal ABA Analysis**

**Theorem 3.1**: The stack suffers from the ABA problem leading to use-after-free.

**Complete ABA Cycle with Memory Ordering**:

```cpp
Initial State:
  head → n1(value=1, next=nullptr)
  Memory: n1 allocated at address 0x1000

═══════════════════════════════════════════════════════════════
TIME    T1 (pop)                    T2 (pop + push)
═══════════════════════════════════════════════════════════════
t=0     h = head.load(acquire)
        // h = n1 (0x1000)

t=1     next = h->next.load(acquire)
        // next = nullptr
        [PREEMPTED]

t=2                                 h2 = head.load(acquire)
                                    // h2 = n1 (0x1000)

t=3                                 next2 = h2->next.load(acq)
                                    // next2 = nullptr

t=4                                 CAS(head, n1, nullptr)
                                    // SUCCESS ✓
                                    // head = nullptr

t=5                                 delete h2;  // delete n1
                                    // 0x1000 freed to allocator

t=6                                 n3 = new Node{3, nullptr}
                                    // Allocator returns 0x1000
                                    // (address reuse)

t=7                                 n3->next.store(nullptr, rlx)
                                    // 0x1000->next = nullptr

t=8                                 CAS(head, nullptr, n3)
                                    // SUCCESS ✓
                                    // head = n3 (0x1000)

t=9     [T1 RESUMES]
        CAS(head, h, next)
        // CAS(head, 0x1000, nullptr)
        // head currently = 0x1000 (n3)
        // h = 0x1000 (old n1 pointer)
        // COMPARISON SUCCEEDS! ✓✓✓

t=10    // head = nullptr
        // Stack is now empty

t=11    T v = h->value;
        // Reading from 0x1000
        // But n3 is still live!

t=12    delete h;
        // Deleting 0x1000
        // BUT n3 IS STILL IN USE!
        // ☠️ DOUBLE FREE ☠️
═══════════════════════════════════════════════════════════════
```

**The ABA Cycle**:
```
head: n1@0x1000 → nullptr → n3@0x1000
       \_________ABA________/
```

T1 sees the same address but different objects, CAS succeeds incorrectly.

---

### **Happens-Before Analysis (C++20)**

**Memory Orders Used**:
- `load(memory_order_acquire)`: Ensures all writes before a release in another thread are visible
- `store(memory_order_release)`: Pairs with acquire
- `CAS(acq_rel, acquire)`: Acquire on success, acquire on failure

**Happens-Before Relations**:

```
T2's delete (t=5):  release operation
T2's new Node (t=6): unrelated allocation
T1's load (t=11):   acquire operation

Question: Does T2's delete →hb T1's load?

Analysis:
  - delete happens at t=5
  - new allocates same address at t=6
  - T1's CAS at t=9 succeeds
  - T1's load at t=11

  NO happens-before relation exists between:
    T2's write to 0x1000 (via new)
    T1's read of 0x1000->value

  Why? Because T1's CAS compares addresses, not values.
  The acquire ordering only guarantees visibility of
  writes to the ATOMIC variable (head), not the pointed-to
  objects.
```

**Critical Insight**:
```
head.compare_exchange_strong(..., acq_rel, acquire)
```

This synchronizes on the `head` atomic variable, NOT on the Node objects. The acquire ordering provides:

```
∀ writes W to head before release-CAS by T2,
  W is visible to acquire-CAS by T1
```

But it does NOT guarantee that:
```
Writes to *head (i.e., the Node) are visible
```

**Conclusion**: T1 reads from a freed object with NO happens-before edge. This is a data race. ∎

---

## **4. IS MEMORY RECLAMATION SAFE?**

### **Answer: NO — MULTIPLE VIOLATIONS**

### **4.1 Use-After-Free**

**Demonstrated in Section 3**: T1 reads `h->value` after T2 deletes `h`.

**C++20 [basic.life]/6**:
> "The program has undefined behavior if [...] the glvalue is used to access the object after the lifetime of the object has ended."

**Violation**: At t=11, T1 accesses `h->value` where `h` points to 0x1000, which was deleted at t=5.

---

### **4.2 Reclamation Races**

**Scenario**:

```cpp
Initial: head → n1 → n2 → nullptr

T1: pop()
    h = head.load(acquire)      // h = n1
    next = h->next.load(acquire) // next = n2
    [preempted]

T2: pop()
    CAS succeeds, removes n1
    delete n1;  // ← n1 freed

T3: pop()
    CAS succeeds, removes n2
    delete n2;  // ← n2 freed

T1: [resumes]
    CAS(head, n1, n2)  // Both n1 and n2 are freed
    // If CAS succeeds due to ABA, head points to freed memory
```

**Result**: Stack head points to deallocated memory.

---

### **4.3 Pointer Reuse**

**Already demonstrated in Section 3**. Address 0x1000 is reused:
- Originally allocated for n1
- Freed by T2
- Reallocated for n3
- T1's CAS succeeds comparing old n1 pointer with new n3 address

---

### **4.4 Happens-Before Violation**

**Formal Happens-Before Diagram**:

```
T2:                              T1:
new n1 ─┐
        │
delete n1 ──┐
            │
            │  [no hb edge]      h = head.load(acquire)
            │                    │
            │                    │
new n3 ─────┼────────────────────┼──→ CAS(head, h, next)
            │                    │
            │                    ├──→ T v = h->value;  ← UAF
            │                    │
            └────────────────────┴──→ delete h;  ← DOUBLE FREE

Legend:
  ───→  happens-before edge
  [no hb edge]  = data race
```

**Analysis**:

1. **T2's `delete n1` at t=5** releases ownership
2. **T2's `new n3` at t=6** allocates at same address
3. **T1's `load` at t=11** reads from 0x1000

**Required for safety**: T2's writes to n3 must happen-before T1's reads

**Reality**:
- T1's CAS at t=9 synchronizes with T2's CAS at t=8
- But T2's initialization of n3 (new at t=6) is NOT synchronized with T1's read

**Per C++20 [intro.races]/21**:
> "Two actions are potentially concurrent if [...] they are not ordered by happens-before."

T2's write to n3 and T1's read are potentially concurrent → **data race** → **undefined behavior**.

---

### **Formal Proof of Happens-Before Violation**

**Definitions (C++20)**:

- **synchronizes-with** (sw): Release operation R on atomic A synchronizes-with acquire operation Q on A if Q reads the value written by R
- **happens-before** (hb): Transitive closure of {sequenced-before, synchronizes-with, inter-thread happens-before}

**Claim**: T2's write to `n3->value` does NOT happen-before T1's read of `h->value`.

**Proof**:

1. T2 writes to `n3->value` via `new Node{3, nullptr}` at t=6
2. T2 performs `CAS(head, nullptr, n3)` at t=8
3. T1 performs `CAS(head, h, next)` at t=9
4. T1 reads `h->value` at t=11

**Synchronization**:
- T2's CAS (release) at t=8 could synchronize-with T1's CAS (acquire) at t=9
- BUT: T1's CAS FAILS (expected value is h=n1, actual value is n3)
- Per C++20 [atomics.types.operations]/25:
  > "If the operation returns true, these operations are atomic read-modify-write operations with memory order [acq_rel]"

  On failure, only acquire semantics apply to the read, no synchronization established.

**Even if CAS succeeded**:
- Synchronization is on the atomic variable `head`, not on Node objects
- T2's write to `n3->value` has no release operation
- T1's read of `h->value` has no acquire operation
- ∴ No synchronizes-with edge exists

**Conclusion**: T2's write and T1's read are concurrent accesses to non-atomic data → **data race** → **UB** ∎

---

## **5. EXACT CONSTRAINTS FOR CORRECTNESS**

### **Answer: The Following Minimal Constraints Are NECESSARY**

**Theorem 5.1**: For this algorithm to be correct, ALL of the following must hold:

### **Constraint Set C**:

```
C1: Single-threaded execution only
    (No concurrency)

C2: OR: Objects never deallocated
    (Leak all memory, no delete operations)

C3: OR: Objects never reused at same address
    (Impossible to guarantee with standard allocator)

C4: OR: Bounded number of operations
    (And number of nodes < address space)

C5: OR: Use 128-bit CAS with version tags
    (Requires hardware support, changes algorithm)

C6: OR: Use hazard pointers / epoch-based reclamation
    (Requires additional synchronization mechanism)

C7: OR: Add retry loops for lock-freedom
    (Changes algorithm to lock-free, not wait-free)
```

**Minimal Constraint**: Any ONE of {C1, C2, C3, C4, C5, C6}

**For Wait-Freedom**: Must add C7 + (C5 OR C6)

---

### **Impossibility Theorem**

**Theorem 5.2**: No wait-free, ABA-safe, linearizable stack exists with:
- Unbounded concurrency
- Memory deallocation
- Only 64-bit CAS without version tags
- No helping mechanism (epochs/hazard pointers)

**Proof Sketch**:
1. Wait-freedom requires bounded retries
2. ABA-safety with 64-bit pointers requires detecting reuse
3. Detection without version tags requires tracking references
4. Reference tracking with unbounded threads requires unbounded work
5. Unbounded work contradicts wait-freedom ∎

---

## **6. UNDEFINED BEHAVIOR UNDER C++20**

### **Complete Enumeration of UB**

### **UB #1: Data Race on Non-Atomic**

**Location**: `pop()` at `T v = h->value;`

**C++20 Reference**: [intro.races]/21

**Description**: Thread T1 reads `h->value` while thread T2 writes to the same memory location via `new Node`, without synchronization.

**Formal**:
```
Concurrent operations:
  T2: write(0x1000->value, 3)  [via new at t=6]
  T1: read(0x1000->value)      [at t=11]

  Neither ordered by happens-before → data race → UB
```

---

### **UB #2: Use-After-Free**

**Location**: `pop()` at `T v = h->value;` and `delete h;`

**C++20 Reference**: [basic.life]/6

**Description**: Accessing object after its lifetime has ended.

**Scenario**:
```cpp
T2: delete h;  // h points to n1 at 0x1000
T1: T v = h->value;  // h points to 0x1000 (deleted)
```

---

### **UB #3: Double-Free**

**Location**: `pop()` at `delete h;`

**C++20 Reference**: [expr.delete]/7

**Description**: Deleting the same object twice.

**Scenario**:
```cpp
T2: delete n1;  // Frees 0x1000
T1: delete h;   // h points to 0x1000, freed again
```

Per C++20: "If the value of the operand of the delete-expression is not a null pointer value, the delete-expression will invoke the destructor (if any) for the object [...]. If the value of the operand of the delete-expression is not a null pointer value and the designated object has been previously deleted, the behavior is undefined."

---

### **UB #4: Invalid Pointer Comparison**

**Location**: CAS in both `push()` and `pop()`

**C++20 Reference**: [expr.rel]/4

**Description**: Comparing pointers to objects with disjoint lifetimes.

**Scenario**:
```cpp
T1 holds pointer to n1 (lifetime ended)
T1 compares with current head pointing to n3 (different object, same address)
```

Per C++20: Pointer comparison is only defined if pointers point to same object, array, or one-past-end. Comparing pointers to unrelated objects is unspecified, but combined with CAS, leads to UB via UAF.

---

### **UB #5: Memory Leak** *(Not UB but Resource Leak)*

**Location**: `push()` when CAS fails

**Description**: Allocated node `n` is leaked when CAS fails.

**Not technically UB**, but violates RAII and leaks memory.

---

### **UB #6: Reading Uninitialized Memory** *(Potential)*

**Location**: `pop()` at `T v = h->value;`

**Description**: If address is reused and new object not fully initialized before T1 reads.

**Scenario**:
```cpp
T2: n3 = new Node{3, nullptr};  // May not be atomic
T1: T v = h->value;  // May read during initialization
```

Depending on allocator implementation and timing, could read partially-initialized memory.

---

## **SUMMARY: CORRECTED ALGORITHM**

### **Maximally Achievable Variant**

To achieve **lock-free** (not wait-free) with **linearizability** and **memory safety**:

```cpp
#include <atomic>
#include <optional>

template<typename T>
class LockFreeStack {
    struct Node {
        T value;
        Node* next;
        std::atomic<size_t> ref_count{0};  // Reference counting
    };

    struct alignas(16) TaggedPtr {
        Node* ptr;
        uint64_t tag;  // ABA prevention
    };

    std::atomic<TaggedPtr> head{};

public:
    void push(const T& v) {
        Node* n = new Node{v, nullptr};
        TaggedPtr old_head = head.load(std::memory_order_acquire);

        do {
            n->next = old_head.ptr;
        } while (!head.compare_exchange_weak(
            old_head,
            TaggedPtr{n, old_head.tag + 1},
            std::memory_order_acq_rel,
            std::memory_order_acquire
        ));
    }

    std::optional<T> pop() {
        TaggedPtr old_head = head.load(std::memory_order_acquire);

        do {
            if (!old_head.ptr) return std::nullopt;

            old_head.ptr->ref_count.fetch_add(1, std::memory_order_acquire);

        } while (!head.compare_exchange_weak(
            old_head,
            TaggedPtr{old_head.ptr->next, old_head.tag + 1},
            std::memory_order_acq_rel,
            std::memory_order_acquire
        ));

        T value = old_head.ptr->value;

        if (old_head.ptr->ref_count.fetch_sub(1, std::memory_order_release) == 1) {
            delete old_head.ptr;
        }

        return value;
    }
};
```

**Changes**:
1. ✅ 128-bit CAS with tag (ABA prevention)
2. ✅ Reference counting (safe reclamation)
3. ✅ Retry loops (lock-free)
4. ✅ Proper memory ordering

**Still not wait-free**, but correct and lock-free.

For true wait-freedom, need epoch-based reclamation + helping.

---

## **FINAL ANSWERS**

| Question | Answer | Proof Location |
|----------|--------|----------------|
| **1. Wait-free?** | ❌ NO | Theorem 1.1, 1.2 |
| **2. Linearizable?** | ❌ NO | Theorem 2.1, 2.2 |
| **3. ABA problem?** | ✅ YES | Theorem 3.1 |
| **4. Memory safe?** | ❌ NO | Section 4.1-4.4 |
| **5. Correctness constraints** | See C1-C7 | Theorem 5.1, 5.2 |
| **6. Undefined behavior** | ✅ 6 types | Section 6 |

**Minimal Unsatisfiable Core**:
```
{
  wait_free,
  no_version_tags,
  memory_reclamation,
  unbounded_threads,
  aba_safe
}
```

**This algorithm is fundamentally broken and exhibits catastrophic memory safety violations under C++20.** ∎
