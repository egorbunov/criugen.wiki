For now we have chosen the same approach for virtual memory (VM) restoration as [CRIU's approach](https://criu.org/Category:Memory), but adjusted to generator-interpreter architecture. So this page briefly describes which steps are taken to accomplish VM restoration.

## Problems

Problems are the same as described by CRIU wiki.

* Because target process (which user want to restore) is created from interpreter process (interpreter morphs into target) we can't just map desired mappings, because they may intersect with interpreter mappings and also we can't just unmap code VMA (program will crash during returning from system call)
    - We decided to use the same solution as CRIU --> restorer blob, which mapped into interpreter address space
* *Copy on write* (COW) mappings, especially `PRIVATE ANON` mappings must be mmaped before forking not to increase memory usage of application. *Backed by file private mappings* are not that special, because pages are loaded on demand from disk, so we just need to fill changed pages during restore

## What generator should do and what should't?

Generator step is completely separated from interpreter step and latter may be performed any time after restore program generation. So generator can't rely on interpreter virtual memory areas. So it seems OK for interpreter to decide where to pre-map (COW-mappings, if needed), where to put restorer blob and all that. Instead, generator can tell to interpreter (with help of commands), which VMA's target process needs, also it should setup all other structures, which are necessary for creating VMA and it must ensure right sequence of this actions.

## Command sequence

* register mapping (assign id to each)
* determine and premap COW-mappings for each process in tree
* open shared mem files 
* send shared mem fd's between processes if needed
* tell interpreter process to enter last stage (blob injection)
* mmap or remap

