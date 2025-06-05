Photon-Linux specific changes.

commit 056fe1941a435e77c13cfd86d247bd53d96cb22d
Author: Liu Xinpeng <liuxinpeng@kernelsoft.com>
Date:   Tue Jan 30 07:56:26 2024 +0000

    ck: fix build error when CONFIG_RICH_CONTAINER=y and CONFIG_SCHEDSTATS=n
    If enable the rich container, the schedstats should be enabled.
    
    Signed-off-by: Liu Xinpeng <liuxinpeng@kernelsoft.com>

commit 49bcdcbb41c3085f201c3ef1162d5973ea07c523
Author: Linus Torvalds <torvalds@linux-foundation.org>
Date:   Wed Jan 10 15:41:12 2024 +0800

    bpf: add missing header file include
    
    [ Upstream commit f3dd0c53370e70c0f9b7e931bbec12916f3bb8cc ]
    
    Commit 74e19ef0ff80 ("uaccess: Add speculation barrier to
    copy_from_user()") built fine on x86-64 and arm64, and that's the extent
    of my local build testing.
    
    It turns out those got the <linux/nospec.h> include incidentally through
    other header files (<linux/kvm_host.h> in particular), but that was not
    true of other architectures, resulting in build errors
    
      kernel/bpf/core.c: In function ‘___bpf_prog_run’:
      kernel/bpf/core.c:1913:3: error: implicit declaration of function ‘barrier_nospec’
    
    so just make sure to explicitly include the proper <linux/nospec.h>
    header file to make everybody see it.
    
    Fixes: 74e19ef0ff80 ("uaccess: Add speculation barrier to copy_from_user()")
    Reported-by: kernel test robot <lkp@intel.com>
    Reported-by: Viresh Kumar <viresh.kumar@linaro.org>
    Reported-by: Huacai Chen <chenhuacai@loongson.cn>
    Tested-by: Geert Uytterhoeven <geert@linux-m68k.org>
    Tested-by: Dave Hansen <dave.hansen@linux.intel.com>
    Acked-by: Alexei Starovoitov <alexei.starovoitov@gmail.com>
    Signed-off-by: Linus Torvalds <torvalds@linux-foundation.org>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 14dd55c83d61d367b2e63184f2eb6787b486c1af
Author: Xu Yu <xuyu@linux.alibaba.com>
Date:   Fri Jan 19 11:25:40 2024 +0800

    anolis: mm: pagecache_limit: inherit settings of parent memcg
    
    ANBZ: #6666
    
    This makes the child memcg to inherit pagecache_limit settings of parent
    memcg, i.e., memory.pagecache_limit.sync and memory.pagecache_limit.sync.
    
    The memory.pagecache_limit.size does not participate in inheritance.
    
    Signed-off-by: Xu Yu <xuyu@linux.alibaba.com>
    Reviewed-by: Kaihao Bai <carlo.bai@linux.alibaba.com>
    Link: https://gitee.com/anolis/cloud-kernel/pulls/2224
    Signed-off-by: tianyu2 <tianyu2@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 9879a6862bb9fab0e1cc8330355128db583c904b
Author: tianyu2 <tianyu2@kernelsoft.com>
Date:   Fri Jan 19 11:25:39 2024 +0800

    chushi: arm64/config: enable config of pagecache_limit
    
    Enables CONFIG_PAGECACHE_LIMIT on arm64 by default.
    
    Signed-off-by: tianyu2 <tianyu2@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 3fc48a9edb1f5d314e35483506ffbcbf57a33682
Author: tianyu2 <tianyu2@kernelsoft.com>
Date:   Fri Jan 19 11:25:38 2024 +0800

    chushi: mm/memcfg: add pagechache_limit interface for cgroup v2
    
    Like v1, add pagecache_limit support for cgroup v2. The interfaces
    are exactly same with v1.
    
    Signed-off-by: tianyu2 <tianyu2@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 1c3af1853d579bd6a2e8a092f36463596703a030
Author: Xin Hao <xhao@linux.alibaba.com>
Date:   Fri Jan 19 11:25:37 2024 +0800

    anolis: mm: pagecache_limit: add memcg asynchronous reclaim support
    
    ANBZ: #3907
    
    This patch add memcg pagecache limit asynchronous reclaim support, since
    pagecache limit asynchronous reclaim is scheduled by workqueue, it could
    do more work than synchronous reclaim, i.e. write out dirty page, etc,
    and in order to minimize the performance jitter when dirty pages to be
    reclaimed, we only enable dirty pages to be reclaimed when priority value
    is smaller than DEF_PRIORITY - 2, and the reclaim must be in asynchronous
    scenario.
    
    Signed-off-by: Xin Hao <xhao@linux.alibaba.com>
    Reviewed-by: Xu Yu <xuyu@linux.alibaba.com>
    Reviewed-by: Rongwei Wang <rongwei.wang@linux.alibaba.com>
    Reviewed-by: Kaihao Bai <carlo.bai@linux.alibaba.com>
    Link: https://gitee.com/anolis/cloud-kernel/pulls/1157
    Signed-off-by: tianyu2 <tianyu2@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 3674fb98d6fa794a1eb5e8f9a2e18b6857abc653
Author: Xin Hao <xhao@linux.alibaba.com>
Date:   Fri Jan 19 11:25:36 2024 +0800

    anolis: mm: pagecache_limit: add memcg synchronous reclaim support
    
    ANBZ: #3907
    
    This patch is used to support memcg synchronous reclaim,
    it includes hierarchical attributes, it will also reclaim
    its sublevels memcg pagecache also, we do some optimizations
    to avoid large fluctuations in the direct reclaim path, for
    example, we only allow the mapped pages to be reclaimed
    when priority value is smaller than DEF_PRIORITY - 4.
    
    Signed-off-by: Xin Hao <xhao@linux.alibaba.com>
    Reviewed-by: Xu Yu <xuyu@linux.alibaba.com>
    Reviewed-by: Rongwei Wang <rongwei.wang@linux.alibaba.com>
    Reviewed-by: Kaihao Bai <carlo.bai@linux.alibaba.com>
    Link: https://gitee.com/anolis/cloud-kernel/pulls/1157
    Signed-off-by: tianyu2 <tianyu2@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 8a60840a25c4e00e152c24c35df5f763050b42fa
Author: Xu Yu <xuyu@linux.alibaba.com>
Date:   Fri Jan 19 11:25:35 2024 +0800

    ck: mm,memcg: record latency of memcg wmark reclaim
    
    to #32655467
    
    The memcg background async page reclaim, a.k.a, memcg kswapd, is
    implemented with a dedicated unbound workqueue in 4.19, eliminating
    original kthreads.
    
    However, memcg kswapd will run too frequently, resulting in high
    overhead, page cache thrashing, frequent dirty page writeback, etc., due
    to improper memcg memory.wmark_ratio, unreasonable memcg memor capacity,
    or even abnormal memcg memory usage.
    
    We need to find out the problematic memcg(s) where memcg kswapd
    introduces significant overhead.
    
    This records the latency of each run of memcg kswapd work, and then
    aggregates into the exstat of per memcg.
    
    edit by tianyu2:
    The background async page reclaim function has not been introduced yet,
    this patch only introduces the statistics interface.
    
    Signed-off-by: Xu Yu <xuyu@linux.alibaba.com>
    Reviewed-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: zhongjiang-ali <zhongjiang-ali@linux.alibaba.com>
    Signed-off-by: tianyu2 <tianyu2@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 243dfbf93f21b664915863b32297f893b0abf68c
Author: Xin Hao <xhao@linux.alibaba.com>
Date:   Fri Jan 19 11:25:34 2024 +0800

    anolis: mm: pagecache_limit: add memcg granularity related inferface
    
    ANBZ: #3907
    
    From this patch, the "pagecache_limit" feature begin to support memcg
    granularity pagecache reclaim function, this patch is aimed to add some
    key interfaces to configure this function.
    
    Signed-off-by: Xin Hao <xhao@linux.alibaba.com>
    Reviewed-by: Xu Yu <xuyu@linux.alibaba.com>
    Reviewed-by: Rongwei Wang <rongwei.wang@linux.alibaba.com>
    Reviewed-by: Kaihao Bai <carlo.bai@linux.alibaba.com>
    Link: https://gitee.com/anolis/cloud-kernel/pulls/1157
    Signed-off-by: tianyu2 <tianyu2@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 8a90d91c69eca66ad196094460fc916ee2d0779c
Author: Xin Hao <xhao@linux.alibaba.com>
Date:   Fri Jan 19 11:25:33 2024 +0800

    anolis: mm: pagecache_limit: add this feature support
    
    ANBZ: #3907
    
    The "pagecache limit" feature is used to solve the problem that the
    system has large number memory of pagecache, which may cause
    insufficient remaining memory in the system, and, service performance
    and usage are affected, therefore, in some scenarios, you need to limit
    the pagecache usage to ensure that the remaining memory can meet service
    requirements.
    
    There we just add some basic interfaces for us to optionally enable or
    disable the "pagecache_limit" function.
    
    Signed-off-by: Xin Hao <xhao@linux.alibaba.com>
    Reviewed-by: Xu Yu <xuyu@linux.alibaba.com>
    Reviewed-by: Rongwei Wang <rongwei.wang@linux.alibaba.com>
    Reviewed-by: Kaihao Bai <carlo.bai@linux.alibaba.com>
    Link: https://gitee.com/anolis/cloud-kernel/pulls/1157
    Signed-off-by: tianyu2 <tianyu2@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 53ae8effdf308538ae33750b2282330049a9f422
Author: Xinpeng Liu <liuxinpeng@kernelsoft.com>
Date:   Thu Dec 28 13:13:26 2023 +0000

    arm64/config: Enable rich container in defconfig
    
    For building and testing, enable rich container in defconfig
    
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 32d2e9fc1a322a01963bc52e1b124cc70db292a0
Author: Xiang Zheng <xiang.zheng@linux.alibaba.com>
Date:   Thu Dec 28 13:13:25 2023 +0000

    ck: meminfo: Clean warnings in meminfo_proc_show()
    
    commit 404069ea8523bd4ef1306d0faf5238e041073234 anolis
    
    fix #36380966
    
    If CONFIG_DEBUG_VM is enabled, calling global_node_page_state() with
    NR_SLAB_RECLAIMABLE_B or NR_SLAB_UNRECLAIMABLE_B will cause the
    following warning log:
    
    [   35.563010] WARNING: CPU: 75 PID: 950 at include/linux/vmstat.h:226 meminfo_proc_show+0xbe/0xad0
    [   35.571785] Modules linked in:
    [   35.592472] RIP: 0010:meminfo_proc_show+0xbe/0xad0
    ...
    [   35.616008] RSP: 0018:ffffc9000323bc38 EFLAGS: 00010286
    [   35.621225] RAX: 000000000019800a RBX: 0000000000000000 RCX: 0000000000000000
    [   35.628352] RDX: 000000000019800a RSI: 0000000000000000 RDI: 00000000001a1161
    [   35.635484] RBP: ffff88810394f000 R08: 0000000000000000 R09: 0000000000000040
    [   35.642614] R10: 0000000000000000 R11: 0000000000000000 R12: 0000000000000445
    [   35.649741] R13: 0000000000000076 R14: 0000000000000000 R15: 000000000019800a
    [   35.656872] FS:  00007f76497e8740(0000) GS:ffff888179cc0000(0000) knlGS:0000000000000000
    [   35.664948] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
    [   35.670686] CR2: 00007fff89a86d78 CR3: 0000000109cc6003 CR4: 0000000000770ee0
    [   35.677809] DR0: 0000000000000000 DR1: 0000000000000000 DR2: 0000000000000000
    [   35.684932] DR3: 0000000000000000 DR6: 00000000fffe0ff0 DR7: 0000000000000400
    [   35.692058] PKRU: 55555554
    [   35.694772] Call Trace:
    [   35.697227]  ? kmem_cache_alloc+0xe4/0x1f0
    [   35.701323]  ? browse_rb+0x125/0x160
    [   35.704902]  ? validate_mm+0xb4/0xf0
    [   35.708481]  ? __vma_adjust+0x721/0xc30
    [   35.716323]  ? seq_read_iter+0x351/0x440
    [   35.720241]  seq_read_iter+0xff/0x440
    [   35.723898]  ? mmap_region+0x22f/0x710
    [   35.727643]  proc_reg_read_iter+0x3f/0x70
    [   35.731657]  new_sync_read+0x10f/0x190
    [   35.735408]  vfs_read+0xf1/0x180
    [   35.738631]  ksys_read+0x5f/0xe0
    [   35.741858]  do_syscall_64+0x2d/0x40
    [   35.745437]  entry_SYSCALL_64_after_hwframe+0x44/0xa9
    [   35.750490] RIP: 0033:0x7f7648ec09a0
    ...
    [   35.772813] RSP: 002b:00007fff89a86c68 EFLAGS: 00000202 ORIG_RAX: 0000000000000000
    [   35.780378] RAX: ffffffffffffffda RBX: 00000000024b38e0 RCX: 00007f7648ec09a0
    [   35.787502] RDX: 0000000000000400 RSI: 00007f76497ec000 RDI: 0000000000000003
    [   35.794625] RBP: 00007f7649195380 R08: ffffffffffffffff R09: 0000000000000000
    [   35.801750] R10: 0000000000000022 R11: 0000000000000202 R12: 00007f7649194838
    [   35.808874] R13: 00007f7649194838 R14: 0000000000000d70 R15: 00007f76491955a8
    [   35.815997] ---[ end trace 3961a3972055d1e6 ]-
    
    Use global_node_page_state_pages() instead.
    
    Fixes: 258ca1c67ee6 ("ck: meminfo: Add meminfo support for rich container")
    Signed-off-by: Xiang Zheng <xiang.zheng@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Reviewed-by: Joseph Qi <joseph.qi@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 3422d5ce259681a35f41c62a600849cc6c15d8c1
Author: Yang Shi <yang.shi@linux.alibaba.com>
Date:   Thu Dec 28 13:13:24 2023 +0000

    ck: mm: memcontrol: support background async page
    
    commit 38f573c75655a49ddc330f2c24c2cb0be3e06ffc anolis
    
    to #32655467
    
    Currently when memory usage exceeds memory cgroup limit, memory cgroup
    just can do sync direct reclaim.  This may incur unexpected stall on
    some applications which are sensitive to latency.  Introduce background
    async page reclaim mechanism, like what kswapd does.
    
    Define memcg memory usage water mark by introducing wmark_ratio interface,
    which is from 0 to 100 and represents percentage of max limit.  The
    wmark_high is calculated by (max * wmark_ratio / 100), the wmark_low is
    (wmark_high - wmark_high >> 8), which is an empirical value.  If wmark_ratio
    is 0, it means water mark is disabled, both wmark_low and wmark_high is max,
    which is the default value.
    
    If wmark_ratio is setup, when charging page, if usage is greater than
    wmark_high, which means the available memory of memcg is low, a work
    would be scheduled to do background page reclaim until memory usage is
    reduced to wmark_low if possible.
    
    Define a dedicated unbound workqueue for scheduling water mark reclaim
    works.
    
    Reviewed-by: Gavin Shan <shan.gavin@linux.alibaba.com>
    Reviewed-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Yang Shi <yang.shi@linux.alibaba.com>
    Signed-off-by: zhongjiang-ali <zhongjiang-ali@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit caff931842353f35de5e7a1adaa1506da40de6f6
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:23 2023 +0000

    ck: sched: Maintain "nr_uninterruptible" in runqueue
    
    commit 24df425e872fa389b97235ccea8cf311aebd9e3f anolis
    
    to #34559224
    
    It's relatively easy to maintain nr_uninterruptible in scheduler
    compared to doing it in cpuacct, we assume that "cpu,cpuacct" are
    bound together, so that it can be used for per-cgroup load.
    
    This will be needed to calculate per-cgroup load average later.
    
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 215331fecb5c88b28304d67357c921560cfca3c7
Author: Erwei Deng <erwei@linux.alibaba.com>
Date:   Thu Dec 28 13:13:22 2023 +0000

    anolis: Kconfig: RICH_CONTAINER should select SCHED_SLI.
    
    commit 4fe7b67bad6d5f22e6574e8e6364529eea56df0e anolis
    
    ANBZ: #68
    
    The SCHED_SLI should be setted automatically when RICH_CONTAINER is
    setted. If RICH_CONTAINER is opened and SCHED_SLI closed, it makes no
    sense to open the rich container.
    
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit bc5260c041140bcfe43a26926954e3d764938403
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:21 2023 +0000

    ck: cpuinfo: Add cpuinfo support of cpu quota and cpu shard
    
    commit 4f9492beb19adef5c17ffbbf1da000fa0e59df57 anolis
    
    to #34559224
    
    lxcfs supports rich container cpuinfo from cpu quota, also sigma
    cpushare has the requirement of getting cpuinfo from cpu.shares.
    
    Thus, introduce new knobs to support these:
    /proc/sys/kernel/rich_container_cpuinfo_source
    - 0 uses cpu quota "quota/period" by default.
      It will fall back to use cpuset.cpus if quota not set.
    - 1 uses cpuset.cpus.
    - 2 uses cpushare "cpu.shares/1024" (1024 can be configured below)
    
    /proc/sys/kernel/rich_container_cpuinfo_sharesbase
    - when rich_container_cpuinfo_source is 2, this is the divisor.
    
    Note that, after faking cpuinfo in dockers, it's impossible to
    make /proc/stat match them accordingly, but we only care about
    the following stats not /proc/stat:
    /proc/cpuinfo, sysfs online and /proc/meminfo
    
    These feature depends on CONFIG_RICH_CONTAINER_CG_SWITCH=n.
    
    Reviewed-by: Alex Shi <alex.shi@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 4b8e85adb80ee78bf2a47297f4d95ac750035203
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:20 2023 +0000

    ck: make the rich container support k8s.
    
    commit 10e80972cba8714be6a2a81997cce2f11028fc44 anolis
    
    to #34559224
    
    Make the rich container support k8s in different ways, which the one is
    using the global switch when the CONFIG_RICH_CONTAINER_CG_SWITCH is not
    seted, and the other is using per cgroup switch when the config is seted.
    
    For the per cgroup switch: (CONFIG_RICH_CONTAINER_CG_SWITCH = y)
    
    For k8s shared pidns pod, all the containers under this pod share
    the same pid_namespace, and the namespace child_reaper lives in a
    special container called "pause". Thus we can't use child_reaper
    as the rich container information any more. Instead, we introduce
    a new cgroup interface "cgroup.rich_container_source" to let users
    (pouch) to involve in, the rich container kernel code will search
    from current cgroup upwards until the first cgroup with this file
    set with nonzero value, and use this cgroup as the data source of
    the rich container. If not found, fallback to the default cgroup
    containing the child_reaper.
    
    New knob "cgroup.rich_container_source":
     default value 0, children don't inherit.
    
    e.g.,
       pod (shared pidns)
         /    |    \
       c1    c2   pause
    
    If explicitly set pod's cgroup.rich_container_source(cpuacct, cpuset
    and memory subsys) to be 1, "c1" or "c2" will reflect the statistics
    of "pod" like:
     echo 1 > /sys/fs/cgroup/cpuacct/.../pod/cgroup.rich_container_source
     echo 1 > /sys/fs/cgroup/cpuset/.../pod/cgroup.rich_container_source
     echo 1 > /sys/fs/cgroup/memory/.../pod/cgroup.rich_container_source
    
    For the global switch: (CONFIG_RICH_CONTAINER_CG_SWITCH = n)
    
    For k8s, multpile containers share one pid_namespace, the child
    reaper lives in one special "pause" container amongst.
    
    Then we should use current other than the child reaper to get
    the information, thus it deserves a runtime interface.
    
    Introduce "/proc/sys/kernel/rich_container_source":
     - 0 means to use cgroups of "current" by default.
     - 1 means to use cgroups of "child reaper".
    
    When enable preempt_rt,spin_lock/unlock_irqsave should be
    raw_spin_lock/unlock_irqsave
    
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    
    [ Shile: fixed the conflicts with
            fe8a4afd7c2 (ck: proc/uptime: Add uptime support for rich container) ]
    Signed-off-by: Shile Zhang <shile.zhang@linux.alibaba.com>
    Acked-by: Erwei Deng <erwei@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 2c73ccacf9c2f9d4aa57f3d682b18b258879dde4
