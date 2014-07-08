i586-pc-linux-gcc -Wl,-Ttext=0x0000 usermode.c -o usermode

其中的 -Wl,-Ttext=0x0000将程序其实地址改为0。