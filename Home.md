# 一、问题现象

![image](https://github.com/DongzhanLee/TEST/assets/169963910/e5ea0790-ae34-4fc6-abc7-458a785ef661)

文件系统内核原生bug_on，发生概率较低
```C
            unsigned char cur_valid_map; / 通过bitmap(512位)表示这个segment哪些被使用，哪些没使用 */
#ifdef CONFIG_F2FS_CHECK_FS
             unsigned char cur_valid_map_mir; / mirror of current valid bitmap */
#endif
```

该有效块位图镜像被用来检测内存中的位图损坏，这可能是由于缓存的位移或内存溢出引起

# 二、问题结论

w16=0，w17=1所以触发了bugon，目前比较倾向是w17寄存器偶现发生了0->1的跳变，跟芯片厂商沟通排除了fs代码的问题

对比了内核社区/Google最新代码，segment.c这部分完全一致且已保持了6年，无patch更新，健壮性是OK的，目前只有一份dump，不能确定是代码原因，需要积累样本，代码问题肯定会再次复现，建议继续压测

# 三、分析记录
- **cat sysdump.core* > vmcore** 将所有dump合成一个
- **找到对应版本的vmlinux**
- 将vmcore和vmlinux文件放到项目代码的tools/crash/pycrash/bin目录，使用crash工具去解析，crash工具可以从S项目代码的tools/crash/pycrash/bin目录找到，使用其中的crash工具，解析vmcore  

**./crash_arm64 -m vabits_actual=39 -m phys_offset=0x80000000 -m kimage_voffset=0xffffffbf90000000 vmlinux vmcore@0x80000000 --cpus 8**   

**PS:如果有权限问题，chmod +x crash_arm64增加可执行权限即可**

![image](https://github.com/DongzhanLee/TEST/assets/169963910/0f5fe258-d74d-41d5-869b-6dc3034fbd9d)
- **dis update_sit_entry -xl**  ---反汇编并显示symbol行号

![image](https://github.com/DongzhanLee/TEST/assets/169963910/80ee7c64-be79-47f8-9aee-903fc065a3a1)
CPU指令是按汇编一条条往下执行的，例如
```C
kernel5.4/kernel5.4/fs/f2fs/segment.c: 2276

        exist = f2fs_test_and_clear_bit(offset, se->cur_valid_map);
```

```C
0xffffffc0107e4fe0 <update_sit_entry+0x180>: cmp w14, #0x0

0xffffffc0107e4fe4 <update_sit_entry+0x184>: cset w17, ne // ne = any
```
表示在虚拟地址0xffffffc0107e4fe0处，"update_sit_entry"函数0x180偏移量处的指令是比较w14寄存器和0，然后在0x184偏移量处的指令是根据比较的结果设置w17寄存器的值

```C
kernel5.4/kernel5.4/fs/f2fs/segment.c: 2280​

        if (unlikely(exist != mir_exist)) {
```

```C
0xffffffc0107e4ff8 <update_sit_entry+0x198>: cmp w17, w16​
```

其中x16和x17表示mir_exist和exist，都是bool型变量，但从log来看cpu中x17的值为ffffffc012542cb0，所以触发了bugon​

实际比较的是w17和w16寄存器的值

从log来看cpu中x17的值为ffffffc012542cb0

```C
<4>[604605.983509]c1 [ T520] x17: ffffffc012542cb0 x16: 0000000000000000 ​
```

从汇编上看，X17和X16的值都应该只能是0或1，不该出现ffffffc012542cb0这个值，看起来是CPU直接将寄存器的值给修改了而不是内存问题

之所以出现ffffffc012542cb0是因为f2fs_err打印修改了x17寄存器的值（依据后面会说明），但修改前x17、x16已经不一致了，目前比较倾向于w17寄存器偶现发生了0->1的跳变

- rd ffffffc012542c30 64 从地址ffffffc012542c30开始读取64字节的内存，
查看ffffffc012542cb0内存数据，发现该地址正好在__log_buf地址范围内，因此可能发生过内存踩踏

![image](https://github.com/DongzhanLee/TEST/assets/169963910/83013676-a662-400c-a373-f54bab0b84a6)

- seg_entry ffffff80ea468fd0 
在bug on之前调用了err打印，调用过程可能修改了X17寄存器的值，所以最后打印出来的结果X17为ffffffc012542cb0，还是得考虑为何走到bug_on流程中，但是从seg_entry前后数据来看都无可疑点

![image](https://github.com/DongzhanLee/TEST/assets/169963910/226d5464-08d6-4173-b373-1fa02b1e6b53)

打印过程会使用到x17寄存器，导致发生bug_on的时候，x17不在是exist的值了，而是在printk中设置的值。

（因为x17在log_buf里，printk往下的流程，会用到log_buf，所有就跟着printk看了下）

f2fs_printk->printk->vprintk_func->vprintk_store->log_output->log_store

![image](https://github.com/DongzhanLee/TEST/assets/169963910/f02abc09-7fca-401f-bf00-e81f2f4fad42)
![image](https://github.com/DongzhanLee/TEST/assets/169963910/33fcbf22-2700-4d20-8609-c2b1fcc3905a)

查看log_store

![image](https://github.com/DongzhanLee/TEST/assets/169963910/3e9da5c4-102d-4f5b-b500-99eb8ac04088)


所以此处x17被修改了

x17的位置刚好在__log_buf范围。从结果看，w16=0，w17=1所以触发了bugon

1、可能是w17寄存器发生0->1的跳变  
2、也有可能fs出问题

目前只有一份dump，不能确定是代码原因，需要积累样本，代码问题肯定会再次复现的，建议继续压测
