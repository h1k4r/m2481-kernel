================================================================================
   魅族 21 Pro (M2481) 纯净版自编译 GKI 6.1 内核开发套件 (无任何隐藏/KSU/SUSFS)
   包含：原厂 471 个 .ko 驱动兼容 + krcrc 放行 + OneMind 调度/内存满血 + kCFI + AVB-Footer
================================================================================

一、本文件夹目录结构说明
--------------------------------------------------------------------------------
m2481_base_kernel_kit/
├── README_说明与注意事项.txt            # 本说明文档
├── patches/
│   └── 01-m2481-ko-krcrc-and-onemind.patch
│       # 纯净版内核 git patch（修改 19 个文件，0 隐藏代码、0 用户态耦合）
├── baseline/
│   ├── stock_kernel_clean.config
│   │   # 从魅族 21 Pro (Flyme 12.6.0.0A 16-20260309160139) 提取的原厂内核配置，
│   │   # 已移除魅族内网 Jenkins 硬编码路径 CONFIG_UNUSED_KSYMS_WHITELIST，可直接作为 .config 编译
│   ├── stock_Module.symvers
│   │   # 原厂 boot.img 导出的 6,501 个 KMI 符号及 32 位 krcrc (CRC) 基准表
│   └── vmlinux_abi_symbollist.raw
│       # 原厂 vmlinux 6,501 个导出符号白名单列表
└── scripts/
    ├── setup_env.sh
    │   # 一键环境与源码拉取脚本：自动安装 Ubuntu 编译依赖、通过 git sparse-checkout 拉取
    │   # main-kernel-build-2023 分支下的 clang-r487747c，并直接克隆归档分支
    │   # deprecated/android14-6.1-2023-10 (0d8921531)
    ├── apply_mz_ko_and_onemind.py
    │   # 自动化 Python 接法脚本：当你的 6.1 分支存在行号偏移导致 git apply 报错时，
    │   # 可直接运行此脚本按代码块幂等地打入全部 .ko 导出、krcrc、kCFI 保活及 OneMind 8 大 Hook
    ├── check_kcfi.py
    │   # 【防变砖门禁 1】编译后校验 vmlinux 中 10 个内核函数前导码与 8 个魅族 MM Hook 调用点的
    │   # ARM64 Clang kCFI Type Hash 是否与魅族原厂 .ko 100% 匹配
    ├── check_krcrc_symvers.py
    │   # 校验编译生成的 Module.symvers 是否 100% 涵盖原厂 6,501 个 KMI 符号及魅族 8 大 Hook，
    │   # 并直接扫描编译产物 Image 的 __kcrctab 段，将符号 CRC 二进制覆写锁定为原厂值
    ├── repack_avb_boot.py
    │   # 【防变砖门禁 2】零外部依赖（无需克隆 mkbootimg），直接克隆原厂 boot.img 的 4096 字节
    │   # Header v4，并从末尾动态解析注入 AVB0 + AVBf Footer，生成 96MB 可引导镜像
    └── build_m2481_boot.sh
        # 一键编译 -> kCFI 校验 -> krcrc 二进制锁定 -> AVB 打包流水线脚本


二、源码基线与 Clang 工具链硬性要求（⚠️ 极重要，决定结构体偏移与 kCFI 哈希）
--------------------------------------------------------------------------------
1. AOSP GKI 内核源码 (common)：
   - 仓库地址：https://android.googlesource.com/kernel/common
   - 分支/基线：android14-6.1 (Linux 6.1.25)
   - 精确 Commit：0d89215310919593150f0ef047f9fd9902e02bc7
     ("UPSTREAM: net: sched: sch_multiq: fix possible OOB write in multiq_tune()")
   - 原因：魅族闭源模块 (如 mz_compaction_opt.ko、mz_mm_protect.ko) 直接按字节偏移访问
     struct zone (+0x120..+0x540) 与 struct lruvec (+0x88, +0x920)。锁定 6.1.25 基线可确保
     内核核心结构体内存布局与魅族原厂 .ko 100% 分毫不差。