Author: Erwei Deng <erwei@linux.alibaba.com>
Date:   Thu Dec 28 13:13:19 2023 +0000

    ck: sysctl: set different default value for rich container.
    
    commit 56928a990b3fe91e4df5b936c3e228337321ce9e anolis
    
    to #34559224
    
    Set different default value for rich container, like:
    
    /proc/sys/kernel/rich_container_enable is opened in host default, and
    closed in guest.
    
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 0f91935126b17e88c7b2c5adbba62f9a1d255fc4
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:18 2023 +0000

    ck: sched: Introduce load 1/5/15 for running tasks
    
    commit 7b6e135cc14e01704adfb475f71985c847645cf1 anolis
    
    to #34559224
    
    Traditional load 1/5/15 includes both running and uninterruptible tasks,
    sometimes we need to distinguish the two types of loads, thus adding
    a separate load 1/5/15 for running tasks only.
    
    Aone task: https://aone.alibaba-inc.com/task/13611858
    Differential Revision: https://aone.alibaba-inc.com/code/D394511
    
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Reviewed-by: Shanpei Chen <shanpeic@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 99d52dc65945cdc19d527ead1d188e7381e36b84
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:17 2023 +0000

    ck: sched/fair: Add parent_wait_contrib statistics
    
    commit 70c4afd77abc5ba9983b88c41bd1e4ff2192ea26 anolis
    
    to #34559224
    
    Add a new field "parent_wait_contrib" in struct sched_statistics,
    it means parent wait_sum during this se running, i.e. preempted
    by other groups outside the parent group.
    
    For a cgroup se:
    "sum_exec_runtime" stands for "ON CPU" time.
    "sum_exec_runtime + wait_sum" stands for "Serve" time.
    "wait_sum" stand for "Queue" time.
    "parent_wait_contrib" stands for "Queue other" time.
    "wait_sum - parent_wait_contrib" stands for "Queue self" time.
    
    This is useful for containers collision analysis.
    
    Differential Revision: https://aone.alibaba-inc.com/code/D394787
    
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Reviewed-by: Shanpei Chen <shanpeic@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit a5d1aabbe0a15bd1aebd012a6b8c02c156a2395b
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:16 2023 +0000

    ck: meminfo: Add meminfo support for rich container
    
    commit 63523d26cae2ce282457f821a917c15297ff21c5 anolis
    
    to #34559224
    
    Make /proc/meminfo container aware.
    
    "free" command will show the memory cgroup information of the rich
    container.
    
    Reviewed-by: Alex Shi <alex.shi@linux.alibaba.com>
    Reviewed-by: Yang Shi <yang.shi@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 655e364d72482ac2c3b38800eb396606f2d8c43b
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:15 2023 +0000

    ck: Revert "sched/debug: Use task_pid_nr_ns in /proc/$pid/sched"
    
    commit cf9cd1aa3568686b7497f4f16a960cb2157b1a31 anolis
    
    to #34559224
    
    We don't care the docker environment detection internally, and
    several business relies on it, revert it for 4.9 compatibility
    to avoid trouble.
    
    This reverts commit 74dc3384fc7983b78cc46ebb1824968a3db85eb1.
    
    Conflicts:
            fs/proc/base.c
    
    Acked-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 19e50665393f34ead1ddbf004ccea6b5eee22f55
