# ChipRAM heap

The [[BLTUTIL ROM|BLTUTIL ROM]] maintains a heap from which memory can be allocated in the ChipRAM address space.

Memory can be allocated from the heap using the [[OSWORD 99|BLTUTIL:API#osword-99-op10-allocate-chip-ram-from-heap]] call.

The following \*commands also use the heap:
* [[\*BLHINF|COMMAND:BLHINF]] - show heap usage
* [[\*BLSAMLD|COMMAND:BLSAMLD]] - load a sound sample to the heap
* [[\*BLSAMCLR|COMMAND:BLSAMCLR]] - remove a sound sample from the heap

The heap grows downwards in memory from the top of ChipRAM the top of user RAM can be found with an OSWORD 99 call.

