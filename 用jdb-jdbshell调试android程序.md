### 先要确保adb工作正常。

### 先用adb jdwp列出支持JDPW的进程ID。

[lixianjing@localhost tools]$ adb jdwp
```
274
379
405
420
429
461
476
508
525
540
581
607
633
660
682
700
719
```
### 用adb shell ps查看进程的信息。

[lixianjing@localhost tools]$ adb shell ps
```
USER     PID   PPID  VSIZE  RSS     WCHAN    PC         NAME
root      1     0     296    208   c0098770 0000e840 S /init
root      2     0     0      0     c005048c 00000000 S kthreadd
root      3     2     0      0     c0042268 00000000 S ksoftirqd/0
root      4     2     0      0     c004ce30 00000000 S events/0
root      5     2     0      0     c004ce30 00000000 S khelper
root      6     2     0      0     c004ce30 00000000 S suspend
root      7     2     0      0     c004ce30 00000000 S kblockd/0
root      8     2     0      0     c004ce30 00000000 S cqueue
root      9     2     0      0     c016f7c4 00000000 S kseriod
root      10    2     0      0     c004ce30 00000000 S kmmcd
root      11    2     0      0     c006f36c 00000000 S pdflush
root      12    2     0      0     c006f36c 00000000 S pdflush
root      13    2     0      0     c007340c 00000000 S kswapd0
root      14    2     0      0     c004ce30 00000000 S aio/0
root      25    2     0      0     c016d0f8 00000000 S mtdblockd
root      26    2     0      0     c004ce30 00000000 S kstriped
root      27    2     0      0     c004ce30 00000000 S hid_compat
root      28    2     0      0     c004ce30 00000000 S rpciod/0
root      29    1     276    156   c0098770 0000e840 S /sbin/ueventd
system    30    1     836    344   c0195c08 40036fc0 S /system/bin/servicemanager
root      31    1     4008   820   ffffffff 4003e76c S /system/bin/vold
root      33    1     8632   1236  ffffffff 4006a76c S /system/bin/netd
root      34    1     880    388   c01a10a0 40037a70 S /system/bin/debuggerd
radio     35    1     5468   836   ffffffff 4003776c S /system/bin/rild
system    36    1     23384  9392  ffffffff 4006bfc0 S /system/bin/surfaceflinger
root      37    1     165936 33580 ffffffff 400370e4 S zygote
drm       38    1     6564   2320  ffffffff 400befc0 S /system/bin/drmserver
media     39    1     23044  6436  ffffffff 4008cfc0 S /system/bin/mediaserver
install   40    1     848    448   c021db90 40036d50 S /system/bin/installd
keystore  41    1     1796   888   c01a10a0 40037a70 S /system/bin/keystore
root      42    1     828    372   c00b4eb0 40037ebc S /system/bin/qemud
shell     45    1     764    460   c0148178 40031d50 S /system/bin/sh
root      47    1     4424   220   ffffffff 00015ef0 S /sbin/adbd
system    274   37    242348 35324 ffffffff 40036fc0 S system_server
u0_a23    379   37    185904 34460 ffffffff 40037ebc S com.android.systemui
u0_a24    405   37    177720 20856 ffffffff 40037ebc S com.android.inputmethod.latin
radio     420   37    195896 25988 ffffffff 40037ebc S com.android.phone
system    429   37    183816 19252 ffffffff 40037ebc S com.android.settings
u0_a16    461   37    175308 16352 ffffffff 40037ebc S com.android.location.fused
u0_a32    476   37    176204 17900 ffffffff 40037ebc S com.android.music
u0_a4     508   37    187560 22200 ffffffff 40037ebc S android.process.acore
u0_a10    525   37    179644 21492 ffffffff 40037ebc S android.process.media
u0_a5     540   37    192004 39584 ffffffff 40037ebc S com.android.launcher
u0_a1     581   37    177700 17472 ffffffff 40037ebc S com.android.quicksearchbox
u0_a4     607   37    183928 20940 ffffffff 40037ebc S com.android.contacts
u0_a3     633   37    180948 20396 ffffffff 40037ebc S com.android.mms
u0_a6     660   37    178692 19884 ffffffff 40037ebc S com.android.deskclock
u0_a28    682   37    184588 17908 ffffffff 40037ebc S com.android.exchange
u0_a33    700   37    184324 19636 ffffffff 40037ebc S com.android.providers.calendar
u0_a26    719   37    189192 19944 ffffffff 40037ebc S com.android.calendar
root      804   47    752    428   c002a7a0 4003294c S /system/bin/sh
root      806   804   1092   432   00000000 40036d50 R ps
```

### 确定要调试的进程ID之后，建立网络数据转发关系。

假设这里要调试进程420，即电话进程。
```
adb forward tcp:9000 jdwp:420
```

### 设置jdb源代码路径，这里设置了android系统内的JAVA路径，如果调试自己的应用程序 ，可以加在后面。

