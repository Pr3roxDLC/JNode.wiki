This article will explain the inner workings of JNode.
The "execution environment" is made up from 4 main parts:
1. The Instruction Array
2. The Program Counter
3. The Variable Pool
4. The Return Stack

When a program is loaded, the Instruction Array is populated with Instruction Objects. These are "final" and can not be changed at runtime.
When the execution starts, the Program Counter originally is set to 0, meaning the first Instruction to be executed is always the Instruction at index 0 of the Instruction Array. 