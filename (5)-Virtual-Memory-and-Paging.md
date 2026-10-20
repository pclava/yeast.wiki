Part of isolating each process from the others is having each process think it’s touching the same memory addresses. This also makes compilation easier, as the compiler can know in advance where the code and data will be placed.

To accomplish this, we virtualize the memory. Every process touches *virtual* memory using *virtual* addresses. The hardware and kernel need to work together to map each address in *virtual* memory to a corresponding address in *physical* memory.

The first thing we do is split memory into *pages*. These are fixed-size blocks in which memory is always handed out. A *page* refers to a block of *virtual* memory. Pages are allocated to *frames* of the same size in *physical* memory. In yeast, pages/frames are 4096 bytes (0x1000 in hexadecimal).

Memory addresses are 32-bit. Since all user-space addresses have the top bit set to 0, we can assume that virtualized memory uses 31-bit addresses. We divide a virtual address into a *page offset* and a *virtual page number*. The page offset is the lower part of the address and must have enough bits to represent any address within a page. For a 4096 (2^12) page, this is 12 bits. Page offsets do not change in translation. The remaining 19 high bits are the virtual page number. These will get translated to a frame, whose *physical frame number* is also 19 bits.

```
[ X ]---[ VIRTUAL PAGE NUMBER ]---[ PAGE OFFSET ]
31  30  29                 12     11            0

[ X ]---[ PHYSICAL FRAME NUMBER ]---[ PAGE OFFSET ]
31  30  29                     12   11            0
```

## The Hardware’s Job
MIPS uses a **translation look-aside buffer (TLB)**. Unlike other architectures, the hardware *only* checks the TLB. That is, when a memory instruction references a virtual address in user space, the TLB is checked for a mapping to physical memory. If it exists (is valid), it will perform the memory instruction with the physical address. Otherwise, it raises an exception for the kernel to handle.

> In other architectures, on a TLB miss, the hardware walks the page table. In MIPS, the page table is purely operated by the kernel and is invisible to the hardware. The hardware *only* knows about the TLB. 

The TLB is a fixed-sized table of TLB entries. The MIPS TLB is unique in that each entry stores the mapping for two consecutive pages. That is, if the TLB has an entry for page 2n, we know it also has the entry for 2n+1, regardless of whether this entry is valid, and vice versa.

Each TLB entry contains:
- VPN2: the low, even page number
- ASID: the ID of the process to which this mapping belongs
- page0: the page table entry for the low, even page
- page1: the page table entry for the high, odd page (whose VPN is VPN2+1).

The kernel cannot communicate directly with the TLB. Instead, inside coprocessor 0 there are 4 registers:

- EntryHi: contains VPN2 and ASID (ASID will always be set to the currently running process, meaning any code can check it at any time to get this information)
- EntryLo0: the page table entry for page0
- EntryLo1: the page table entry for page1
- Index: the index in the TLB for `tlbwi` and `tlbr` instructions

The kernel then issues the `tlbwi` instruction to write from these registers and `tlbr` to read into them.

## The Kernel’s Job
The TLB can raise three exceptions:
- TLB_MOD: a store occurs on a valid but clean entry
- TLBL_MISS: a load instruction could not find a valid entry in the TLB
- TLBS_MISS: a store instruction could not find a valid entry in the TLB

When a miss exception happens, the kernel needs to provide the translation to the TLB. The virtual address associated with these exceptions is placed in the `vaddr` register by the hardware.

For each process, the kernel keeps a **page table**. A page table’s job, fundamentally, is to map a physical frame to every virtual page. The implementation of this can vary a lot.

In yeast, the page table is a linear array with 2^19 entries (one for each virtual page number). A page table entry is a word of memory which consists of:
- PFN: the physical frame number
- dirty: a flag, whether the page has been written to
- valid: a flag, whether this mapping exists/is being used

Each process has its own page table! This means yeast needs room for 64 page tables. These are stored sequentially in kernel data (they are huge!)

> yeast uses a rather naïve page table system for simplicity. In real kernels, the page table uses a recursive tree structure, and page table directories are virtualized themselves, allocated only when a page is needed from that directory.

To provide the translation to the TLB, the kernel needs to look in the page table. If the entry is valid, the kernel writes the entry to the TLB, as well as the entry for the adjacent virtual page (either n-1 or n+1).

If it is invalid, the kernel needs to make the mapping. This is discussed in **Physical Memory Allocation**. Once that is done, the same process occurs to write the entry to the TLB.

> Note: physical memory will sometimes not be able to hold every process’s virtual memory. A real operating system would use *swap pages* to store some pages on disk and free up physical memory. yeast does not do this, and the kernel will panic if it runs out of memory.

## Representation in code
The TLB and page tables are handled in `vm.c` and `vm.h`:

```c
// in vm.h
struct page_table {
    uint32_t pages[PAGE_COUNT]; // There are 2^19 (0x80000) virtual pages
};

// List of all page tables
extern struct page_table *page_tables;

// in vm.c
struct page_table *page_tables = (struct page_table *)PAGETABLE0;
```

In memory, page table entries are 32-bit words, with the flags occupying the bottom 6 bits and the frame number following.

For readability, the kernel decodes these entries into the `PTE` structure:

```c
struct PTE {
    uint32_t PFN;
    bool dirty;
    bool valid;
};
```

> NOTE: There are two ways of keeping frame/page numbers. We can keep them where they’d be in a real memory address (that is, with the bottom 12 bits as 0 or undefined), or we can shift them down to be more like an index. yeast keeps all frame/page numbers in the unshifted form. If they are needed as an index, such as to index the page table, they must be shifted down.

