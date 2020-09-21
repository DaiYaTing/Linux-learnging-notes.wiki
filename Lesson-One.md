gcc 编译器 
[-g] 编译后的可执行文件可以被gdb动态调试 
[-E]仅进行预编译，将头文件插入源代码中
[-S]汇编，形成对应汇编代码
gcc 1-1.c -o 1-1 -g        sysbal table（想逐步调试）
gcc -E 1-1.c >(输出转向)1-1.i  
gcc -E 1-1.c >>（追加方式）
gcc -S 1-1.c -o 1-1.s
gcc -g -Wall -V 1-1.c -o      

进程间在逻辑上是相互独立的计算机彼此并不知晓。
进程：计算任务在资源集合上的一次运行。
       cpu+内存 <==> 外设
stdin    0    keyboard
stdout   1    screen
stderr   2    screen
二进制 freadelf     查看elf格式的文件
       objdump      反编译

文本文件（ASCII）vi/vim 可修改
                 cat（只读） more      help
                 less