Author: Michael Wang <yun.wang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:14 2023 +0000

    ck: sched: introduce asynchronous cgroup load calculation.
    
    commit 5100a70f1c2a36413706a4733b6a2e3b1f0d20e2 anolis
    
    to #34559224
    
    Nowadays there are too much cgroups with deep hierarchy,
    to calculate the load for all of them together take a
    very long time, with irq disabled.
    
    This leadinto a big performance issue in our production,
    so move the work into a dedicated kthread, although the
    work still take long time, but it won't disable the irq
    and preempt still possible.
    
    The sideeffect of this way is the load calc period of
    cpuacct will be not so precisely 5HZ, however, since the
    calculation itself takes too long, either way got this
    problem anyway.
    
    The feature is enabled by default, could turn off it with:
      echo 0 > /proc/async_load_calc
    
    Reviewed-by: Shanpei Chen <shanpeic@linux.alibaba.com>
    Signed-off-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 097acb7734e75c2088f8982b07d6a1ef7853e013
Author: Yihao Wu <wuyihao@linux.alibaba.com>
Date:   Thu Dec 28 13:13:13 2023 +0000

    ck: sched: Add SLI switch for cpuacct
    
    commit 8ec6770e17042cd29e6399415dc50fc8e0a9727a anolis
    
    to #34559224
    
    Add an interface to switch on/off some heavy calculation of CPU SLI
    features. This interface allows user to control of which cpuacct SLI
    needs to be tracked. Huge overhead can be reduced, when there are too
    many cgroups. The switch is on for rich containers and pod cgroups
    by default.
    
    Signed-off-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Signed-off-by: Shanpei Chen <shanpeic@linux.alibaba.com>
    Reviewed-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit c9efd1f55cf19f9dc5877eb08acd163ba559d6a6
