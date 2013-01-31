== Quickstart ==

1. Choose your source. First class example: the list of processes.
```c
             /* from <linux/sched.h> */
             extern struct task_struct init_task;
```
Two observations:
* Since PiCO QL is a loadable kernel module it has direct access to the Linux kernel's exported data structures from the module's routines.
* All that is required is to include the data structure's header file.

2. Tracking data structures is lazy;PiCO QL keeps a single reference for each data structure at the module's initialization routine (init_module). This is the purpose of pico_ql_register(void *, const char *).

```c
             /* pico_ql_procfs.c */
             #include <linux/sched.h>
             sqlite3 *db;
             pico_ql_register(&init_task, "processes");
             output = pico_ql_serve(db);
```


pico_ql_serve(sqlite3 *db) registers the virtual tables with SQLite and starts the query library service. Nothing to do about the query service that is. You can also browse the code at pico_ql_procfs.c
3. A reasonable question following from the previous point would be what is the meaning of "processes". PiCO QL requires a convention to match a data structure with its relational representation so that a fitting virtual table can be generated and so that queries that regard the virtual table map to the matched data structure. A part of the relational representation for process data structures is presented here.

<nowiki>          CREATE STRUCT VIEW Process_SV (
                       name TEXT FROM comm,
                       pid INT FROM pid,
                       tgid INT FROM tgid,
                       cred_uid INT FROM cred->uid,
                       cred_gid INT FROM cred->gid
                  )</nowiki>