```
export ANDROID_SRC=/broncho/cupcake/dev
export ANDROID_SRC_PATH=$ANDROID_SRC/frameworks/base/opengl/java:$ANDROID_SRC/frameworks/base/awt/java:$ANDROID_SRC/frameworks/base/core/java:$ANDROID_SRC/frameworks/base/location/java:$ANDROID_SRC/frameworks/base/sax/java:$ANDROID_SRC/frameworks/base/graphics/java:$ANDROID_SRC/frameworks/base/telephony/java:$ANDROID_SRC/frameworks/base/services/java:$ANDROID_SRC/frameworks/base/media/java:$ANDROID_SRC/frameworks/base/wifi/java:$ANDROID_SRC/frameworks/base/im/java:$ANDROID_SRC/dalvik/libcore/suncompat/src/main/java:$ANDROID_SRC/dalvik/libcore/nio_char/src/main/java:$ANDROID_SRC/dalvik/libcore/nio_char/src/main/java/java:$ANDROID_SRC/dalvik/libcore/security-kernel/src/main/java:$ANDROID_SRC/dalvik/libcore/security-kernel/src/main/java/java:$ANDROID_SRC/dalvik/libcore/security/src/main/java:$ANDROID_SRC/dalvik/libcore/security/src/main/java/java:$ANDROID_SRC/dalvik/libcore/archive/src/main/java:$ANDROID_SRC/dalvik/libcore/archive/src/main/java/java:$ANDROID_SRC/dalvik/libcore/awt-kernel/src/main/java:$ANDROID_SRC/dalvik/libcore/awt-kernel/src/main/java/java:$ANDROID_SRC/dalvik/libcore/luni/src/main/java:$ANDROID_SRC/dalvik/libcore/luni/src/main/java/java:$ANDROID_SRC/dalvik/libcore/math/src/main/java:$ANDROID_SRC/dalvik/libcore/math/src/main/java/java:$ANDROID_SRC/dalvik/libcore/x-net/src/main/java:$ANDROID_SRC/dalvik/libcore/openssl/src/main/java:$ANDROID_SRC/dalvik/libcore/dalvik/src/main/java:$ANDROID_SRC/dalvik/libcore/auth/src/main/java:$ANDROID_SRC/dalvik/libcore/concurrent/src/main/java:$ANDROID_SRC/dalvik/libcore/concurrent/src/main/java/java:$ANDROID_SRC/dalvik/libcore/sql/src/main/java:$ANDROID_SRC/dalvik/libcore/sql/src/main/java/java:$ANDROID_SRC/dalvik/libcore/prefs/src/main/java:$ANDROID_SRC/dalvik/libcore/prefs/src/main/java/java:$ANDROID_SRC/dalvik/libcore/xml/src/main/java:$ANDROID_SRC/dalvik/libcore/text/src/main/java:$ANDROID_SRC/dalvik/libcore/text/src/main/java/java:$ANDROID_SRC/dalvik/libcore/luni-kernel/src/main/java:$ANDROID_SRC/dalvik/libcore/luni-kernel/src/main/java/java:$ANDROID_SRC/dalvik/libcore/regex/src/main/java:$ANDROID_SRC/dalvik/libcore/regex/src/main/java/java:$ANDROID_SRC/dalvik/libcore/nio/src/main/java:$ANDROID_SRC/dalvik/libcore/nio/src/main/java/java:$ANDROID_SRC/dalvik/libcore/json/src/main/java:$ANDROID_SRC/dalvik/libcore/crypto/src/main/java:$ANDROID_SRC/dalvik/libcore/icu/src/main/java:$ANDROID_SRC/dalvik/libcore/annotation/src/main/java:$ANDROID_SRC/dalvik/libcore/annotation/src/main/java/java:$ANDROID_SRC/dalvik/libcore/junit/src/main/java:$ANDROID_SRC/dalvik/libcore/logging/src/main/java:$ANDROID_SRC/dalvik/libcore/logging/src/main/java/java:$ANDROID_SRC/dalvik/libcore-disabled/instrument/src/main/java:$ANDROID_SRC/dalvik/libcore-disabled/instrument/src/main/java/java:$ANDROID_SRC/dalvik/libcore-disabled/sound/src/main/java
```

o 启动jdb
```
jdbshell -sourcepath $ANDROID_SRC_PATH -attach localhost:9000
```

这里的端口号9000，是由前面的tcp:9000决定。

附：

jdb/jdbshell基本调试技巧：

jdbshell兼容所有jdb命令，只是另外加了些命令缩写、记录历史、命令自动补全和命令行编辑等功能。

1.用threads查询所有线程：

命令：
```
threads
```