Author: Yihao Wu <wuyihao@linux.alibaba.com>
Date:   Thu Dec 28 13:13:12 2023 +0000

    ck: sched: add kconfig SCHED_SLI
    
    commit 62381affeb4b66c61da53b3eaf40046b25ec0f10 anolis
    
    to #34559224
    
    This introduces the new bool kconfig SCHED_SLI, determining whether the
    scheduler SLI feature should be built-in or not.
    
    Signed-off-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Shanpei Chen <shanpeic@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 5e8bdd21671c1bf7688be75dae1eabad84268373
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:11 2023 +0000

    ck: fs,quota: Restrict privileged hardlimit in rich container
    
    commit 2a4f7b8f6db72dbed9a3ac215276e34ca383ae85 anolis
    
    to #34559224
    
    https://aone.alibaba-inc.com/code/D521816
    
    For CAP_SYS_RESOURCE privileged users, fs quota's hardlimit is ignored.
    
    But in alibaba rich container, we expect all users including privileged
    ones having its quota limited.
    
    Reviewed-by: Joseph Qi <joseph.qi@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 2a4070b06c9fc8665ce94822e48091b9bbf2e4ea
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:10 2023 +0000

    ck: pidstat: Add task uptime support for rich container
    
    commit 05976d06a8ce2d694838a1cefbee8fcaa2704466 anolis
    
    to #34559224
    
    Make /proc/pid/stat task uptime container aware.
    
    "ps" in the container will show the time elapsed based on
    the container's initial task creation time.
    
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit baed4485e6c7d835f48a12c6dcbe3c6453d2327b
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:09 2023 +0000

    ck: proc/uptime: Add uptime support for rich container
    
    commit ed88a228ce03041baae1f4eaba937a351a8b2b46 anolis
    
    to #34559224
    
    Make /proc/uptime container aware.
    
    "uptime" in the container will show the time elapsed based on
    the container's initial task creation time.
    
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    
    [ Shile: fixed the conflicts with
            f09e1a2d2c74f (fs/proc/uptime.c: Fix idle time reporting in /proc/uptime) ]
    Signed-off-by: Shile Zhang <shile.zhang@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit ced65a3013a5c6900328cb7b2ddb1ba3842304c0
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:08 2023 +0000

    ck: proc/loadavg: Add load support for rich containr
    
    commit e8f978bce8c36cc7b7ce38bddac450df0c2ab634 anolis
    
    to #34559224
    
    Fetch nr_running and nr_uninterruptible from scheduler(cpu cgroup)
    and use them to calculate per-cgroup load like system global load.
    
    Note that calc_cgroup_load() walks the whole hierarchy and calculate
    load periodically, it can cause overhead if too many cpu cgroups.
    
    Make /proc/loadavg container aware.
    
    "uptime" command will show the per-cgroup load of the rich container.
    
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 94cd846032be4eccb4d3eea104bf55ceb2ca8540
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:07 2023 +0000

    ck: proc/stat: Add top support for rich container
    
    commit 8ffa3ae7708c3bf4fccd6a31b271d64fde4ec200 anolis
    
    to #34559224
    
    Add in_rich_container() helper to support rich container.
    
    Make /proc/stat container aware.
    
    E.g. cpuset.cpus is 4-7, then it will show 4-cpu top data in
    the rich container.
    
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit a4f0468f4281ab52d369c7365ff035303bcfdb80
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:06 2023 +0000

    ck: pidns: Support rich container switch on/off
    
    commit 23424484374ffb96ce58152da89ad9770a655180 anolis
    
    to #34559224
    
    Introduce "/proc/sys/kernel/rich_container_enable" to control
    rich container at runtime. Default off.
    
    Reviewed-by: Alex Shi <alex.shi@linux.alibaba.com>
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 4321fe5567415a2db6891f30af2fe9af4ca3e86e
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:05 2023 +0000

    ck: sysfs/cpu: Add online cpus support for rich container
    
    commit ae355c54e2f616db3e7d066359cda7681c9bbbab anolis
    
    to #34559224
    
    Make /sys/devices/system/cpu/online container aware.
    
    E.g. cpuset.cpus is 4-7, then it will show "4-7" in
    the rich container.
    
    Reviewed-by: Alex Shi <alex.shi@linux.alibaba.com>
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 21fedffca372debc68ee3081452dc85847f84d0f
Author: zou cao <zoucao@linux.alibaba.com>
Date:   Thu Dec 28 13:13:04 2023 +0000

    ck: arm64: cpuinfo: Add cpuinfo support for rich container
    
    commit 3f68e71fbd3055e09c840cc7541d6985a0192974 anolis
    
    to #34559224
    
    add arm64 cpuinfo support for rich container
    
    Reviewed-by: Alex Shi <alex.shi@linux.alibaba.com>
    Signed-off-by: zou cao <zoucao@linux.alibaba.com>
    Reviewed-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 608f3ae2e89ea5beff0914f29fb93b1428399762
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:03 2023 +0000

    ck: x86: cpuinfo: Add cpuinfo support for rich
    
    commit 64ff362e1c8e9d99259016f6d24e7443519acc9a anolis
    
    to #34559224
    
    Make /proc/cpuinfo container aware.
    
    E.g. cpuset.cpus is 4-7, then it will show as the faked cpu0~cpu3
    from the rich container.
    
    Reviewed-by: Alex Shi <alex.shi@linux.alibaba.com>
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 049e45af37972e7979eb44eb960777256a098ecf
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:02 2023 +0000

    ck: configs: Enable rich container
    
    commit 5e92bbe50d9134ec4958271f0c942dcd8387c906 anolis
    
    to #34559224
    
    Enable CONFIG_RICH_CONTAINER in all configure files,
    for both x86 and arm64.
    
    It is off by default, to turn it on:
     echo 1 > /proc/sys/kernel/rich_container_enable
    
    Reviewed-by: Alex Shi <alex.shi@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit f06270429ef2d95076881bede5adb115f6857e43
