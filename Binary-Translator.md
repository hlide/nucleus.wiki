
# Front-end decoder

The binary is a sequence of instructions. The decoder will analyse and transform them into a structured representation of instructions.

e.g.:

the source
```
f:  mov eax, ecx
    add eax, edx
    ret 0
```
will turn into something like
```
fb[0] /* function block */
{
    bb: /* basic block */
    {
        [0]:
        {
            input:  { REG_ECX, REG_EDX },
            output: { REG_EAX },
            pi: /* prolog instruction(s) */
            {
                [0]:{ PI_REG, {I32{input[0]}} },
                [1]:{ PI_REG, {I32{input[1]}} },
            },
            si: /* sequence instruction(s) */
            {
                [0]:{ SI_MOV, {I32{PI{0}}             }},
                [1]:{ SI_ADD, {I32{SI{0}},  I32{PI{1}}}},
            },
            ei: /* epilog instruction(s) */
            {
                [0]:{ PI_REG, {I32{output[0]}, I32{SI[1]}} }
            },
            type: { BI_RET, {I32{CST{0}}} },
            ...
        }
    }
}
```

As for instructions, there are two levels: block instructions and sequential instructions. For each block instruction, we can associate a sequence of instructions which is executed unconditionally *BEFORE* the block instruction which ends the sequence. So a block instruction with its associated sequential instructions describes a basic block.

A function is a collection of basic blocks.

At this stage, an independent IR is not necessary to recompile: a translator to recompile into a host machine code is possible. 

Supposedly translator mode is either PROGRAM or FUNCTION:

A prolog instruction allows to create a glue between the previous basic block and the current one:

1. the guest register was never fetched in the previous block so allocate a new host register and load it from the guest register context by issuing a load instruction in the backend stage.
2. the guest register was already fetched in the previous block so try to reuse the already allocated host register. No issue of instruction in the backend stage.

An epilog instruction allows to create a glue between the current basic block and the next one:

*TODO*
     

# Back-end encoder

*TODO*