TLB entries are kept in the `TLBEntry` structure:

```c
struct TLBEntry {
    uint32_t VPN2;
    uint32_t ASID;      // Associated process
    struct PTE page0;   // Mapping of lower (even) page
    struct PTE page1;   // Mapping of upper (odd) page
};
```

The `tlb_read/write_entry` functions provide easy communication between `TLBEntry` structs and the real TLB and abstract away the intermediate registers.

## Physical Memory Allocation
When the kernel must map a page to a frame, it needs to find an unused frame in physical memory. `kalloc` provides the interface for all physical memory management. `kalloc` is not my code, and was taken from xv6!

`kalloc` keeps track of free physical memory in a linked list. Each pointer to the next frame is stored inside the free frame itself, which we can do safely since the frame is not being used, as long as we update the pointers before giving the frame to a process.

`kinit()` must be called during the kernel’s initialization to initialize this freelist.

The two key functions in `kalloc` are `kalloc` and `kfree`. `kalloc` straightforwardly picks the head of the linked list, updates the pointers, and returns the frame’s address. Let’s look at `kfree`:

```c
void kfree(void *pa) {
    struct run *r;

    if (((uint32_t)pa % PAGE_SIZE) != 0 || (uint32_t)pa < UMEM_START || (uint32_t)pa > UMEM_LIMIT)
        panic("kfree");

    pa += UMEM_ALIASDIFF;
    r = (struct run *)pa;

    r->next = kmem.freelist;

    kmem.freelist = r;
}

```

The way we organized free memory becomes very useful here. Because we store list entries within the frames themselves, we can get the corresponding list entry in constant time. All we do is cast the (physical) address to a *run* (entry in the freelist). To add it to the list, we take advantage of the fact that we don’t care about the order of the list, and we simply insert our new frame at the head.

> Note on usage: to bypass address translation, the kernel uses aliased memory (see **Kernel Organization**). Importantly, the functions in `kalloc` expect un-aliased addresses and perform the aliasing themselves, so as to abstract away the use of aliased memory.

## Example: following a memory operation
Let’s see how a new store instruction gets the data into physical memory.

At first, the user program issues a store instruction to an address in user memory (such as the stack). This is a virtual address. 

The hardware will check the TLB. It looks for an entry with the same virtual page number as the instruction and the same ASID as the one currently on the CPU. Suppose such an entry does not exist: the hardware issues a `TLBS_MISS` exception.

By now we know how exceptions are handled. We end up in `usertrap` calling `tlb_store_miss`.

In `tlb_store_miss` (`vm.c`):

```c
void tlb_store_miss() {
    const uint32_t vaddr = get_vaddr();
    const uint32_t vpn = vaddr & (~0xFFF);
    const unsigned char asid = get_asid();

    uint32_t x = pte_lookup(asid, vpn);
    struct PTE pte;
    pte_decode(&pte, x);
    if (!pte.valid) {
        alloc_page(&pte, asid, vpn);
    }

    // Write new entry to TLB
    const uint32_t index = find_index(vpn);
    struct TLBEntry entry;
    entry.VPN2 = vpn;
    entry.ASID = asid;
    if ((vpn >> 12) % 2 == 0) {
        entry.page0 = pte;
        pte_decode(&entry.page1, pte_lookup(asid, vpn+0x1000));
    }
    else {
        entry.page1 = pte;
        pte_decode(&entry.page0, pte_lookup(asid, vpn-0x1000));
    }

    tlb_write_entry(index, &entry);

}
```

The first step is to check the page table for this entry. To do this, we read `vaddr` for the address that failed, mask out the page offset bits, and get the ID of the currently running process. We use this information to look up the entry in the page table.

```c
uint32_t pte_lookup(const unsigned char proc, const uint32_t VPN) {
    const struct page_table *pt = &page_tables[proc];
    return pt->pages[VPN >> PAGE_OFFSET];
}
```

In `pte_lookup`, we get the page table for this process, convert the VPN to an index, and read the entry at that index.

Back in `tlb_store_miss`, we check if the page is valid; that is, whether the mapping exists. Suppose it does not, and we are writing to a new page. We call `alloc_page`:

```c
void alloc_page(struct PTE *pte, const unsigned char asid, const uint32_t vpn) {
    // Find physical frame
    void *addr = kalloc();

    // Fill in page
    pte->PFN = (uint32_t)addr;
    pte->valid = true;
    pte->dirty = false;

    // Write to page table
    pte_write(pte, asid, vpn);

    // Increment process page count
    struct proc *p = getproc();
    p->pages++;
}
```

`alloc_page` first calls `kalloc` to grab a frame from physical memory. It uses that to set the page table entry and write it to the page table. When a page is first allocated, we mark it valid and clean. As a bit of housekeeping, we also increment the counter of pages held by this process.

Back in `tlb_store_miss`, we now have a valid page table entry for this address and must put it in the TLB.

> Note: in a real TLB, entries are placed wherever there is room, and the TLB must be probed to find an address. Out of sheer laziness, yeast makes the index of entries deterministic by using a hashing function on the VPN and ASID. See `find_index`.

We create a new TLB entry and populate it with the data from the PTE. If the page is even, we need to fetch the entry from the odd page after it, and if the page is odd, we need to fetch the entry from the even page before it. We don’t care if these entries are valid or not.

Finally, we can write this entry to the TLB. We will then return to `usertrap`, which will *not* advance the program counter. When control returns to the user, it will thus retry the store instruction, and this time, the TLB will see the entry we just wrote and the store will go through.

