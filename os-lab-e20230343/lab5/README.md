# Lab 5 — Threads and Completion: individual report

- Student name/ID: Kry Menghong / e20230343
- Ubuntu username and environment: `gic-kry-menghong` on the course Ubuntu server (`i4gic-os`), workspace `~/oslab-work/lab5`
- My values (`oslab values lab5`): id_a = 2, id_b = 8, steps_a = 3, steps_b = 2
- Files: `two_workers.c`, `evidence/normal.txt`, `evidence/changed.txt`

## What I Did

| Step | My line or command | What it printed |
|---|---|---|
| The program before I added any join | `gcc -Wall -Wextra -pthread threads/two_workers.c -o threads/two_workers` then `timeout 5 ./threads/two_workers` | `main finishing`; main ended without waiting, so the workers did not get to finish (or print) their lines, and there was no report line |
| The join of worker A and the test of its return code | `rc = pthread_join(thread_a, NULL);`<br>`if (rc) { fprintf(stderr, "join A: %s\n", strerror(rc)); return 1; }` | Nothing by itself; main waits here until worker A has finished (`worker 2 finished`). `rc` is 0, so no error |
| The join of worker B and the test of its return code | `rc = pthread_join(thread_b, NULL);`<br>`if (rc) { fprintf(stderr, "join B: %s\n", strerror(rc)); return 1; }` | Nothing by itself; main waits here until worker B has finished (`worker 8 finished`). `rc` is 0, so no error |
| The report line, and where it is in the program | `printf("A result=%d B result=%d\n", a.result, b.result);` placed after both joins and before `main finishing` | `A result=6 B result=16`, then `main finishing`, `exit=0` (`evidence/normal.txt`) |
| The changed case (A 0 steps, B 1 step): my prediction and the result | Copy in `threads/changed.c`, with `struct job a` changed to 0 steps and `b` to 1 step. Prediction: A = 2 × 0 = 0, B = 8 × 1 = 8 | `A result=0 B result=8`, `exit=0` (`evidence/changed.txt`). Prediction confirmed. A worker with 0 steps still needs its join |

`oslab check lab5`: all four Core milestones PASS (builds with no warning, both workers finish first, every join's return code is checked, changed case).

## Explanation

- **What makes it safe for main to read `a.result` after the join?**
  `pthread_join` only returns when worker A has finished, so all of A's writes to `a.result` are complete and visible to main. Threads share the address space of the process, so main reads the same variable the worker wrote. After a `fork`, the child would have had its own copy instead. Before the join, A could still be running and main could read a partial value.

- **Why is the 20 ms delay in each step not a lock?**
  A delay only slows a thread down. It does not make another thread wait, does not give any thread exclusive access to data, and does not guarantee any order, because on a busy machine the timing can change. Waiting needs a join; protecting shared data needs a mutex.

- **What would change if both workers updated one shared field? (`threads/trace.csv`)**
  Each update is three steps: read, add, write. In the trace, both workers read the shared value 0 before either writes, so both write 1 and one update is lost: the final value is 1, not 2. Joining both workers afterwards does not fix this, because the overlap happens while both are running. The read-add-write would need mutual exclusion, for example a `pthread_mutex_t` locked around it. In my program each worker writes only its own `result`, so there is no shared update.

## What My Tests Do Not Prove

Passing runs only show the program worked with that timing. A missing join or a race can still give the right numbers by luck many times (my `nojoin` copy printed `B result=16` three times without B's join), so correctness comes from the design: a join before every read and a lock around every shared update.

## Plus / Challenge

- **Plus (`threads/nojoin.c`, B's join deleted):** all 3 runs printed `A result=6 B result=16` and `exit=0`. That is luck: B (2 steps, about 40 ms) finished before A (3 steps, about 60 ms), so B was already done while main waited in A's join. If B were slower than A, or the machine busy, main could read `b.result` early and print 0 or 8. Only B's join guarantees the full value.
- **Challenge (`threads/trace.csv`):** the shared value starts at 0. Both workers read 0 before either writes it back, so both write 1. The final value is 1, not 2. The problem is the line where the second worker reads before the first worker's write: `<line from trace.csv>`.
