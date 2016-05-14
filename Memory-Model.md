# The fact

There are 1 PPU and 6 SPU. One PPU can have two hardware threads.

User memory model is a flat 32-bit addressing space.

There is only one process.

The host has also only one process and so only one 64-bit virtual space.

A _virtual space_ is a virtual region allocated in the 64-bit host virtual space to emulate the guest virtual space. Since guest processors have their own hardware register for virtual memory table, they may have subtly different virtual spaces while sharing a lot of pages through common segments.

# But some questions remain

1. Does PPE hardware threads really share the same virtual space? if so, they could share the same allocated 32-bit wide virtual memory. If not, we need to allocate two virtual spaces and try to share the pages from a common mapping object.

2. Do the 6 SPUs really share the same virtual space with PPU? I remember there are some segments which are specific to SPU or to PPU. So I would expect a different virtual space between PPU and SPU to map their differences properly while sharing the pages from a common mapping object.

3. Do the 6 SPUs really share the same virtual space between them? if not, I would expect a different virtual space between them to map differences properly while sharing the pages from a common mapping object.
    
# Solution

**First case**: all processors have their own virtual space because they all have at least a specific segment. 8 x 32-bit virtual spaces allocated in a 64-bit host virtual space and a big mapping object containing all the segments for all processors. Access to guest memory is done through a dedicated host register with a different base address for each processor.

**Second case**: Both PPU threads can share the same virtual space: 7 x 32-bit virtual spaces allocated in a 64-bit host virtual space and a big mapping object containing all the segment for all processors. Access to guest memory is done through a dedicated host register with the same base address for each PPU threads and a different base address for each SPU.

**Third case**: Both PPU threads can share the same virtual space and all SPUs can share another same virtual space: 2 x 32-bit virtual spaces allocated in a 64-bit host virtual space and a big mapping object containing all the segment for all processors. Access to guest memory is done through a dedicated host register with the same base address for each PPU threads and another same base address for each SPU.

**Fourth case**: Both PPU threads and all SPUs can share the same virtual space: 1 x 32-bit virtual spaces allocated in a 64-bit host virtual space and a big mapping object containing all the segment for all processors. Access to guest memory is done through a dedicated host register with the same base address for each processor.


