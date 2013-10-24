***

我正在开发WalleOS，一个玩具OS。

[2013-10-23] 最近抽时间都在实现fork，比我想象的要难，现在代码已经开发完，正在调bug中。

[2013-10-5] 我已经大概想清楚了怎么实现fork。达到的效果就是每隔0.5s，右下角的时间变换一下颜色，这是多个进程实现的，不同进程显示不一样颜色的时钟。我将GDT中的进程相关的描述符信息设置为可填充的。事实上，我就是设置最多可创建10个进程，根据进程编号，它的栈空间是固定的，是从1M地址开始，每一个64K，共占用640K。执行fork以后，会复制本身，占用一个新的未被使用的进程号，对于子进程，则将颜色数字+1，达到变颜色的目的。时钟中断从10ms改为500ms，没必要切换进程那么频繁。

[2013-9-27] 我如果想要mac os下编译的macho格式的程序能够顺利执行，必须要有和Mac os一样的虚拟空间，这样的话，我后面还是要实现虚拟内存机制，不然编译出的程序无法直接使用，总是有各种内存越界的问题，暂时先不急着实现。现在的主要任务是研究清楚unix设计里fork相关联的内容，以及内核剖析里的Linux 0.12的fork的具体实现。

[2013-9-26] 原来exec系统调用干的就是loader的事情，今天才意识到。打算直接调用bios的文件加载机制int 0x13。将其整体作为一个内存文件系统。目前的调用macho主进程的方式，改为使用exec系统调用。这想法很酷。后来又发现bios在1M附近，根本没有被覆盖，也就是我可以复用，也就不用实现枯燥的驱动开发了。

[2013-9-22] 目标再次被拆解，考虑到磁盘驱动和软盘驱动的枯燥性，打算实现的文件系统是纯内存的，也就是不会存盘，但底层留有接口，既可以改为网络写入，也可以实现具体的写盘操作。为了进行文档编辑，我需要实现最开始的系统调用，fork和exec，这可是了不起的事情。

[2013-9-20] 随着研究的深入，发现有些异常情况越来越搞不明白，最头痛的是权限控制，用户进程和内核间的切换，产生的访问问题。另外，在Mac OS下的macho格式的文件与汇编程序之间的链接，又成了新的矛盾，我不得不重拾起来编译相关的内容。已经在Amazon上订购了一本原版《The Design of The UNIX Operating System》，看起来会更舒服一些。 

[终极目标] 它是一个嵌入式操作系统，可以刷到我的某一台手机上，界面是文字界面或者简洁的图形界面，可以连接WIFI，然后可以收发微博，所以需要支持中文字符的显示，至于中文字符的输入，就不打算支持了，以降低难度。

## 开发环境
* 操作系统：Mac OS
* 虚拟机：Vmware
* 编译器：nasm + gcc(macho格式输出)

## 目标
1. 【20120930已完成】实现一个简单多任务内核，运行两个任务，分别在屏幕上打印自己的一个变量count的二进制数值；
1. 【20121005已完成】实现一个简单的shell，可以通过键盘输入并显示到屏幕，支持回车换行，屏幕满后下移滚屏，通过控制键实现清屏和移动光标；
1. 【20121009已完成】在屏幕的右下角实现显示一个时钟，预计直接用时钟中断实现；（通过读CMOS参数来实现）
1. 【20121201已完成】开发切入到C语言，不在汇编领域挣扎了；
1. 【20121216已完成】获取到PCI的配置信息；
1. 【20130126已完成】实现一个链接器，用于链接C编译的程序和汇编head.s；（直接使用编译好的执行程序，然后跳到main函数）

***

1. 最近对网卡驱动的研究实在太枯燥了，本着让事情酷和有趣的原则，我决定先暂停网卡驱动的研究，改实现一个记事本功能。为了让记录的文字能够永久保存，我要实现一个简单的文件系统，能够在我升机系统时，还可以将记录的文字重新复制到新的系统中。
1. 实现对EEPROM中的MAC地址的读取；
1. 实现支持有线网络，通过socket调用；
1. 实现http获取到页面内容并打印出来html；
1. 实现对中文字符显示的支持；
1. 实现通过命令行收发新浪微博，只支持英文输入；
1. 实现无线网络的支持；
1. **移植到htc g2手机上面，可以通过wifi收发微博；（计划2012年底农历春节前实现——推迟到2013.5.1——推迟到2013.12.31）**
1. 兼容mac的底层系统接口（实现部分），保证mac下的sh程序可以正常运行；
1. 实现对百度PCS的操作，除了操作系统本身，剩下的数据都保存到PCS上面。
1. 鉴于walleos脆弱的输入能力，且没有中文输入法，打算在我的小米手机上开发一个android app，用于向walleos发送远程命令，wallesos将其解释并执行，与本地输入完全一致。
1. 支持中文字符的输入；
1. 操作系统也可以分为两个部分，引导部分必须安装在设备上，但操作系统内核，则通过远程网络加载，打造真正的Web OS。
1. 界面操作：借鉴mac os的触控设计，通过左右滑动，切换正在运行的程序。通过两个手指收缩或舒张，控制展现运行的程序列表或切换到当前程序。通过双手指向上滑动，可以选择关闭当前程序，或打开桌面程序列表。总之不需要一个物理控制按键。
1. 图形界面部分打算直接移植XWindows，前提是要支持我想要的触控效果。
1. 借鉴微博的理念，事件驱动的系统，可以关注与被关注，可以私信给某个程序。可以订阅某类话题，比如文件打开。