Author: Yihao Wu <wuyihao@linux.alibaba.com>
Date:   Thu Dec 28 13:13:01 2023 +0000

    ck: cpuacct: Export nr_running & nr_uninterruptible
    
    commit 2ac1e4a62b55f0b76c7ec58a1213003939a1a3bb anolis
    
    to #34559224
    
    cpu cgroup's nr_running and nr_uninterruptible are useful
    for troubleshooting. Export them in cpuacct.proc_stat.
    
    Reviewed-by: Shanpei Chen <shanpeic@linux.alibaba.com>
    Signed-off-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 226569e36c7ee358a526b8f0f019708e7e538d12
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:13:00 2023 +0000

    ck: cpuacct/proc_stat: Consider isolcpus
    
    commit 46a29f2fe88bfe858c1bbd31bc35acbd4432a307 anolis
    
    to #34559224
    
    When "isolcpus=" is passed, skip all its accountings.
    
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Tested-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit bb835091beb4b373549dd69a04ed97ae9458c1d8
Author: Xunlei Pang <xlpang@linux.alibaba.com>
Date:   Thu Dec 28 13:12:59 2023 +0000

    ck: cpuacct: export cpuacct.proc_stat interface
    
    commit 031ac4c31a41eb7f597fb076e151be1085850b40 anolis
    
    to #34559224
    
    Add the cgroup file "cpuacct.proc_stat", we'll export per-cgroup
    cpu usages and some other scheduler statistics in this interface.
    
    Reviewed-by: Michael Wang <yun.wang@linux.alibaba.com>
    Signed-off-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Erwei Deng <erwei@linux.alibaba.com>
    Reviewed-by: Yihao Wu <wuyihao@linux.alibaba.com>
    Acked-by: Xunlei Pang <xlpang@linux.alibaba.com>
    Signed-off-by: Xinpeng Liu <liuxinpeng@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 624e62f471b55dca6ef737dd3842e2884d260acc
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Wed Sep 27 14:44:41 2023 +0800

    arm64: defconfig: add option and its dependency for CONFIG_PHOTON_TOOLS
    
    Add option CONFIG_PHOTON_TOOLS and
    hook/trace relevant option for photon tool.
    
    Signed-off-by: Zijiang Huang <huangzijiang@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit e89c9e717f40084c49ed1f7616f4c6a0f7b6d532