结果显示示例：
```
组 system：
(java.lang.Thread)0xc14360d1e8 <7> Signal Catcher 条件正在等待
(java.lang.Thread)0xc142850040 <5> HeapWorker 条件正在等待
组 main：
(java.lang.Thread)0xc140018e50 <3> main 条件正在等待
(java.lang.Thread)0xc143767c78 <59> Binder Thread #16 正在运行
(java.lang.Thread)0xc143744d48 <57> Binder Thread #15 正在运行
(java.lang.Thread)0xc143757458 <51> Binder Thread #14 正在运行
(java.lang.Thread)0xc14374ab88 <55> Binder Thread #13 正在运行
(java.lang.Thread)0xc14376d698 <53> Binder Thread #12 正在运行
(java.lang.Thread)0xc143615478 <45> Binder Thread #11 正在运行
(java.lang.Thread)0xc1437317b0 <49> Binder Thread #10 正在运行
(java.lang.Thread)0xc1436e8c38 <47> Binder Thread #9 正在运行
(java.lang.Thread)0xc14374eb50 <43> Binder Thread #8 正在运行
(java.lang.Thread)0xc1437000e0 <41> Binder Thread #7 正在运行
(android.os.HandlerThread)0xc1436dd9d0 <37> ContactsAsyncWorker 条件正在等待
(java.lang.Thread)0xc143681fb8 <35> Binder Thread #6 正在运行
(java.lang.Thread)0xc143681ef8 <33> Binder Thread #5 正在运行
(java.lang.Thread)0xc143659170 <31> Stk App Service 条件正在等待
(java.lang.Thread)0xc14368bc88 <29> Binder Thread #4 正在运行
(java.lang.Thread)0xc14368ad00 <27> Binder Thread #3 正在运行
(android.os.HandlerThread)0xc1436597a0 <25> AsyncQueryWorker 条件正在等待
(android.os.HandlerThread)0xc143656c00 <23> Stk Icon Loader 条件正在等待
(android.os.HandlerThread)0xc143656580 <21> RilMessageDecoder 条件正在等待
(android.os.HandlerThread)0xc1436560a0 <19> Stk Telephony service 条件正在等待
(java.lang.Thread)0xc143643c70 <17> RILReceiver 正在运行
(android.os.HandlerThread)0xc143641858 <15> RILSender 条件正在等待
(java.lang.Thread)0xc14360ee08 <13> Binder Thread #2 正在运行
(java.lang.Thread)0xc14360df90 <11> Binder Thread #1 正在运行
```
2.选择你感兴趣的线程。

命令：
```
thread 0xc1436dd9d0
```
结果显示示例：
```
<37> ContactsAsyncWorker[1]
```

和gdb不同的是，这里使用线程的ID，而不是线程的序号。这个问题让我折腾了好久，问了好几个做JAVA的朋友，原来他们都不用jdb。

3.暂停线程。

命令：
```
suspend 0xc1436dd9d0
```
4.显示调用堆栈。

命令：
```
wherei
```
结果显示示例：
```
[1] java.lang.Object.wait (本机方法)
[2] java.lang.Object.wait (Object.java：288), pc = 3
[3] android.os.MessageQueue.next (MessageQueue.java：148), pc = 153
[4] android.os.Looper.loop (Looper.java：110), pc = 8
[5] android.os.HandlerThread.run (HandlerThread.java：60), pc = 28
```
5.切换调用堆栈的frame:

命令：
```
up [n 帧] – 向上移动线程的堆栈
down [n 帧] – 向下移动线程的堆栈
```
和gdb不同的时，这里指定的是要切换的frame与当前frame的偏移，而不是frame的索引。

结果显示示例：
```
<37> ContactsAsyncWorker[1] up
<37> ContactsAsyncWorker[2]
```
6.设置断点

命令：
```
stop at <类>:<行号> 或
stop in <类>.<方法名>[(参数类型,...)]
```
结果显示示例：
```
> stop at com.android.phone.SimContacts$ImportAllThread:124
设置 断点 com.android.phone.SimContacts$ImportAllThread:124
```
7.显示某个类的信息。有时要在嵌套类里设置断点，这个命令可能有帮助。

命令：
```
class <类 ID> – 显示已命名的类的详细信息
```
结果显示示例：
```
>class com.android.phone.SimContacts
类：com.android.phone.SimContacts
扩展： com.android.phone.ADNList
嵌套： com.android.phone.SimContacts$ImportAllThread
```
8.继续运行

命令：
```
step – 执行当前行
step up – 执行到当前方法返回到其调用程序
stepi – 执行当前指令
next – 跳过一行（跨过调用）
cont – 从断点处继续执行
```
9.清除断点

命令：
```
clear <类 ID>.<方法>[(参数类型,...)] – 清除方法中的断点
clear <类 ID>:<行> – 清除行中的断点
clear – 列出断点
```
10.查看源代码

命令：
```
list [line number|method] – 输出源代码
```
11.jdbshell命令缩写

command alias:
```
c — cont
l — list
n — next
r — run
s — step
si — stepi
f — step up
bt — wherei
```