2. Google AOSP Prebuilt Clang 工具链：
   - 必须使用：clang-r487747c (Clang 17.0.2, Build ID 10087095)
   - 原因：Android 14 GKI 开启了 CONFIG_CFI_CLANG=y (kCFI)。不同版本的 Clang 对内联和优化策略
     存在差异，锁定 clang-r487747c 可确保编译产出的函数前导码 kCFI Hash 100% 匹配原厂模块。


三、魅族 471 个 .ko 驱动兼容与 krcrc (MODVERSIONS) 接法说明
--------------------------------------------------------------------------------
魅族 21 Pro 开机共加载 471 个外部 .ko 模块（存放在 vendor_boot 与 vendor_dlkm 分区，含高通
骁龙 8 Gen 3 硬件驱动及 41 个魅族专有模块）。要让自编译内核 100% 满血加载全部模块，必须满足以下 4 点：

1. 解除 GKI 符号命名空间保护：
   - 直接删除 android/abi_gki_protected_exports_aarch64，防止高通 Wi-Fi (qca_cld3_kiwi_v2.ko)
     等外部模块因 symbol namespace 保护被拒绝加载。

2. 锁定 vermagic 版本后缀 (scripts/setlocalversion)：
   - 原厂 471 个 .ko 硬编码要求 vermagic 必须为 "6.1.25-android14-11-maybe-dirty SMP preempt mod_unload modversions aarch64"。
   - 因此 scripts/setlocalversion 必须固定输出 "-android14-11-maybe-dirty"。

3. 放行 krcrc (CONFIG_MODVERSIONS) 符号 CRC 校验 (kernel/module/version.c)：
   - 原厂配置开启了 CONFIG_MODVERSIONS=y（即加载模块时比对 __kcrctab 里的 32 位符号 CRC）。
   - 在 kernel/module/version.c 的 check_version() 函数中，将 bad_version: 分支改为直接 return 1;
     这样即使个别符号因源码微调导致 CRC 变化，也不会阻塞任何原厂 .ko 加载。

4. 补齐魅族/高通 .ko 额外依赖的内核导出符号与内部函数：
   - drivers/base/power/wakeup.c : EXPORT_SYMBOL_GPL(pm_system_irq_wakeup);
   - drivers/scsi/scsi_lib.c     : 新增并导出 scsi_execute_cmd_len()
   - mm/memcontrol.c             : 新增并导出 mem_cgroup_id_put2()
   - mm/vmscan.c                 : 移除 shrink_inactive_list / shrink_active_list / shrink_list 的
                                   static 修饰并导出，同时导出 reclaim_pages 与 mm_vmscan_kswapd_wake。
   - drivers/android/binder.c    : 新增并导出 int (*wait_spam_info)(void __user *ubuf); 供 binder_info.ko 注册。
   - kernel/sched/core.c         : 新增 sysctl_sched_uclamp_get() 与 sysctl_sched_uclamp_set() 供
                                   mz_thermal_boost.ko 与 mz_thermal_log.ko 通过 mzprobe 查找调用。


四、魅族 OneMind 调度 + 全部 12 处内存/ZRAM/Binder Vendor Hook 完整接法说明
--------------------------------------------------------------------------------
1. CPU 调度、温控 uclamp、Binder VIP 与锁优先级继承：
   - 高通 WALT 硬件调度 (sched_walt.ko)、魅族前台 UI/渲染线程实时抢占 (mz_vip_task.ko)、
     Binder 跨进程 VIP 传递 (mz_sched_strategy.ko)、内核锁优先级继承防掉帧 (mz_locking_opt.ko)、
     以及自适应频点/温控加速 (mz_sched_boost.ko / mz_freq_qos.ko / mz_thermal_boost.ko / mz_thermal_log.ko)
     在补齐 kernel/sched/core.c 的 sysctl_sched_uclamp_get/set 后开机即 100% 自动满血生效。

