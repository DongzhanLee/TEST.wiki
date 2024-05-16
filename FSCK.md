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

























































































































































































































