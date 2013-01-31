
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

4. Finally, a virtual table requires information about the mapped data structure, essentially its programming language type and if it is a multi-element data structure like an array or a linked list a way for traversing it. To provide this information for the list of processes we would write:

<nowiki>                  CREATE VIRTUAL TABLE Process_VT
                  USING STRUCT VIEW Process_SV
                  WITH REGISTERED C NAME processes
                  WITH REGISTERED C TYPE struct task_struct *
                  USING LOOP list_for_each_entry_rcu(iter, &base->tasks, tasks)</nowiki>

The USING LOOP directive leverages a defined macro of the Linux kernel (<linux/list.h></linux/list.h>) for traversing Linux kernel's extensively used linked lists. PiCO QL evaluates it by substituting references to base with an appropriate variable instantiation; references to iter denote the iterator. The virtual table definition links all essential elements for a working virtual table.

5. All struct view and virtual table definitions are located in pico_ql_dsl.sql. As an exercise try to add a column to the process virtual table, which is already represented. Then you can re-compile the module to include the newly-added column and load the module to use the column in SQL queries. Here are available Usage instructions. 

Happy hacking!

== More advanced probes ==

== Even more advanced probes ==

=== Performance counters ===