## 参考书籍
1. The Design of The Unix Operating System （国内没有正版的卖，我在淘宝买了一个影印版，纸质比较差。我又在Amazon.cn买了本英文原版，花了500多块钱。有[电子版](http://pan.baidu.com/share/link?shareid=69102&uk=2667868178)）
2. Linux内核完全剖析（基于linux 0.12）（我买的是正式版的，如果不想买，有[电子版](http://pan.baidu.com/share/link?shareid=69074&uk=2667868178)）
3. [Operating System Development Series](http://brokenthorn.com/Resources/OSDevIndex.html)
4. 自己动手写操作系统 （本来想买，可是已经找不到卖的地方了，有[电子版](http://pan.baidu.com/share/link?shareid=69075&uk=2667868178)，它的第二版叫《Orange's：一个操作系统的实现》，[电子版在此](http://pan.baidu.com/share/link?shareid=130792&uk=2667868178)）
5. Linkers and Loaders 讲链接器与装载器的好书，研究怎么将多个二进制文件链接到一起去，以及操作系统怎么调用加载它。[电子版在此](http://pan.baidu.com/share/link?shareid=143940&uk=2667868178)
6. Just for fun，花了90多块钱买的英文原版。[中文电子版在此](http://pan.baidu.com/share/link?shareid=201425&uk=2667868178)
7. 深入理解计算机系统《第2版》[英文电子版](http://pan.baidu.com/s/1CBWkW)

## 参考论文
1. [The UNIX Time-Sharing System](http://pdos.csail.mit.edu/6.828/2004/readings/ritchie74unix.pdf) —— Ken Thompson和Dennis M.Ritchie在1974年发表的第一篇关于UNIX的论文。

## 知识点
* [那些年，让我困惑过的知识点](https://github.com/sangwf/walleos/wiki/%E7%9F%A5%E8%AF%86%E7%82%B9)
* [操作系统的一些概念](https://github.com/sangwf/walleos/wiki/操作系统相关的一些概念)

## 学习日志
* 2013-9-25 写了[《The UNIX Time-Sharing System》论文剖析](http://hi.baidu.com/sangwf/item/a724a618f10055ce38cb3072)文章。
* 2013-9-18 写了[Unix系统下的Buffer Cache机制](http://hi.baidu.com/sangwf/item/f1885f8a90d75f2a100ef3bd)文章。
* 2013-3-15 写了[Linux诞生记](http://hi.baidu.com/tag/Linux%E8%AF%9E%E7%94%9F%E8%AE%B0/feeds)系列文章。
* 2013-1-9 发表文章：[[OS Dev Series] 数据段描述符中的E、D/B、G及Limit四者的关系](http://hi.baidu.com/sangwf/item/782319e6a78c66f6e0a5d4bb)。
* 2013-1-3 写了篇《[[OS Dev Series] 如何开始学习开发操作系统](http://hi.baidu.com/sangwf/item/7bc9f4db7d5ce24cfb5768e3)》。
* 2012-12-30 写了一篇《[[OS Dev Series] 链接器的原理与实现](http://hi.baidu.com/sangwf/item/af16fc51f66c6c10db163557)》。
* 2012-12-1 写了一篇分析Mach-O执行程序格式的文章《[[OS Dev Series] Mach-O文件格式说明及从中提取机器指令](http://hi.baidu.com/sangwf/item/5824a73b51b6f5f62784f40d)》。
* 2012-10-20 写了一篇介绍保护模式的文章，《[深入浅出保护模式](http://hi.baidu.com/sangwf/item/7093d43e755b544a3075a193)》。
* 2012-10-09 walleos v1.2已完成，支持时钟显示，[效果图](http://pan.baidu.com/share/link?shareid=80663&uk=2667868178)。
* 2012-10-05 walleos v1.1已完成，[效果图](http://pan.baidu.com/share/link?shareid=75898&uk=2667868178)。
* 2012-9-30 walleos 1.0终于完成，[效果图](http://pan.baidu.com/share/link?shareid=71624&uk=2667868178)。
* 2012-9-27 终于解决了困扰了几天的jmp TSS1_SEL:0x0失败的问题，是因为TSS1的字段长度写错了，将dd误写成了dw，[效果图](http://pan.baidu.com/share/link?shareid=69206&uk=2667868178)。
* 2012-9-21 事实证明我对实模式到保护模式的理解还是不够彻底的，在咨询了一些专业人士之后，总算彻底搞明白了。写了一篇文章：《[从实模式到保护模式那令人激动的一跳](http://hi.baidu.com/sangwf/item/dc50b73f11bf7ec02e8ec29c)》。
* 2012-9-17 终于搞定了从实模式到保护模式的jmp，这个问题困扰我很久了。
* 2012-8-25 学习了完全剖析的第四章，写了一篇关于[多任务实现机制](http://hi.baidu.com/sangwf/item/4d8b3a8e3d515c57e63d19b8)的文章。
* 2012-8-22 搞明白了进程调度的实现机制，不是通过一个调度器进程，而是通过时钟中断。

## 交流方式
1. 新浪微博：http://weibo.com/sangwf
1. QQ群：82616767 (已经有300多个成员，几十个活跃份子)
1. 邮箱：sangwf@gmail.com
1. 论坛：http://www.oldlinux.org/oldlinux/index.php