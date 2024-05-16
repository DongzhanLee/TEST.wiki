# 一、问题描述
1. 刷机后开机
2. 过OOBE到launcher
3. 静置5分钟以上
4. 长按power键，点击power off，然后过会儿开机，MOUNT部分耗时异常

![image](https://github.com/DongzhanLee/TEST/assets/169963910/d952efcc-e446-4274-957a-03603c3c8a1d)
# 二、分析记录
# 三、问题真相
首次重启做fsck为正常现象，前提是有时间差
/external/f2fs-tools/fsck/mount.c
流程定位：f2fs_do_mount时验证超级块validate_super_block流程中
```C
                         MSG(0, "Info: version timestamp cur: %u, prev: %u\n",
                                          cur_time, prev_time);
                          if (!memcmp(c.sb_version, c.version,
                                                  VERSION_NAME_LEN)) {
                                  /* valid prev_time */
                                  if (prev_time != 0 && cur_time > prev_time) {
                                          time_diff = cur_time - prev_time;
                                          if (time_diff < CHECK_PERIOD)
                                                  goto out;
                                          c.auto_fix = 0;
                                          c.fix_on = 1;
                                  }
                          } else {
                                  memcpy(sbi->raw_super->version,
                                                  c.version, VERSION_NAME_LEN);
                          }
  
                          *ver_ts_ptr = cpu_to_le32(cur_time);
                          update_superblock(sbi->raw_super, SB_MASK(sb_addr));
```

Info: version timestamp cur: 1692152656, prev: 1262304016

[update_superblock: 701] Info: Done to update superblock

**cur: 1692152656, prev: 1262304016**

**1692152656 - 1262304016 = 429848640**

![image](https://github.com/DongzhanLee/TEST/assets/169963910/2f1c8c22-91a3-4ab2-8e2f-a8669ce08a5a)

**// 2592000**

**time_diff   》 CHECK_PERIOD**

**429848640  > CHECK_PERIOD**

**时间超过一个月 触发update_superblock 造成fsck全盘扫描！**

勾选下载后自动开机，工具设置看门狗相关时间参数&计时器，让其刷完机后⏲自动重启，这一过程中会修改UTC初始化流程，使其更新为最新时间，即第一份kernel log里只显示最新时间

![image](https://github.com/DongzhanLee/TEST/assets/169963910/4a9d01bc-f722-4a66-8dd2-a274b4bba089)
而如果未勾选 下载后自动开机，使其刷机后静置，手动开机，自然不会设置相关计时器，第一份kernel log里的第一次开机时间也就显示为Android默认时间（很老），后面才会更新为最新时间

![image](https://github.com/DongzhanLee/TEST/assets/169963910/3fec3b31-8b0d-4acb-8f2f-f6f71f800b21)
Fsck.log同样指向此现象，如果勾选，CKPT version所属只加载最新时间，而最新时间下是不会做全盘扫描的

![image](https://github.com/DongzhanLee/TEST/assets/169963910/ef297513-26df-48e5-a235-434473e8c620)

如果不勾选，则先显示android默认时间，后面才显示最新时间，有了时间的差异/变动，这种情况下就回去做fsck全盘扫描

![image](https://github.com/DongzhanLee/TEST/assets/169963910/28dae08c-d5a0-4f48-ad2b-c20623b841e4)

此非问题，为fsck正常流程，与kernel版本，平台等无关，同平台项目有此问题

# 四、处理结果

原因分析：fsck正常流程 首次重启时间长由于刷机不勾选自动开机，

导致kernel log中第一次开机时间为android 默认时间（2010.01.01），

十余秒后（此时间不定，受限于项目平台）恢复为正常时间（2023.8.16），造成时间差，

fsck代码识别到该时间差大于某个阈值（一个月），就会做全盘扫描操作，属于正常流程

调整时间的原理与上面相同，都是造成了大于一个月的时间差，导致做fsck全盘扫描
解决方案：微调fsck机制，修改已入库 

https://git.kernel.org/pub/scm/linux/kernel/git/jaegeuk/f2fs-tools.git/commit/fsck/mount.c?id=0d6acbe2ec4ca7de7f3f9e647cbdd6ae8adc6316

使用checkpoint中的elapsed_time作为周期检查的cur_time，

即当walltime变化到过去的一个月或未来1个月后，下次FSCK将被跳过，规避用户场景，即可能一个月不开机的情况
自检结果：PASS
测试建议：使用复现case，入库后的最新版本（09/01.16:30后的版本进行测试）
























































































































































































































