**I have a quick question about the simulator. How do you decouple emulation and simulation? Do you simulate instructions in order of sequence (as most PIN-based simulators do) or order of execution? E.g. say load A is followed by load B in a basic block but load B executes before load A because of OOO and dependencies.**

**Q1: Do you simulate A before B or B before A?**

**Q2: Do you simulate memory requests immediately (e.g. putting them in**

**the cache) when you fetch them or do you have a real cycle accurate/event based mechanism, so you simulate the memory access only when it is dispatched (which may be long after its fetch time)?**

**Are the answers the same for PIN vs. trace-based?**

Q1. Scarab simulates the instructions in the order of execution. Load B will
execute before Load A. This is true for both the Execution-driven frontend and
the trace-driven frontend.

Q2. We simulate the memory access only when the instruction is dispatched, not
at instruction fetch. All levels of cache and DRAM will be accessed as it would
in a real machine. This is true for both frontends.

The longer answer:

Scarab is an "Execute-at-Fetch" style simulator. This means that the simulator
is split into two logical pieces: a functional model and a timing model. The
functional model (PIN in our case) executes all instructions before they are
passed to the timing model. The timing model then simulates the behavior of
that instruction as it flows through the out-of-order core. While the
instruction has technically already been executed by the functional model, the
timing model does not allow itself to look at the results produced by that
instruction until the values are deemed "ready".

The timing model accurately simulates the real instruction schedules generated
from instruction dependencies and the caches/DRAM are only accessed when the
LD/ST instructions are marked ready to execute. This results in the timing
model producing accurate performance numbers that reflect what would have
happened on real hardware.

Execute-at-Fetch style simulation is not new, and has the following benefits:
- Faster simulation
- Faster development of new simulator features
- Easier ability to conduct oracle studies