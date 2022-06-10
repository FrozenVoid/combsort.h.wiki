```
Why is this version fast:
1.conditional move on modern x86 processors
outperforms fancy branchless minimum/maximum
bithacks in most of cases.
c=cnd?A:B compiles to single cmov opcode
e.g. rotating u64 temporary(A<<32,B) will be
x2.4times slower .

2.combsort is naturally in-place, without
using additional storage, allocations or
 side effects. While specialized radix 
sorts are faster in principle, combsort
provides zero-overhead interface without
counters than outperforms radix on small
arrays and always fits within a single 
cache line(i.e. always in L1 cache)
```