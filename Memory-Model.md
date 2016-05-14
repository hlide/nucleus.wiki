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
    
# Possible cases

**First case**: all processors have their own virtual space because they all have at least a specific segment. 8 x 32-bit virtual spaces allocated in a 64-bit host virtual space and a big mapping object containing all the segments for all processors. Access to guest memory is done through a dedicated host register with a different base address for each processor.

**Second case**: Both PPU threads can share the same virtual space: 7 x 32-bit virtual spaces allocated in a 64-bit host virtual space and a big mapping object containing all the segment for all processors. Access to guest memory is done through a dedicated host register with the same base address for each PPU threads and a different base address for each SPU.

**Third case**: Both PPU threads can share the same virtual space and all SPUs can share another same virtual space: 2 x 32-bit virtual spaces allocated in a 64-bit host virtual space and a big mapping object containing all the segment for all processors. Access to guest memory is done through a dedicated host register with the same base address for each PPU threads and another same base address for each SPU.

**Fourth case**: Both PPU threads and all SPUs can share the same virtual space: 1 x 32-bit virtual spaces allocated in a 64-bit host virtual space and a big mapping object containing all the segment for all processors. Access to guest memory is done through a dedicated host register with the same base address for each processor.

# PS3 ea memory map
<pre>
  0xFFFF_FFFF  +-------------------------------+
               | SPU Thread Mapping Area       |   
  0xF000_0000  +-------------------------------+
               | Raw SPU Mapping Area          |   
  0xE000_0000  +-------------------------------+
               | User Area                     |   
  0xD000_0000  +-------------------------------+
               | RSX Frame Buffer Mapping Area |   
  0xC000_0000  +-------------------------------+
               | MMapper Fixed Area            |   
  0xB000_0000  +-------------------------------+
               |                               |   
               | User Area (heap, ...)         |   
               |                               |   
               |                               |   
               |                               |   
  0x5000_0000  +-------------------------------+
               | PPU/SPU Local Segment         |   
               | (.ppu_data)                   |   
  0x4001_0000  +-------------------------------+ 
               | PPU/SPU Local Segment         |   
               | (.ppu_rodata)                 |   
  0x4000_0000  +-------------------------------+
               | PPU/SPU/RSX Shared Segment    |   
               | (.sdata, .rsx_image)          |   
  0x3001_0000  +-------------------------------+ 
               | PPU/SPU/RSX Shared Segment    |   
               | (.srodata, .rsx_image)        |   
  0x3000_0000  +-------------------------------+ 
               | PPU/SPU Shared Segment        |   
               | (.text, .data, .bss, ...)     |   
  0x0001_0000  +-------------------------------+
               | Unmapped Area                 |   
  0x0000_0000  +-------------------------------+
</pre>http://pastie.org/private/bfqqa2cpadolns9bm0eqa

Segments _Raw SPU Mapping Area_ and _SPU Thread Mapping Area_ appear to contain the data for all SPU threads so it looks like the fourth case can be safely considered as a safe solution. 