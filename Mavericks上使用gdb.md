Mac OS最新版（10.9.1）Mavericks上默认已经没有gdb，换成了lldb，两者使用上还有些差异。为了调试vmware，我还是要装一个。

先在http://mirror.bjtu.edu.cn/gnu/gdb/ 下载了最新版（7.7）的gdb。

然后参考链接：http://stackoverflow.com/questions/19554439/gdb-missing-in-os-x-mavericks 进行安装。

使用安装命令：./configure --prefix=/usr/local --enable-targets=x86_64-apple-darwin13.0.0 --enable-64-bit-bfd --disable-werror --build=x86_64-apple-darwin13.0.0 --host=x86_64-apple-darwin13.0.0 --target=x86_64-apple-darwin13.0.0

当我发现gdb可以正常使用时，激动了一把。可第二天又发现了新的问题，它竟然无法调试elf格式的二进制文件。也难怪，我使用的配置是调试mac os的macho格式的。于是又在网上研究了，只要修改target就可以了。

使用如下命令：./configure --prefix=/usr/local/cross --enable-64-bit-bfd --disable-werror --build=x86_64-apple-darwin13.0.0 --host=x86_64-apple-darwin13.0.0 --target=i586-linux

这样我就在/usr/local/cross/bin目录下安装了一个叫i586-linux-gdb的，果真可以调试elf文件了。

爽。