2. 魅族专属 12 处内存/I/O/ZRAM/Binder Vendor Hook 调用点（已在 Patch 中 1:1 还原接通）：
   ┌────────────────────────────────────────────────┬───────────────────────┬──────────────────────────────────────────────────┐
   │ Vendor Hook 名称                               │ 对应魅族模块          │ 接入位置与核心作用                               │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_extfrag_for_order                   │ mz_compaction_opt.ko  │ mm/vmstat.c: extfrag_for_order()                 │
   │                                                │                       │ 修正高阶空闲块统计，防止后台 kcompactd0 空转发热 │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_tune_watermark_ratio                │ mz_watermark_opt.ko   │ mm/page_alloc.c: __setup_per_zone_wmarks()       │
   │                                                │                       │ 将 LOW:HIGH 水位比调为 3:1，提前平缓唤醒 kswapd  │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_mm_vip_alloc_harder                 │ mz_mm_vip.ko          │ mm/page_alloc.c: gfp_to_alloc_flags()            │
   │                                                │                       │ 为前台 VIP 线程赋予 ALLOC_HARDER 内存分配特权    │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_mm_vip_alloc_harder_stat            │ mz_mm_vip.ko          │ mm/page_alloc.c: __alloc_pages_slowpath()        │
   │                                                │                       │ 统计 VIP 线程慢路径内存分配耗时                  │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_mm_vip_kvmalloc                     │ mz_mm_vip.ko          │ mm/util.c: kvmalloc_node()                       │
   │                                                │                       │ 优化 VIP 线程 kvmalloc 连续物理页回退策略        │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_ra_tuning_max_page                  │ mz_readahead_opt.ko   │ mm/readahead.c: ondemand_readahead()             │
   │                                                │                       │ 抑制 UFS 4.0 按需顺序预读放大，减少页缓存污染    │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_memcg_protect_lru_gen_add_folio     │ mz_mm_protect.ko      │ include/linux/mm_inline.h: lru_gen_add_folio()   │
   │                                                │                       │ MGLRU 页面入队时识别 protect memcg 并提升代际    │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_memcg_filepages_protect             │ mz_mm_protect.ko      │ mm/vmscan.c: sort_folio()                        │
   │                                                │                       │ MGLRU 回收时保护 600MB 系统核心文件缓存免遭驱逐  │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_shrink_node_memcgs (MGLRU 第2调用点)│ mz_mm_protect.ko      │ mm/vmscan.c: shrink_one()                        │
   │                                                │                       │ MGLRU 回收遍历 memcg 时触发 protect 跳过逻辑     │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_smartzram_tune_swappiness           │ smartswap_zram.ko     │ mm/vmscan.c: get_swappiness()                    │
   │ android_vh_tune_scan_type (char *scan_type)    │                       │ 配合魅族智存 ZRAM 动态调节 swappiness 与扫描类型 │
   ├────────────────────────────────────────────────┼───────────────────────┼──────────────────────────────────────────────────┤
   │ android_vh_binder_alloc                        │ binder_info.ko        │ drivers/android/binder_alloc.c & binder.c        │
   │ android_vh_binder_ioctl (+ wait_spam_info)     │                       │ 监控异步 oneway binder 队列打满阻塞并上报诊断    │
   └────────────────────────────────────────────────┴───────────────────────┴──────────────────────────────────────────────────┘


