== Quickstart ==

1. Choose your source. First class example: the list of processes.

 /* from <linux/sched.h> */
             extern struct task_struct init_task;

Two observations:
Since PiCO QL is a loadable kernel module it has direct access to the Linux kernel's exported data structures from the module's routines.
All that is required is to include the data structure's header file.
2. Tracking data structures is lazy;PiCO QL keeps a single reference for each data structure at the module's initialization routine (init_module). This is the purpose of pico_ql_register(void *, const char *).