Author: Zijiang Huang <huangzijiang@kernelsoft.com>
Date:   Mon Sep 25 15:06:01 2023 +0800

    tools/photon_tools: add user tool for diagnosing irq delay
    
    this command line works with photon-tools kernel module to diagnose irq
    latency, it has different options like activate,deactivate,configure to
    facilitate troubleshotting.
    
    Signed-off-by: Zijiang Huang <huangzijiang@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 9bfe7f34803147afccb62d9a9ad549c70cde847d
Author: Zijiang Huang <huangzijiang@kernelsoft.com>
Date:   Mon Sep 25 14:24:54 2023 +0800

    char: photon_tools: add tools for diagnosing irq delay
    
    many code path choose to irq-disable to protect structures, which may
    cause noticeable delay if it does too much things when in critical section.
    
    Signed-off-by: Zijiang Huang <huangzijiang@kernelsoft.com>
    Reviewed-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 4829807aae65f175645d75c1569df963d282c8ac
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Thu Jul 13 10:34:11 2023 +0800

    lib/test_trace_mq_msg: add tracepoint hook example for load/store_msg
    
    this is a messaqge queue tracepooint tester, provide am example hook to
    ensure its usability.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit e9d65e7912f9295589756bd1f6a059726ba8c75f
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Wed Jul 12 16:06:25 2023 +0800

    ipc/mqueue: add tracepoints for message load and store
    
    This patch adds tracepoints to load_msg and store_msg, which would helps
    if any message get lost or corrupted when traversing through kernel.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 0349e3c35759b11db6cdccca3a68eddf5d6696e6
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Wed Jul 12 14:13:57 2023 +0800

    chushi: kabi: add reserved fields for core structure of message queue
    
    add reserved fields to msg_msg for kernel binary interface compatibility
    or emergency bug fix. and initialize them to zero when allocated.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit d4d3219a037e80cb2a944819d55c0ffd0b1d5aa1
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Fri Feb 17 17:18:09 2023 +0800

    arm64: config: enable kfence by default
    
    默认在代码层面上使能kfence.
    实际部署时可从启动项参数设置 kfence.sample_interval 为0或非零值,
    来关闭和打开该功能.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit a1a394c364a244ec1970c5db589eba4bc39ccb0f
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Wed Feb 8 17:37:32 2023 +0800

    selftests/rt_wq: add real-time workqueue selftest
    
    为系统中的实时工作队列增加功能测试.
    
    1,命令行工具在多个实时用户线程中不断进行浮点计算.
    2,同时通过test_rt_wq模块提供的文件接口向实时队列提交临时任务.
    以此验证在高优先级用户程序争用cpu的情况下，内核实时队列能否
    及时得到调度并执行完成.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>
    Reviewed-by: Baoyou Xie<xiebaoyou@kernelsoft.com>