五、⚠️ 两大防变砖生死线（刷机前必读！）
--------------------------------------------------------------------------------
1. 【防变砖红线 1：ARM64 Clang kCFI 间接调用哈希校验】
   - 魅族的 mz_kshrink_slabd.ko 会在加载时通过 kallsyms 查找内核未导出函数 shrink_slab()，
     并通过函数指针发起间接调用。
   - 在开启 CONFIG_CFI_CLANG=y 的内核中，如果一个 static 函数在内核树内部没有任何“取地址”操作，
     Clang 编译器会优化掉该函数入口前 -4 字节处的 32 位 kCFI Type Hash (0xc3b4beac)。一旦模块间接调用它，
     CPU 就会立即触发 "Kernel panic - not syncing: CFI failure" 导致开机卡第一屏无限重启！
   - 解决方案：
     (1) 在 mm/vmscan.c 中必须保留：
         static unsigned long (*const shrink_slab_kcfi_ref)(gfp_t, int, struct mem_cgroup *, int) __used = shrink_slab;
     (2) 每次编译完 vmlinux 后，必须运行 scripts/check_kcfi.py，确认 10 个直接函数与 8 个 __traceiter 调用点
         全部输出 MATCH 后才允许打包！

2. 【防变砖红线 2：魅族 ABL 的 96MB AVB0 + AVBf 尾部强校验】
   - 魅族 21 Pro 即使已解锁 Bootloader，其 ABL 引导层在加载 boot 分区时依然会强制读取分区末尾最后 64 字节的
     AVBf Footer 魔数以及紧随内核 payload 之后的 AVB0 Hash VBMeta 描述符。
   - 如果直接拿 mkbootimg.py 生成的 ~34MB 裸镜像刷入 boot_a/boot_b，开机必定直接跳回 Fastboot 界面！
   - 解决方案：必须使用 scripts/repack_avb_boot.py，它会自动从你提取的原厂 boot.img 尾部读取 AVBf 与 AVB0，
     将新镜像补齐至 96MB (100,663,296 字节) 并修正 payload 偏移后注入 AVB0 + AVBf。


六、从零开始编译与打包步骤
--------------------------------------------------------------------------------
0. 一键拉取编译依赖、Clang r487747c 与 6.1.25 内核源码（首次环境搭建）：
   # 注意：0d8921531 位于归档分支 deprecated/android14-6.1-2023-10，
   # clang-r487747c 位于 main-kernel-build-2023 分支，直接运行以下脚本即可极速拉齐：
   bash /path/to/m2481_base_kernel_kit/scripts/setup_env.sh

1. 打入补丁与原厂配置：
   cd ~/m2481-kernel/common

   # 方式 A：直接使用 git apply 打入补丁
   git apply /path/to/m2481_base_kernel_kit/patches/01-m2481-ko-krcrc-and-onemind.patch

   # 方式 B：如果你的代码树改过其他地方导致行号偏移，直接运行自动接法脚本（效果与方式 A 完全等同）
   python3 /path/to/m2481_base_kernel_kit/scripts/apply_mz_ko_and_onemind.py ~/m2481-kernel/common

   # 复制已清理魅族内网路径的原厂配置文件为 .config
   cp /path/to/m2481_base_kernel_kit/baseline/stock_kernel_clean.config ~/m2481-kernel/common/.config

2. 一键编译、kCFI 校验、krcrc 二进制锁定与 AVB 打包：
   将你手机当前槽位提取的原厂 boot.img 放到 ~/m2481-kernel/baseline/boot.img，然后执行：
   bash /path/to/m2481_base_kernel_kit/scripts/build_m2481_boot.sh

3. 刷入与救砖：
   - 刷入前请务必备份当前槽位的原厂 boot.img（魅族 21 Pro 只改 boot 单一分区，不动 vendor_boot / init_boot）：
     fastboot flash boot_b m2481_custom_boot.img
   - 开机后验证 471 个模块与 OneMind 状态：
     adb shell "lsmod | wc -l"                                      # 应为 471
     adb shell "cat /proc/mz_scheduler/vip_task/enabled"            # 应为 0x1c
     adb shell "cat /proc/mz_lock/enabled"                          # 应为 0xe
     adb shell "cat /proc/mz_watermark_opt/low_high_watermark_ratio" # 应为 3
     adb shell "cat /proc/mz_memory/mm_protect/protect_size"        # 应为 614400
================================================================================
