# Welcome to the uC-OS2-SMP wiki!

This repository is **NOT** an official realease of **µC/OS-II**.

As said in the _About_ section, it is a **personnal** attempt to upgrade **µC/OS-II** to symmetric multiprocessing (SMP) model on multicore CPUs.

The following roadmap is anticipated:
* [X] OSPrioCur and OSTCBCur should become arrays, indexed by the Core number
* [ ] OSStartHighRdy shall be remastered to start one task per core
* [ ] Running tasks shall be removed from "Ready" list to allow determining next "Highest Ready" task
* [ ] Scheduler shall be runned up to once per core

Idle task management, several possibilities (not chosen yet):
* [ ] There is one "instance" of the Idle Task per core, in which case the Stat task can compute the CPU load on each core.
* [ ] Idle task runs only on core 0. Other core are paused when they attempt to switch to Idle task.
* [ ] Idle task is disabled in multicore. Any core is just paused when it attempts to switch to Idle task.

Feel free to discuss these items in the Discussion section.