commit aa07d42490a7ca530a4ccc061d0d5c383803ddec
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Wed Feb 8 17:37:31 2023 +0800

    lib/test_rt_wq: add testing support for real-time workqueue
    
    此驱动向系统注册了2个文件接口,用户工具可通过读写文件来
    提交临时任务到实时工作队列中,进而检验其功能是否正常.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>
    Reviewed-by: Baoyou Xie<xiebaoyou@kernelsoft.com>

commit 7f7d4194bde6e5ba64579e12374541fe93b4129a
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Fri Jan 13 16:48:47 2023 +0800

    workqueue: introduce real-time workqueue
    
    当系统中存在长时间运行的实时任务时，会阻塞工作任务的正常运行.
    本补丁提供一种新的工作队列.支持将工作任务运行在实时线程中.以
    避免被实时任务饿死.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>
    Reviewed-by: Baoyou Xie<xiebaoyou@kernelsoft.com>

commit 5d0c683a77ca28653f4204ff67768b1f779f257f
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Fri Jan 13 22:23:51 2023 +0800

    arm64: add config option for real-time workqueue
    
    修改arch/arm64/Kconfig.open-sdv，增加实时工作队列选项.
    使能后可避免工作队列被实时进程饿死.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 7cfe1804c4fbe1eeebd1a4d8ed02be8fc3c0c5e0
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Thu Jan 12 19:28:51 2023 +0800

    sched/core: optimize __cond_resched_lock for real-time scenarios
    
    在实时性系统中,例如汽车操作系统,如果没有打开PREEMPT配置选项,
    那么内存回收流程可能长时间持有锁并导致IO子系统长达1秒以上的延
    迟,最后形成惊群效应,整体负载过高.
    在座舱域,某此系统并不会打开PREEMPT配置,在这种情况下,需要将
    本功能使能.
    在打开PREEMPT配置时，使能本功能并不会带来负面作用.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>
    Reviewed-by: Baoyou Xie<xiebaoyou@kernelsoft.com>

commit e15bb762bf9ee9311e4de8376ef7112aab34db6b
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Thu Jan 12 19:28:50 2023 +0800

    arm64: add config menu for opensdv specific sched optimization
    
    修改arch/arm64/Kconfig,增加opensdv调度优化选项.
    新增arch/arm64/Kconfig.open-sdv.当系统内存与io压力很大,而且
    抢占未打开时，该选项可减小调度延迟.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>
    Reviewed-by: Baoyou Xie<xiebaoyou@kernelsoft.com>

commit 57d8538415bb48a5b833d192411d05c6a69453a1
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Tue Feb 7 15:38:15 2023 +0800

    README: 更新产品名称
    
    产品名称调整.
    中文名称统一为 础光 Linux
    英文名称统一为 Photon Linux
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>

commit 105d3f17544b366bd74500e5ea0088a0e07cbe00
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Fri Feb 3 09:32:01 2023 +0800

    新增README.md,包含产品介绍,初始安装与配置指导
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>
    Reviewed-by: Sophie Chen <chenfei@kernelsoft.com>

commit 77e4fb4c1878fe1f4f4ae70a85ca926e2da7894e
Author: Jiaolong He <hejiaolong@kernelsoft.com>
Date:   Wed Jan 18 13:49:03 2023 +0800

    config: move files under configs/ to their arch directory
    
    无功能改动. 遵循惯例,将配置移动到正确的目录.
    分别移动configs目录中文件至arch/x86/configs,arch/arm64/configs.
    
    Signed-off-by: Jiaolong He <hejiaolong@kernelsoft.com>
    Reviewed-by: Baoyou Xie<xiebaoyou@kernelsoft.com>

commit d4515970e04643a7da1504eef6624ed03485da2f
Author: Hengxing Wu <wuhengxing@kernelsoft.com>
Date:   Sat Jan 28 14:38:48 2023 +0800

    增加quick-start.sh编译脚本
    
    使用以下命令通过Qemu启动kernel
            bash quick-start.sh devel
            bash quick-start.sh
    
    Signed-off-by: Hengxing Wu <wuhengxing@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit e5c4dc0c162ab1cb2eb4279be4975aaf58ecf3c4
Author: Hengxing Wu <wuhengxing@kernelsoft.com>
Date:   Sat Jan 28 14:35:29 2023 +0800

    .gitignore增加新的忽略目录条目
    
    增加 'build/' 忽略目录
    
    Signed-off-by: Hengxing Wu <wuhengxing@kernelsoft.com>
    Reviewed-by: Baoyou Xie <xiebaoyou@kernelsoft.com>

commit 86f90f5bb1958b4f28afa28292f659b5360584ca
Author: hejiaolong <hejiaolong@kernelsoft.com>
Date:   Tue Dec 27 17:36:49 2022 +0800

    chushi: configs: add x86 and raspberry pi-4b base configuration file
    
    新增两个文件:
    pi4b_defconfig 用于raspberry pi 4b型号支持
    x86_64_defconfig 用于通用x86机器支持
    
    Signed-off-by: hejiaolong <hejiaolong@kernelsoft.com>

commit 6dea51c470dc83bafdc09861e9bfcdfa0bf2d909
Author: hejiaolong <hejiaolong@kernelsoft.com>
Date:   Tue Dec 27 16:00:50 2022 +0800

    chushi: kabi: add reserved fields in core structures.
    
    在关键数据结构中增加保留字段,以保障内核二进制接口兼容,
    同时这些字段也可用于紧急修复.
    
    the following fields involved:
            PCI:
            struct pci_sriov
            struct pci_dev
            struct pci_bus
            struct pci_driver
    
            block:
            struct bio_integrity_payload
            struct bio_set
            struct bdi_writeback
            struct backing_dev_info
            struct blkcg
            struct blkcg_policy
            struct queue_limits
            struct request_queue
            struct block_device_operations
            struct blk_mq_hw_ctx
            struct blk_mq_tag_set
            struct blk_mq_queue_data
            struct blk_mq_ops
            struct block_device
            struct bio
            struct bsg_job
            struct hd_struct
            struct gendisk
    
            cgroup:
            struct cgroup_subsys_state
            struct css_set
            struct cgroup_root
            struct cgroup_subsys
    
            io-sched:
            struct elevator_mq_ops
            struct elevator_type
    
            fs:
            struct address_space
            struct readahead_control
            struct writeback_control
    
            firmware:
            struct fwnode_handle
    
            timer:
            struct hrtimer
            struct timer_list
    
            irq:
            struct irq_desc
            struct irq_domain
            struct irq_data
            struct irq_work
    
            mm:
            struct mempolicy
            struct mempool_s
            struct vmem_altmap
            struct dev_pagemap_ops
            struct dev_pagemap
            struct vm_fault
            struct vm_operations_struct
            struct vm_area_struct
            struct mm_struct
            struct zone
            struct pglist_data
            struct shrinker
            struct swap_info_struct
    
            net:
            struct net_device_ops
            struct xt_target
            struct sk_buff
            struct dst_entry
            struct dst_ops
            struct fib_rule
            struct sock
    
            sched:
            struct sched_info
            struct load_weight
            struct sched_avg
            struct sched_statistics
            struct sched_entity
            struct sched_rt_entity
            struct sched_dl_entity
            struct task_struct
            struct sched_domain_shared
            struct sched_domain
            struct user_struct
            struct cpuacct
            struct cpudl
            struct numa_group
            struct rt_bandwidth
            struct dl_bandwidth
            struct dl_bw
            struct cfs_bandwidth
            struct task_group
            struct cfs_rq
            struct rt_rq
            struct dl_rq
            struct root_domain
            struct rq
            struct sched_group_capacity
            struct sched_group
            struct sched_class
    
            signal:
            struct signal_struct
    
            scsi:
            struct scsi_disk
            struct scsi_cmnd
            struct scsi_device
            struct scsi_target
            struct scsi_host_template
            struct Scsi_Host
    
    Signed-off-by: hejiaolong <hejiaolong@kernelsoft.com>

commit 3a497f006619ec09463ecc10f4e94b0814935082
Author: Yongbo Zhang <zhangyongbo@kernelsoft.com>
Date:   Thu Aug 18 16:02:26 2022 +0800

    arm64: configs: try to change print of "uname -r" to 5.10.128-22.08.chushi.rt.aarch64
    
    The default output of "uname -r" is 5.10.128-dirty. But would like to
    change it to 5.10.128-22.08.chushi.rt.aarch64. Unfortunately, it always
    outputs 5.10.128-22.08.chushi.rt.aarch64+.
    
    The change of scripts/setlocalversion removes this +.
    
    Signed-off-by: Yongbo Zhang <zhangyongbo@kernelsoft.com>

commit 470ba517226e4551dc6ce9ab773b4bd2f282f2ad
Author: Yongbo Zhang <zhangyongbo@kernelsoft.com>
Date:   Thu Aug 18 15:48:44 2022 +0800

    arm64: dts: rockchip: add basic dts for OK3399-C board
    
    OK3399-C.dts is a port based on rk3399-rockpro64.dts. Currently
    only the most basic support for the OK3399-C board is provided,
    and many peripherals may not work properly.
    
    Signed-off-by: Yongbo Zhang <zhangyongbo@kernelsoft.com>

