SM1:BL:511f6b:81ca2f;FEAT:A0F83180:20282000;POC:F;RCY:0;EMMC:800;NAND:81;SD?:0;SD:0;READ:0;0.0;CHK:0;
bl2_stage_init 0x01
bl2_stage_init 0x81
hw id: 0x0000 - pwm id 0x01
bl2_stage_init 0xc1
bl2_stage_init 0x02

no sdio debug board detected
L0:00000000
L1:00000703
L2:00008067
L3:15000020
S1:00000000
B2:20282000
B1:a0f83180

TE: 337476

BL2 Built : 22:54:32, Apr 28 2020. g12a ga659aac-dirty - changqing.gao@droid11

Board ID = 1
Set cpu clk to 24M
Set clk81 to 24M
Use GP1_pll as DSU clk.
DSU clk: 1200 Mhz
CPU clk: 1200 MHz
Set clk81 to 166.6M
DDR driver_vesion: LPDDR4_PHY_V_0_1_15 build time: Apr 28 2020 22:54:28
board id: 1
Load FIP HDR from SD, src: 0x00010200, des: 0xfffd0000, size: 0x00004000, part: 0
fw parse done
Load ddrfw from SD, src: 0x00030200, des: 0xfffd0000, size: 0x0000c000, part: 0
Load ddrfw from SD, src: 0x0002c200, des: 0xfffd0000, size: 0x00004000, part: 0
PIEI prepare done
fastboot data load
fastboot data verify
verify result: 255
Cfg max: 2, cur: 1. Board id: 255. Force loop cfg
DDR4 probe
ddr clk to 1320MHz
Load ddrfw from SD, src: 0x00014200, des: 0xfffd0000, size: 0x0000c000, part: 0

dmc_version 0001
Check phy result
INFO : End of initialization
INFO : End of read enable training
INFO : End of fine write leveling
INFO : End of read dq deskew training
INFO : End of MPR read delay center optimization
INFO : End of Write leveling coarse delay
INFO : End of write delay center optimization
INFO : End of read delay center optimization
INFO : End of max read latency training
INFO : Training has run successfully!
1D training succeed
Load ddrfw from SD, src: 0x00020200, des: 0xfffd0000, size: 0x0000c000, part: 0
Check phy result
INFO : End of initialization
INFO : End of 2D read delay Voltage center optimization
INFO : End of 2D write delay Voltage center optimization
INFO : Training has run successfully!

R0_RxClkDly_Margin==106 ps 9
R0_TxDqDly_Margi==106 ps 9


R1_RxClkDly_Margin==0 ps 0
R1_TxDqDly_Margi==0 ps 0

 dwc_ddrphy_apb_wr((0<<20)|(2<<16)|(0<<12)|(0xb0):0001

soc_vref_reg_value 0x 0000004f 0000004e 0000004f 00000050 0000004e 00000051 00000051 0000004c 0000004c 0000004e 0000004f 0000004e 0000004e 0000004c 0000004c 0000004a 0000004f 0000004f 00000051 00000050 0000004f 0000004f 00000050 00000050 00000051 0000004f 00000050 00000050 0000004f 00000050 00000051 0000004f dram_vref_reg_value 0x 00000020
2D training succeed
aml_ddr_fw_vesion: LPDDR4_PHY_V_0_1_15 build time: Jun 18 2019 20:29:43
auto size-- 65535DDR cs0 size: 2048MB
DDR cs1 size: 2048MB
DMC_DDR_CTRL: 00700024DDR size: 3928MB
cs0 DataBus test pass
cs1 DataBus test pass
cs0 AddrBus test pass
cs1 AddrBus test pass

non-sec scramble use zero key
ddr scramble enabled

100bdlr_step_size ps== 473
result report
boot times 0Enable ddr reg access
Load FIP HDR from SD, src: 0x00010200, des: 0x01700000, size: 0x00004000, part: 0
Load BL3X from SD, src: 0x0003c200, des: 0x0172c000, size: 0x0009c000, part: 0
0.0;M3 CHK:0;cm4_sp_mode 0
MVN_1=0x00000000
MVN_2=0x00000000
[Image: g12a_v1.1.3386-3b31431 2019-05-21 10:41:54 luan.yuan@droid15-sz]
OPS=0x10
ring efuse init
2b 0c 10 00 01 18 1f 00 00 09 36 30 43 57 50 50
[0.017318 Inits done]
secure task start!
high task start!
low task start!
run into bl31
NOTICE:  BL31: v1.3(release):4fc40b1
NOTICE:  BL31: Built : 15:57:33, May 22 2019
NOTICE:  BL31: G12A normal boot!
NOTICE:  BL31: BL33 decompress pass
ERROR:   Error initializing runtime service opteed_fast


U-Boot 2015.01 (Jun 17 2020 - 10:07:21)

DRAM:  3.5 GiB
Relocation Offset is: d6ef0000
spi_post_bind(spifc): req_seq = 0
register usb cfg[0][1] = 00000000d7f843a0
MMC:   aml_priv->desc_buf = 0x00000000d3ee07c0
aml_priv->desc_buf = 0x00000000d3ee2b00
SDIO Port C: 0, SDIO Port B: 1
card in
co-phase 0x2, tx-dly 0, clock 400000
co-phase 0x2, tx-dly 0, clock 400000
co-phase 0x2, tx-dly 0, clock 400000
co-phase 0x2, tx-dly 0, clock 400000
co-phase 0x2, tx-dly 0, clock 40000000
aml_sd_retry_refix[983]:delay = 0x0,gadjust =0x162000
[mmc_startup] mmc refix success
[mmc_init] mmc init success
In:    serial
Out:   serial
Err:   serial
vpu: error: vpu: check dts: FDT_ERR_BADMAGIC, load default parameters
vpu: driver version: v20190313
vpu: detect chip type: 12
vpu: clk_level default: 7(666667000Hz), max: 7(666667000Hz)
vpu: clk_level = 7
vpu: vpu_power_on
vpu: set_vpu_clk
vpu: set clk: 666667000Hz, readback: 666666667Hz(0x100)
vpu: set_vpu_clk finish
vpu: vpu_module_init_config
vpp: vpp_init
vpp: g12a/b osd1 matrix rgb2yuv ..............
vpp: g12a/b osd2 matrix rgb2yuv..............
vpp: g12a/b osd3 matrix rgb2yuv..............
cvbs: cpuid:0x2b
cvbs_config_hdmipll_g12a
cvbs_set_vid2_clk
reading boot-logo.bmp.gz
** Unable to read file boot-logo.bmp.gz **
reading boot-logo.bmp
** Unable to read file boot-logo.bmp **
movi: the partiton 'logo' is reading...
[OSD]check dts: FDT_ERR_BADMAGIC, load default fb_addr parameters
[OSD]set initrd_high: 0x3d800000
[OSD]fb_addr for logo: 0x3d800000
[OSD]check dts: FDT_ERR_BADMAGIC, load default fb_addr parameters
[OSD]fb_addr for logo: 0x3d800000
[OSD]VPP_OFIFO_SIZE:0xfff01fff
[CANVAS]canvas init
[CANVAS]addr=0x3d800000 width=3840, height=1440
cvbs: outputmode[1080p60hz] is invalid
vpp: vpp_matrix_update: 2
set hdmitx VIC = 16
config HPLL = 5940000 frac_rate = 1
HPLL: 0x3b3a04f7
HPLL: 0x1b3a04f7
HPLLv1: 0xdb3a04f7
config HPLL done
j = 6  vid_clk_div = 1
hdmitx phy setting done
hdmitx: set enc for VIC: 16
enc_vpu_bridge_reset[1319]
rx version is 1.4 or below  div=10
set hdmitx VIC = 16
config HPLL = 5940000 frac_rate = 1
HPLL: 0x3b3a04f7
HPLL: 0x1b3a04f7
HPLLv1: 0xdb3a04f7
config HPLL done
j = 6  vid_clk_div = 1
hdmitx phy setting done
hdmitx: set enc for VIC: 16
enc_vpu_bridge_reset[1319]
rx version is 1.4 or below  div=10
Error: Bad gzipped data
There is no valid bmp file at the given address
[OSD]osd_hw.free_dst_data: 0,1919,0,1079
USB3.0 XHCI init start
Net:   dwmac.ff3f0000
ptn 0 name=@MBR start=0 size=1
ptn 1 name=bootloader start=1 size=1919
ptn 2 name=env start=1920 size=128
ptn 3 name=ptable start=2048 size=8
ptn 4 name=misc start=2056 size=8
ptn 5 name=logo start=2064 size=4096
ptn 6 name=dtbs start=6160 size=256
ptn 7 name=boot start=6416 size=32768
ptn 8 name=recovery start=39184 size=49152
ptn 9 name=cache start=88336 size=2097152
ptn 10 name=odm start=2185488 size=65536
ptn 11 name=system start=2251024 size=3670016
ptn 12 name=vendor start=5921040 size=1048576
ptn 13 name=product start=6969616 size=65536
ptn 14 name=param start=7035152 size=32768
ptn 15 name=cri_data start=7067920 size=16384
ptn 16 name=data start=7084304 size=24372976
----------
HDMI cable is NOT connected
co-phase 0x2, tx-dly 0, clock 400000
co-phase 0x2, tx-dly 0, clock 400000
co-phase 0x2, tx-dly 0, clock 400000
emmc/sd response timeout, cmd8, status=0x1ff2800
emmc/sd response timeout, cmd55, status=0x1ff2800
emmc/sd response timeout, cmd1, status=0x1ff2800
movi: the partiton 'recovery' is reading...
movi: the partiton 'dtbs' is reading...
[rsvmem] get fdtaddr NULL!
rsvmem - reserve memory

Usage:
rsvmem check                   - check reserved memory
rsvmem dump                    - dump reserved memory

rsvmem check failed
Bad Linux ARM64 Image magic!
ee_gate_off ...
## Booting Android Image at 0x01080000 ...
reloc_addr =d3f0c950
copy done
Kernel command line: otg_device=1 buildvariant=eng
No androidboot.dtbo_idx configuredactive_slot is <NULL>
Unknown command 'store' - try 'help'
No dtbo patitions found
load dtb from 0x1000000 ......
No valid dtbo image found
   Uncompressing Kernel Image ... OK
   kernel loaded at 0x01080000, end = 0x02952a00
   reserving fdt memory region: addr=1000000 size=12000
   Loading Ramdisk to 3d0f2000, end 3d7fff4b ... OK
   Loading Device Tree to 000000001ffeb000, end 000000001ffffcf9 ... OK

Starting kernel ...

uboot time: 6679423 us
pwr_key=ffffffff
[    0.000000@0] Booting Linux on physical CPU 0x0
[    0.000000@0] Linux version 4.9.113 (masaki@ubuntu) (gcc version 6.3.1 20170404 (Linaro GCC 6.3-2017.05) ) #2 SMP PREEMPT Tue Jun 30 05:31:57 JST 2020
[    0.000000@0] Boot CPU: AArch64 Processor [411fd050]
[    0.000000@0] Machine model: Hardkernel ODROID-C4
[    0.000000@0] efi: Getting EFI parameters from FDT:
[    0.000000@0] efi: UEFI not found.
[    0.000000@0]        07400000 - 07500000,     1024 KB, ramoops@0x07400000
[    0.000000@0] __reserved_mem_alloc_size, start:0x0000000005000000, end:0x0000000005400000, len:4 MiB
[    0.000000@0]        05000000 - 05400000,     4096 KB, linux,secmon
[    0.000000@0] Reserved memory: created DMA memory pool at 0x00000000ed800000, size 0 MiB
[    0.000000@0]        ed800000 - ed800000,        0 KB, linux,ppmgr
[    0.000000@0] __reserved_mem_alloc_size, start:0x000000007f800000, end:0x0000000080000000, len:8 MiB
[    0.000000@0]        7f800000 - 80000000,     8192 KB, linux,meson-fb
[    0.000000@0]        e5800000 - ed800000,   131072 KB, linux,ion-dev
[    0.000000@0]        e3000000 - e5800000,    40960 KB, linux,di_cma
[    0.000000@0]        cfc00000 - e3000000,   315392 KB, linux,codec_mm_cma
[    0.000000@0]        cfc00000 - cfc00000,        0 KB, linux,codec_mm_reserved
[    0.000000@0]        cdc00000 - cfc00000,    32768 KB, linux,vm0_cma
[    0.000000@0] cma: Reserved 8 MiB at 0x00000000cd400000
[    0.000000@0] psci: probing for conduit method from DT.
[    0.000000@0] psci: PSCIv1.0 detected in firmware.
[    0.000000@0] psci: Using standard PSCI v0.2 function IDs
[    0.000000@0] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000@0] psci: SMC Calling Convention v1.1
[    0.000000@0] percpu: Embedded 26 pages/cpu @ffffffc0cd32b000 s69080 r8192 d29224 u106496
[    0.000000@0] Detected VIPT I-cache on CPU0
[    0.000000@0] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 957600
[    0.000000@0] Kernel command line: rootfstype=ramfs init=/init console=ttyS0,115200n8 no_console_suspend earlyprintk=aml-uart,0xff803000 ramoops.pstore_en=1 ramoops.record_size=0x8000 ramoops.console_size=0x4000 logo=osd1,loaded,0x3d800000 vout=1080p60hz,enable hdmimode=1080p60hz voutmode= cvbsmode=576cvbs osd_reverse=0 video_reverse=0 androidboot.selinux=permissive jtag=disable androidboot.hardware=odroidc4 recovery_part=recovery recovery_offset=0 otg_device=1 buildvariant=eng
[    0.000000@0] fb: osd1
[    0.000000@0] fb: loaded
[    0.000000@0] fb: 0x3d800000
[    0.000000@0] vout: 1080p60hz
[    0.000000@0] vout: enable: 1
[    0.000000@0] vout: get hdmimode: 1080p60hz
[    0.000000@0] hdmitx: voutmode : 0
[    0.000000@0] vout: get cvbsmode: 576cvbs
[    0.000000@0] vpp_axis_reverse: bootargs is 0
[    0.000000@0] DI: di_read_canvas_reverse: bootargs is 0.
[    0.000000@0] vdin_get_video_reverse: bootargs is 0.
[    0.000000@0] phlock_phase_config: bootargs is 0.
[    0.000000@0] PID hash table entries: 4096 (order: 3, 32768 bytes)
[    0.000000@0] Dentry cache hash table entries: 524288 (order: 10, 4194304 bytes)
[    0.000000@0] Inode-cache hash table entries: 262144 (order: 9, 2097152 bytes)
[    0.000000@0] Memory: 3246692K/3891200K available (13244K kernel code, 1802K rwdata, 5296K rodata, 5056K init, 1540K bss, 103836K reserved, 540672K cma-reserved)
[    0.000000@0] Virtual kernel memory layout:
[    0.000000@0]     modules : 0xffffff8000000000 - 0xffffff8008000000   (   128 MB)
[    0.000000@0]     vmalloc : 0xffffff8008000000 - 0xffffffbebfff0000   (   250 GB)
[    0.000000@0]       .text : 0xffffff8009080000 - 0xffffff8009d70000   ( 13248 KB)
[    0.000000@0]     .rodata : 0xffffff8009d70000 - 0xffffff800a2a0000   (  5312 KB)
[    0.000000@0]       .init : 0xffffff800a2a0000 - 0xffffff800a790000   (  5056 KB)
[    0.000000@0]       .data : 0xffffff800a790000 - 0xffffff800a952a00   (  1803 KB)
[    0.000000@0]        .bss : 0xffffff800a952a00 - 0xffffff800aad3aac   (  1541 KB)
[    0.000000@0]     fixed   : 0xffffffbefe7fd000 - 0xffffffbefec00000   (  4108 KB)
[    0.000000@0]     PCI I/O : 0xffffffbefee00000 - 0xffffffbeffe00000   (    16 MB)
[    0.000000@0]     vmemmap : 0xffffffbf00000000 - 0xffffffc000000000   (     4 GB maximum)
[    0.000000@0]               0xffffffbf00000000 - 0xffffffbf03b60000   (    59 MB actual)
[    0.000000@0]     memory  : 0xffffffc000000000 - 0xffffffc0ed800000   (  3800 MB)
[    0.000000@0] can't find symbol:arm_dma_alloc
[    0.000000@0] can't find symbol:__alloc_from_contiguous
[    0.000000@0] can't find symbol:cma_allocator_alloc
[    0.000000@0] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000@0] Preemptible hierarchical RCU implementation.
[    0.000000@0]        Build-time adjustment of leaf fanout to 64.
[    0.000000@0]        RCU restricting CPUs from NR_CPUS=8 to nr_cpu_ids=4.
[    0.000000@0] RCU: Adjusting geometry for rcu_fanout_leaf=64, nr_cpu_ids=4
[    0.000000@0] NR_IRQS:64 nr_irqs:64 0
[    0.000000@0] irq_meson_gpio: 100 to 8 gpio interrupt mux initialized
[    0.000000@0] g12a_aoclkc_init: register ao clk ok!
[    0.000000@0] Meson chip version = RevC (2B:C - 10:0)
[    0.000000@0] meson_g12a_sdemmc_init: register amlogic sdemmc clk
[    0.000000@0] meson_g12a_sdemmc_init: register amlogic sdemmc clk
[    0.000000@0] meson_g12a_gpu_init: register meson gpu clk
[    0.000000@0] meson_g12a_media_init: register meson media clk
[    0.000000@0] meson_g12a_misc_init: register amlogic g12a misc clks
[    0.000000@0] meson_g12a_misc_init: done.
[    0.000000@0] g12a_clkc_init initialization complete
[    0.000000@0] sm1 clk probe ok
[    0.000000@0] arm_arch_timer: Architected cp15 timer(s) running at 24.00MHz (phys).
[    0.000000@0] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x588fe9dc0, max_idle_ns: 440795202592 ns
[    0.000003@0] sched_clock: 56 bits at 24MHz, resolution 41ns, wraps every 4398046511097ns
[    0.000031@0] meson_bc_timer: mclk->mux_reg =ffffff800800c190,mclk->reg =ffffff800800e194
[    0.000423@0] Calibrating delay loop (skipped), value calculated using timer frequency.. 48.00 BogoMIPS (lpj=96000)
[    0.000434@0] pid_max: default: 32768 minimum: 301
[    0.000475@0] thread_stack_cache_init, vmap:ffffffc0c883b000, bitmap:ffffffc0c8873000, cache page:c8880
[    0.000484@0] thread_stack_cache_init, allocation vm area:ffffffc0c8839a40, addr:ffffff8020000000, size:20001000
[    0.000490@0] cpu 0, vmap_stack:[ffffffc0cd335aa0-ffffffc0cd339a90]
[    0.000495@0] cpu 0, irq_stack: [ffffffc0cd32b060-ffffffc0cd32f050]
[    0.000500@0] cpu 1, vmap_stack:[ffffffc0cd34faa0-ffffffc0cd353a90]
[    0.000505@0] cpu 1, irq_stack: [ffffffc0cd345060-ffffffc0cd349050]
[    0.000510@0] cpu 2, vmap_stack:[ffffffc0cd369aa0-ffffffc0cd36da90]
[    0.000514@0] cpu 2, irq_stack: [ffffffc0cd35f060-ffffffc0cd363050]
[    0.000519@0] cpu 3, vmap_stack:[ffffffc0cd383aa0-ffffffc0cd387a90]
[    0.000524@0] cpu 3, irq_stack: [ffffffc0cd379060-ffffffc0cd37d050]
[    0.000573@0] Security Framework initialized
[    0.000582@0] SELinux:  Initializing.
[    0.000652@0] Mount-cache hash table entries: 8192 (order: 4, 65536 bytes)
[    0.000661@0] Mountpoint-cache hash table entries: 8192 (order: 4, 65536 bytes)
[    0.001264@0] ftrace: allocating 43229 entries in 169 pages
[    0.071379@0] sched-energy: CPU device node has no sched-energy-costs
[    0.071396@0] CPU0: update cpu_capacity 1024
[    0.071410@0] ASID allocator initialised with 65536 entries
[    0.117338@0] secmon: can't fine clear_range
[    0.117532@0] EFI services will not be available.
[    0.163841@1] Detected VIPT I-cache on CPU1
[    0.163885@1] CPU1: update cpu_capacity 1024
[    0.163887@1] CPU1: Booted secondary processor [411fd050]
[    0.195929@2] Detected VIPT I-cache on CPU2
[    0.195959@2] CPU2: update cpu_capacity 1024
[    0.195962@2] CPU2: Booted secondary processor [411fd050]
[    0.228041@3] Detected VIPT I-cache on CPU3
[    0.228068@3] CPU3: update cpu_capacity 1024
[    0.228071@3] CPU3: Booted secondary processor [411fd050]
[    0.228166@0] Brought up 4 CPUs
[    0.228200@0] SMP: Total of 4 processors activated.
[    0.228210@0] CPU features: detected feature: Privileged Access Never
[    0.228218@0] CPU features: detected feature: User Access Override
[    0.228226@0] CPU features: detected feature: Virtualization Host Extensions
[    0.228233@0] CPU features: detected feature: 32-bit EL0 Support
[    0.228396@0] CPU: All CPU(s) started at EL2
[    0.228421@0] alternatives: patching kernel code
[    0.230139@0] addr:ffffff802008be10 is in kernel, size fix 4096->10, data:mode=0755
[    0.230267@0] devtmpfs: initialized
[    0.248921@0] DMI not present or invalid.
[    0.249337@0] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.249359@0] futex hash table entries: 1024 (order: 4, 65536 bytes)
[    0.249552@0] pinctrl core: initialized pinctrl subsystem
[    0.250618@0] NET: Registered protocol family 16
[    0.251869@0] schedtune: init normalization constants...
[    0.251879@0] schedtune: no energy model data
[    0.251886@0] schedtune: disabled!
[    0.263825@0] cpuidle: using governor menu
[    0.263951@0] register canvas platform driver
[    0.264001@0] register rdma platform driver
[    0.265325@0] vdso: 2 pages (1 code @ ffffff8009d77000, 1 data @ ffffff800a795000)
[    0.265345@0] hw-breakpoint: found 6 breakpoint and 2 watchpoint registers.
[    0.266320@0] DMA: preallocated 2048 KiB pool for atomic allocations
[    0.266581@0] clkmsr: clkmsr: driver init
[    0.266590@0] codec_mm_module_init
[    0.266628@0] media_configs_system_init
[    0.266943@0] aml_watch_point_probe, in, wp:2
[    0.267414@0] pstore: using zlib compression
[    0.268091@0] console [pstore-1] enabled
[    0.268101@0] pstore: Registered ramoops as persistent store backend
[    0.268112@0] ramoops: attached 0x100000@0x7400000, ecc: 0/0
[    0.270606@0] aml_iomap: amlogic iomap probe done
[    0.271272@0] vpu: driver version: v20190329(10-sm1)
[    0.271288@0] vpu: load vpu_clk: 666666667Hz(7)
[    0.271520@0] vpu: clktree_init
[    0.271590@0] vpu: vpu_probe OK
[    0.277341@0] clkmsr: msr_clk_reg0=ffffff8008451004,msr_clk_reg2=ffffff800845300c
[    0.277365@0] clkmsr: msr_ring_reg0=ffffff80084555fc
[    0.281572@0] audio_clocks: audio_clocks_probe done
[    0.283321@0] aml_snd_reg_map[0], reg:ff661000, size:400
[    0.283353@0] aml_snd_reg_map[1], reg:ff660000, size:1000
[    0.283380@0] aml_snd_reg_map[2], reg:ff661400, size:400
[    0.283412@0] aml_snd_reg_map[3], reg:ff662000, size:1000
[    0.283440@0] aml_snd_reg_map[4], reg:ffd01000, size:1000
[    0.283466@0] aml_snd_reg_map[5], reg:ff661800, size:400
[    0.283492@0] aml_snd_reg_map[6], reg:ff661c00, size:104
[    0.283517@0] aml_snd_reg_map[7], reg:ff664000, size:104
[    0.283527@0] amlogic auge_snd_iomap probe done
[    0.285533@0] aml_vdac_config_probe: cpu_id:6, name:meson-sm1-vdac
[    0.285751@0] aml_vdac_probe: ok
[    0.285951@0] canvas_probe reg=00000000ff638000,size=2000
[    0.285978@0] canvas maped reg_base =ffffff800846a000
[    0.294242@0] rdma_probe,cpu_type:1, ver:0, len:8
[    0.294536@0] rdma_register, rdma_table_addr ffffff80084a1000 rdma_table_addr_phy cd600000 reg_buf ffffffc0c8150000
[    0.294552@0] rdma_register success, handle 1 table_size 32768
[    0.294562@0] set_rdma_handle video rdma handle = 1.
[    0.294602@0] classs created ok
[    0.294638@0] classs file created ok
[    0.297583@0] codec_mm codec_mm: assigned reserved memory node linux,codec_mm_cma
[    0.297690@0] codec_mm codec_mm: assigned reserved memory node linux,codec_mm_cma
[    0.297702@0] codec_mm_probe ok
[    0.298796@0] cvbs_out: cvbsout_probe, cpu_id:7,name:meson-sm1-cvbsout
[    0.298824@0] cvbs_out: clk path:0
[    0.298834@0] cvbs_out: error: failed to get vdac_config
[    0.298978@0] vout: vout1: register server: cvbs_vout_server
[    0.298989@0] cvbs_out: register cvbs module server ok
[    0.298999@0] vout: vout2: register server: cvbs_vout2_server
[    0.299008@0] cvbs_out: register cvbs module vout2 server ok
[    0.299019@0] cvbs_out: chrdev devno 264241152 for disp
[    0.299243@0] cvbs_out: create cdev cvbs
[    0.299254@0] cvbs_out: cvbsout_probe OK
[    0.550598@0] SCSI subsystem initialized
[    0.550936@0] usbcore: registered new interface driver usbfs
[    0.551024@0] usbcore: registered new interface driver hub
[    0.551144@0] usbcore: registered new device driver usb
[    0.551356@0] Linux video capture interface: v2.00
[    0.551467@0] pps_core: LinuxPPS API ver. 1 registered
[    0.551479@0] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.551512@0] PTP clock support registered
[    0.551935@0] dmi: Firmware registration failed.
[    0.552304@0] secmon: reserve_mem_size:0x300000
[    0.552388@0] secmon secmon: assigned reserved memory node linux,secmon
[    0.552736@0] secmon: get page:ffffffbf00140000, 5000
[    0.552750@0] secmon: share in base: 0xffffffc0050fe000, share out base: 0xffffffc0050ff000
[    0.552760@0] secmon: phy_in_base: 0x50fe000, phy_out_base: 0x50ff000
[    0.553700@0] hdmitx: system: amhdmitx_probe start
[    0.553714@0] hdmitx: system: Ver: 20190815
[    0.553747@0] hdmitx: system: hdmitx_device.chip_type : 12
[    0.553797@0] hdmitx: system: not find match pwr-ctl
[    0.553848@0] hdmitx: system: not find drm_amhdmitx
[    0.553880@0] hdmitx: system: hpd irq = 35
[    0.554006@0] hdmitx: system: hdcp22_tx_skp failed to probe
[    0.554020@0] hdmitx: system: hdcp22_tx_esm failed to probe
[    0.554547@0] vout: vout1: register server: hdmitx_vout_server
[    0.554561@0] vout: vout2: register server: hdmitx_vout2_server
[    0.555278@0] hdmitx: hdmitx20: Mapped PHY: 0xffd00000
[    0.555300@0] hdmitx: hdmitx20: Mapped PHY: 0xff634400
[    0.555319@0] hdmitx: hdmitx20: Mapped PHY: 0xff900000
[    0.555338@0] hdmitx: hdmitx20: Mapped PHY: 0xff800000
[    0.555352@0] hdmitx: hdmitx20: Mapped PHY: 0xff63c000
[    0.555363@0] hdmitx: hdmitx20: Mapped PHY: 0xffd00000
[    0.555375@0] hdmitx: hdmitx20: Mapped PHY: 0xff608000
[    0.555387@0] hdmitx: hdmitx20: Mapped PHY: 0xff600000
[    0.555399@0] hdmitx: hdmitx20: Mapped PHY: 0xffe01000
[    0.555414@0] hdmitx: hw: alread display in uboot 0x10
[    0.555447@0] hdmitx: hw: avmute set to 1
[    0.555459@0] hdmitx: system: fmt_attr 444,8bit
[    0.555468@0] hdmitx: system: fmt_attr 444,8bit
[    0.555566@0] hdmitx: system: amhdmitx_probe end
[    0.556083@0] vout: create vout attribute OK
[    0.556264@0] vout: vout_fops_create OK
[    0.556276@0] vout: vout1: register server: nulldisp_vout_server
[    0.556406@0] vout: tvout monitor interval:500(ms), timeout cnt:20
[    0.556434@0] hdmitx: hdmitx_set_current_vmode[4036]
[    0.556445@0] hdmitx: system: recalc before 1080p60hz 60 1
[    0.556456@0] hdmitx: system: recalc after 1080p60hz 2997 50
[    0.556467@0] hdmitx: system: get current mode: 1080p60hz
[    0.556477@0] hdmitx: system: update physcial size: 16 9
[    0.556499@0] hdmitx: system: [set_disp_mode_auto] ALREADY init VIC = 16
[    0.556511@0] hdmitx: system: update rx hdr info 0
[    0.556521@0] vout: init mode 1080p60hz set ok
[    0.556530@0] vout: aml_tvout_mode_monitor
[    0.556552@0] vout: refresh_tvout_mode: mode chang to 576cvbs
[    0.556562@0] vout: vmode set to 576cvbs
[    0.556571@0] vout: don't set the same mode as current, exit
[    0.556584@0] vout: aml_vout_probe OK
[    0.557339@0] chip type:0x2b
[    0.557802@0] MEMORY:[0+ed800000]
[    0.557816@0] ramdump_probe, storage device:data
[    0.557825@0] NO valid ramdump args:0 0
[    0.557847@0] ramdump_probe, set sticky to 8ed8
[    0.558122@0] Advanced Linux Sound Architecture Driver Initialized.
[    0.558696@0] Bluetooth: Core ver 2.22
[    0.558754@0] NET: Registered protocol family 31
[    0.558766@0] Bluetooth: HCI device and connection manager initialized
[    0.558784@0] Bluetooth: HCI socket layer initialized
[    0.558801@0] Bluetooth: L2CAP socket layer initialized
[    0.558848@0] Bluetooth: SCO socket layer initialized
[    0.559370@0] NetLabel: Initializing
[    0.559382@0] NetLabel:  domain hash size = 128
[    0.559391@0] NetLabel:  protocols = UNLABELED CIPSOv4
[    0.559447@0] NetLabel:  unlabeled traffic allowed by default
[    0.561007@0] clocksource: Switched to clocksource arch_sys_counter
[    0.654123@2] VFS: Disk quotas dquot_6.6.0
[    0.654234@2] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.658310@1] dtv_dmd:[amldtvdemod..]aml_dtvdemod_init.
[    0.659252@1] NET: Registered protocol family 2
[    0.660050@1] TCP established hash table entries: 32768 (order: 6, 262144 bytes)
[    0.660278@1] TCP bind hash table entries: 32768 (order: 7, 524288 bytes)
[    0.660751@1] TCP: Hash tables configured (established 32768 bind 32768)
[    0.660882@1] UDP hash table entries: 2048 (order: 4, 65536 bytes)
[    0.660955@1] UDP-Lite hash table entries: 2048 (order: 4, 65536 bytes)
[    0.661270@1] NET: Registered protocol family 1
[    0.664871@3] Unpacking initramfs...
[    0.904834@3] Freeing initrd memory: 7220K
[    0.906888@3] hw perfevents: clusterb_enabled = 0
[    0.906916@3] hw perfevents: cpumasks 0xf, 0x0
[    0.906963@3] hw perfevents: cluster A irq = 10
[    0.907086@3] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 counters available
[    0.911121@2] audit: initializing netlink subsys (disabled)
[    0.911257@2] audit: type=2000 audit(0.852:1): initialized
[    0.912657@2] workingset: timestamp_bits=62 max_order=20 bucket_order=0
[    0.924822@2] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.925232@2] exFAT: Version 1.2.9
[    0.926197@2] Registering sdcardfs 0.1
[    0.927611@2] ntfs: driver 2.1.32 [Flags: R/O].
[    0.927988@2] jffs2: version 2.2. (NAND) (SUMMARY)  c 2001-2006 Red Hat, Inc.
[    0.928882@1] fuse init (API version 7.26)
[    0.936431@2] NET: Registered protocol family 38
[    0.936465@2] Key type asymmetric registered
[    0.936477@2] Asymmetric key parser 'x509' registered
[    0.936792@2] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 244)
[    0.936812@2] io scheduler noop registered (default)
[    0.936823@2] io scheduler deadline registered
[    0.937115@2] io scheduler cfq registered
[    0.939339@2] meson-pwm ff802000.pwm: pwm pinmux : can't get pinctrl
[    0.951583@3] random: fast init done
[    0.951646@3] random: crng init done
[    0.952318@1] gpiomem-aml ff634000.gpiomem: Initialised: Registers at 0xff634000
[    0.952616@1] Unable to detect cache hierarchy for CPU 0
[    0.962647@2] loop: module loaded
[    0.963768@2] zram: Added device: zram0
[    0.964306@2] mtdoops: mtd device (mtddev=name/number) must be supplied
[    0.965143@2] libphy: Fixed MDIO Bus: probed
[    0.965552@2] tun: Universal TUN/TAP device driver, 1.6
[    0.965575@2] tun: (C) 1999-2004 Max Krasnyansky <maxk@qualcomm.com>
[    0.966603@2]  REG0:Addr = ffffff8008601540
[    0.966640@2]  ee eth reset:Addr = ffffff8008603008
[    0.966663@2] read auto_cali_idx fail
[    0.966678@2] Not set  cali_val for REG1
[    0.967335@2] meson6-dwmac ff3f0000.ethernet: no reset control found
[    0.967354@2] stmmac - user ID: 0x11, Synopsys ID: 0x37
[    0.967365@2]  Ring mode enabled
[    0.967376@2]  DMA HW capability register supported
[    0.967387@2]  Normal descriptors
[    0.967397@2]  RX Checksum Offload Engine supported
[    0.967406@2]        COE Type 2
[    0.967416@2]  TX Checksum insertion supported
[    0.967425@2]  Wake-Up On Lan supported
[    0.967498@2]  Enable RX Mitigation via HW Watchdog Timer
[    0.975159@1] libphy: stmmac: probed
[    0.975187@1] eth%d: PHY ID 001cc916 at 0 IRQ POLL (stmmac-0:00) active
[    0.975200@1] eth%d: PHY ID 001cc916 at 7 IRQ POLL (stmmac-0:07)
[    0.977315@1] PPP generic driver version 2.4.2
[    0.977677@3] PPP BSD Compression module registered
[    0.977697@3] PPP Deflate Compression module registered
[    0.977734@3] PPP MPPE Compression module registered
[    0.977747@3] NET: Registered protocol family 24
[    0.977894@3] usbcore: registered new interface driver asix
[    0.978032@3] usbcore: registered new interface driver ax88179_178a
[    0.978126@3] usbcore: registered new interface driver cdc_ether
[    0.978213@3] usbcore: registered new interface driver net1080
[    0.978300@3] usbcore: registered new interface driver cdc_subset
[    0.978400@3] usbcore: registered new interface driver zaurus
[    0.978506@3] usbcore: registered new interface driver cdc_ncm
[    0.979412@3] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    0.979437@3] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    0.980146@3] usbcore: registered new interface driver cdc_acm
[    0.980167@3] cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters
[    0.980301@3] usbcore: registered new interface driver usb-storage
[    0.980494@3] usbcore: registered new interface driver usbserial
[    0.981168@3] mousedev: PS/2 mouse device common for all mice
[    0.981490@3] usbcore: registered new interface driver appletouch
[    0.981600@3] usbcore: registered new interface driver bcm5974
[    0.982728@3] usbcore: registered new interface driver iforce
[    0.983945@3] usbcore: registered new interface driver xpad
[    0.984138@3] usbcore: registered new interface driver dwav_usb_mt
[    0.984475@1] i2c /dev entries driver
[    0.986692@1] lirc_helper: wakeupkey 0xffffffff, protocol 0x1
[    0.986977@1] usbcore: registered new interface driver uvcvideo
[    0.986993@1] USB Video Class driver (1.1.1)
[    0.987007@1] md: linear personality registered for level -1
[    0.987592@3] device-mapper: ioctl: 4.35.0-ioctl (2016-06-23) initialised: dm-devel@redhat.com
[    0.988110@1] Bluetooth: HCI UART driver ver 2.3
[    0.988133@1] Bluetooth: HCI UART protocol H4 registered
[    0.988145@1] Bluetooth: HCI UART protocol BCSP registered
[    0.988156@1] Bluetooth: HCI UART protocol LL registered
[    0.988166@1] Bluetooth: HCI UART protocol ATH3K registered
[    0.988177@1] Bluetooth: HCI UART protocol Three-wire (H5) registered
[    0.988429@1] Bluetooth: HCI UART protocol Intel registered
[    0.988655@1] Bluetooth: HCI UART protocol Broadcom registered
[    0.988669@1] Bluetooth: HCI UART protocol QCA registered
[    0.988681@1] Bluetooth: HCI UART protocol AG6XX registered
[    0.988692@1] Bluetooth: HCI UART protocol Marvell registered
[    0.988814@1] usbcore: registered new interface driver bcm203x
[    0.988913@1] usbcore: registered new interface driver bpa10x
[    0.989042@1] usbcore: registered new interface driver bfusb
[    0.989151@1] usbcore: registered new interface driver btusb
[    0.989167@1] Bluetooth: Generic Bluetooth SDIO driver ver 0.1
[    0.989353@1] usbcore: registered new interface driver ath3k
[    0.992548@1] ledtrig-cpu: registered to indicate activity on CPUs
[    0.993923@1] hidraw: raw HID events driver (C) Jiri Kosina
[    0.994920@2] usbcore: registered new interface driver usbhid
[    0.994944@2] usbhid: USB HID core driver
[    0.995259@3] ashmem: initialized
[    0.997270@1] value of voltage_tolerance 0
[    0.997298@1] meson_cpufreq_init:don't find the node <dynamic_gp1_clk>
[    0.997309@1] value of gp1_clk_target 0
[    0.999291@1] dvfs [meson_cpufreq_init] - cluster 0 freq 1908000
[    0.999313@1] dvfs [meson_cpufreq_init] - cluster 0 freq 2016000
[    0.999324@1] dvfs [meson_cpufreq_init] - cluster 0 freq 2100000
[    0.999355@1] cpu cpu0: meson_cpufreq_init: CPU 0 initialized
[    1.002214@1] ff803000.serial: clock gate not found
[    1.002302@1] meson_uart ff803000.serial: ==uart0 reg addr = ffffff8008609000
[    1.002365@1] ff803000.serial: ttyS0 at MMIO 0xff803000 (irq = 23, base_baud = 1500000) is a meson_uart
[    1.002390@1] meson_uart ff803000.serial: ttyS0 use xtal(24M) 24000000 change 0 to 115200
[    1.269798@0] clear:c3400000, free:c3400000, tick:678404 us
[    3.102121@1] console [ttyS0] enabled
[    3.106946@1] meson_uart ffd24000.serial: ==uart1 reg addr = ffffff800860b000
[    3.112901@1] ffd24000.serial: ttyS1 at MMIO 0xffd24000 (irq = 34, base_baud = 1500000) is a meson_uart
[    3.124234@1] amlogic-new-usb2-v2 ffe09000.usb2phy: USB2 phy probe:phy_mem:0xffe09000, iomap phy_base:0xffffff800860d000
[    3.133822@1] amlogic-new-usb3-v2 ffe09080.usb3phy: USB3 phy probe:phy_mem:0xffe09080, iomap phy_base:0xffffff800862b080
[    3.149033@1] aml_dma ff63e000.aml_dma: Aml dma
[    3.151532@1] aml_aes_dma ff63e000.aml_dma:aml_aes: Aml AES_dma
[    3.157409@1] aml_sha_dma ff63e000.aml_dma:aml_sha: Aml SHA1/SHA224/SHA256 dma
[    3.161760@1] gpio-keypad ff800000.gpio_keypad: failed to get gpio index from dts
[    3.168943@1] gpio-keypad: probe of ff800000.gpio_keypad failed with error -22
[    3.176159@1] meson-remote: Driver init
[    3.180134@1] meson-remote: remote_probe
[    3.183840@1] meson-remote ff808040.rc: protocol = 0x1
[    3.188949@1] meson-remote ff808040.rc: led_blink = 1
[    3.193969@1] meson-remote ff808040.rc: led_blink_frq  = 100
[    3.199635@1] meson-remote ff808040.rc: platform_data irq =33
[    3.205366@1] meson-remote ff808040.rc: custom_number = 1
[    3.210727@1] meson-remote ff808040.rc: ptable->map_size = 12
[    3.216427@1] meson-remote ff808040.rc: ptable->custom_name = hardkernel-remote
[    3.223704@1] meson-remote ff808040.rc: ptable->custom_code = 0x4db2
[    3.230022@1] meson-remote ff808040.rc: ptable->release_delay = 80
[    3.236184@1] meson-remote ff808040.rc: default protocol = 0x1 and id = 0
[    3.242936@1] meson-remote ff808040.rc: reg=0x0, val=0x1f40190
[    3.248740@1] meson-remote ff808040.rc: reg=0x4, val=0x12c00c8
[    3.254546@1] meson-remote ff808040.rc: reg=0x8, val=0x960050
[    3.260266@1] meson-remote ff808040.rc: reg=0xc, val=0x480028
[    3.265986@1] meson-remote ff808040.rc: reg=0x10, val=0x70fa0013
[    3.271966@1] meson-remote ff808040.rc: reg=0x18, val=0x8616800
[    3.277864@1] meson-remote ff808040.rc: reg=0x1c, val=0x9f00
[    3.283493@1] meson-remote ff808040.rc: reg=0x20, val=0x0
[    3.288866@1] meson-remote ff808040.rc: reg=0x24, val=0x0
[    3.294239@1] meson-remote ff808040.rc: reg=0x28, val=0x0
[    3.300618@1] input: aml_keypad as /devices/platform/ff808040.rc/input/input0
[    3.308551@1] meson-remote: IR XMP protocol handler initialized
[    3.313068@1] efusekeynum: 1
[    3.315485@1] efusekeyname:            uuid  offset:     0   size:    32
[    3.322509@1] efuse efuse: probe OK!
[    3.331276@1] ion_dev soc:ion_dev: assigned reserved memory node linux,ion-dev
[    3.334651@1] ge2d: ge2d_init_module
[    3.336662@1] ge2d: ge2d_dev major:236
[    3.340853@1] ge2d: clock source clk_ge2d_gate ffffffc06023b200
[    3.346083@1] ge2d: clock clk_ge2d source ffffffc06023b280
[    3.351517@1] ge2d: clock source clk_vapb_0 ffffffc06023b300
[    3.357143@1] ge2d: ge2d init clock is 500000000 HZ, VPU clock is 666666656 HZ
[    3.364427@1] ge2d: ge2d clock is 499 MHZ
[    3.368330@1] ge2d: find address resource
[    3.372310@1] ge2d: map io source 0x00000000ff940000,size=65536 to 0xffffff8008810000
[    3.380109@1] ge2d: reserved mem init failed
[    3.384347@1] ge2d: ge2d: pdev=ffffffc0c81bdc00, irq=39, clk=ffffffc06023b200
[    3.391495@1] ge2d: ge2d start monitor
[    3.395689@2] ge2d: ge2d workqueue monitor start
[    3.396084@1] [tsync_pcr_init]init success.
[    3.396324@1] amvideom vsync irq: 40
[    3.396359@1] create_ge2d_work_queue video task ok
[    3.397099@1] fb: osd_init_module
[    3.397547@1] fb: viu vsync irq: 40
[    3.397559@1] fb: viu2 vsync irq: 58
[    3.397649@1] 0x000000db:Y=db,U=0,V=0
[    3.397651@1] 0x000000dc:Y=dc,U=0,V=0
[    3.397653@1] 0x000000dd:Y=dd,U=0,V=0
[    3.397655@1] 0x000000de:Y=de,U=0,V=0
[    3.397657@1] 0x000000df:Y=df,U=0,V=0
[    3.397659@1] 0x000000e0:Y=e0,U=0,V=0
[    3.399914@1] fb: osd_rdma_init: rdma_table p=0xcd608000,op=0xcd608000 , v=0xffffff80086e5000
[    3.399944@1] rdma_register, rdma_table_addr ffffff80086e7000 rdma_table_addr_phy cd609000 reg_buf ffffffc0c8270000
[    3.399946@1] rdma_register success, handle 2 table_size 4096
[    3.399948@1] fb: osd_rdma_init:osd rdma handle = 2.
[    3.399959@1] fb: mem_size: 0x800000
[    3.399960@1] fb: mem_size: 0x1980000
[    3.399962@1] fb: mem_size: 0x100000
[    3.399963@1] fb: mem_size: 0x100000
[    3.399964@1] fb: mem_size: 0x800000
[    3.399968@1] fb: failed to init reserved memory
[    3.399979@1] fb: fb def : 1920 1080 1920 2160 32
[    3.399981@1] fb: init fbdev bpp is:32
[    3.508249@3] fb: set osd0 reverse as NONE
[    3.520723@3] fb: osd probe OK
[    3.520849@3] hdmitx: hdcp: hdmitx_hdcp_init
[    3.523002@3] vout: vout2: create vout2 attribute OK
[    3.527793@3] vout: vout2: vout2_fops_create OK
[    3.532046@3] vout: vout2: clktree_init
[    3.535684@3] vout: vout2: register server: nulldisp_vout2_server
[    3.541843@3] vout: vout2: init mode null set ok
[    3.546342@3] vout: vout2: aml_vout2_probe OK
[    3.550816@3] DI: di_module_init ok.
[    3.554445@3] DI: di_probe:
[    3.556969@3] DI: di_probe: major 510
[    3.561303@3] deinterlace deinterlace: assigned reserved memory node linux,di_cma
[    3.568083@3] di:flag_cma=1
[    3.570852@3] DI: CMA size 0x2800000.
[    3.574503@3] pre_irq:56
[    3.577007@3] post_irq:57
[    3.579586@3] DI: di_probe allocate rdma channel 0.
[    3.584454@3] di_get_vpu_clkb: get clk vpu error.
[    3.589138@3] DI: vpu clkb <334000000, 667000000>
[    3.593855@3] get clkb rate:333333328
[    3.597463@3] DI:enable vpu clkb.
[    3.600746@3] 0x000000e1:Y=e1,U=0,V=0
[    3.604384@3] 0x000000e2:Y=e2,U=0,V=0
[    3.608030@3] 0x000000e3:Y=e3,U=0,V=0
[    3.611666@3] 0x000000f0:Y=f0,U=0,V=0
[    3.615304@3] 0x000000f1:Y=f1,U=0,V=0
[    3.618944@3] 0x000000f2:Y=f2,U=0,V=0
[    3.622597@3] 0x000000f3:Y=f3,U=0,V=0
[    3.626224@3] 0x000000f4:Y=f4,U=0,V=0
[    3.629863@3] 0x000000f5:Y=f5,U=0,V=0
[    3.633502@3] 0x000000f6:Y=f6,U=0,V=0
[    3.637149@3] 0x000000f7:Y=f7,U=0,V=0
[    3.640773@3] 0x000000f8:Y=f8,U=0,V=0
[    3.644423@3] 0x000000f9:Y=f9,U=0,V=0
[    3.648062@3] 0x000000fa:Y=fa,U=0,V=0
[    3.651703@3] 0x000000fb:Y=fb,U=0,V=0
[    3.655341@3] 0x000000fc:Y=fc,U=0,V=0
[    3.658988@3] 0x000000fd:Y=fd,U=0,V=0
[    3.662623@3] 0x000000fe:Y=fe,U=0,V=0
[    3.666262@3] 0x000000ff:Y=ff,U=0,V=0
[    3.669902@3] 0x0000003a:Y=3a,U=0,V=0
[    3.673542@3] 0x0000003b:Y=3b,U=0,V=0
[    3.677183@3] 0x0000003c:Y=3c,U=0,V=0
[    3.680816@3] 0x0000003d:Y=3d,U=0,V=0
[    3.684463@3] 0x0000003e:Y=3e,U=0,V=0
[    3.688102@3] 0x0000003f:Y=3f,U=0,V=0
[    3.691743@3] DI: support multi decoding 61~62~63.
[    3.696662@3] DI: di_probe:Di use HRTIMER
[    3.700646@3] DI: di_probe:ok
[    3.703534@3] dim:dim_module_init
[    3.707065@3] dim:dim_module_init finish
[    3.710642@3] dil:dil_init.
[    3.713621@3] dil:dil_init ok.
[    3.716470@3] vdin_drv_init: major 509
[    3.720404@3] vdin_drv_init: vdin driver init done
[    3.724944@3] [viuin..]viuin_init_module viuin module init
[    3.730692@3] [viuin..]viuin_probe probe ok.
[    3.735148@3] [RX]-hdmirx: hdmirx_init.
[    3.738479@3] ESM HLD: Initializing...
[    3.742984@3] amlvid:info: amlvideo_init called[    3.746535@3] amlvid:info: amlvideo_create_instance called
[    3.751991@3] amlvid:info: v4l2_dev.name=:amlvideo-000
[    3.757274@3] amlvideo-000: V4L2 device registered as video10
[    3.762814@3] amlvid:info: amlvideo_create_instance called
[    3.768285@3] amlvid:info: v4l2_dev.name=:amlvideo-001
[    3.773512@3] amlvideo-001: V4L2 device registered as video23
[    3.779360@3] PPMGRDRV: warn: ppmgr module init func called
[    3.784830@3] PPMGRDRV: info: ppmgr_driver_probe called
[    3.789934@3] Reserved memory: failed to init DMA memory pool at 0x00000000ed800000, size 0 MiB
[    3.798537@3] PPMGRDRV: info: ppmgr_dev major:507
[    3.804031@3] ionvideo-000: V4L2 device registered as video13
[    3.809085@3] ionvideo-001: V4L2 device registered as video14
[    3.814757@3] ionvideo-002: V4L2 device registered as video15
[    3.820489@3] ionvideo-003: V4L2 device registered as video16
[    3.826196@3] ionvideo-004: V4L2 device registered as video17
[    3.831941@3] ionvideo-005: V4L2 device registered as video18
[    3.837644@3] ionvideo-006: V4L2 device registered as video19
[    3.843361@3] ionvideo-007: V4L2 device registered as video20
[    3.849103@3] ionvideo-008: V4L2 device registered as video21
[    3.854681@3] ionvid: info: Video Technology Magazine Ion Video
[    3.860585@3] ionvid: info: Capture Board ver 1.0 successfully loaded
[    3.867543@3] videosync_create_instance dev_s ffffffc0602a8c00,dev_s->dev ffffffc0c831af80
[    3.875234@3] videosync_create_instance reg videosync.0
[    3.880513@3] aml_vecm_init:module init
[    3.880517@0] videosync_thread started
[    3.888258@3]
[    3.888258@3]  VECM probe start
[    3.893034@3] Can't find  detect_colorbar.
[    3.896801@3] Can't find  detect_face.
[    3.900531@3] Can't find  detect_corn.
[    3.904251@3] Can't find  wb_sel.
[    3.907561@3] hdr:Can't find  cfg_en_osd_100.
[    3.911881@3] amlogic, vecm[    3.914485@3] vlock dt support: 1
[    3.917779@3] vlock dt new_fsm: 0
[    3.921069@3] vlock dt hwver: 0
[    3.924173@3] vlock dt phlock_en: 0
[    3.927658@3] Can't find  vlock_en.
[    3.931123@3] Can't find  vlock_mode.
[    3.934757@3] Can't find  vlock_pll_m_limit.
[    3.939012@3] Can't find  vlock_line_limit.
[    3.943174@3] param_config vlock_en:1 md=0x4
[    3.947420@3] vlock: maxLine 524,maxPixel 1715
[    3.951831@3] vlock_status_init vlock_en:1
[    3.955906@3] aml_vecm_probe: ok
[    3.959209@3] amdolby_vision_init:module init
[    3.963767@3]
[    3.963767@3]  amdolby_vision probe start & ver: 20181220
[    3.970481@3]
[    3.970481@3]  cpu_id=2 tvmode=0
[    3.971146@0] hdmitx: hdmitx_set_drm_pkt: tf=1, cf=1, colormetry=0
[    3.981653@3] dolby_vision_init_receiver(dvel)
[    3.985900@3] dolby_vision_init_receiver: dvel
[    3.990496@3] amdolby_vision_probe: ok
[    3.994040@3] dovi disable in uboot
[    3.997602@3] prime_sl module init
[    4.001701@3] meson-mmc: mmc driver version: 3.02, 2017-05-15: New Emmc Host Controller
[    4.009663@3] meson-mmc: >>>>>>>>hostbase ffffff8008827000, dmode
[    4.015320@3] meson-mmc: actual_clock :400000, HHI_nand: 0x80
[    4.020754@3] meson-mmc: [meson_mmc_clk_set_rate_v3] after clock: 0x1000033c
[    4.065029@3] meson-mmc: meson_mmc_probe() : success!
[    4.074198@0] meson-mmc: emmc: resp_timeout,vstat:0xa1ff2800,virqc:3fff
[    4.076698@0] meson-mmc: emmc: err: wait for irq service, bus_fsm:0x8
[    4.083127@0] meson-mmc: meson_mmc_irq_thread_v3() 642: set 1st retry!
[    4.089658@0] meson-mmc: retry cmd 1 the 3-th time(s)
[    4.095458@3] meson-mmc: >>>>>>>>hostbase ffffff8008830000, dmode
[    4.095654@0] meson-mmc: emmc: resp_timeout,vstat:0xa1ff2800,virqc:3fff
[    4.095657@0] meson-mmc: emmc: err: wait for irq service, bus_fsm:0x8
[    4.095675@0] meson-mmc: retry cmd 1 the 2-th time(s)
[    4.101824@0] meson-mmc: emmc: resp_timeout,vstat:0x9dff0800,virqc:3fff
[    4.101826@0] meson-mmc: emmc: err: wait for desc write back, bus_fsm:0x7
[    4.101839@0] meson-mmc: retry cmd 1 the 1-th time(s)
[    4.108381@0] meson-mmc: emmc: resp_timeout,vstat:0xa1ff2800,virqc:3fff
[    4.108383@0] meson-mmc: emmc: err: wait for irq service, bus_fsm:0x8
[    4.108395@0] meson-mmc: Command retried failed line:664, cmd:1
[    4.156147@3] meson-mmc: gpio_cd = 1ca
[    4.197031@3] meson-mmc: meson_mmc_probe() : success!
[    4.199109@3] meson-mmc: >>>>>>>>hostbase ffffff8008839000, dmode
[    4.203901@3] meson-mmc: actual_clock :400000, HHI_nand: 0x80
[    4.209370@3] meson-mmc: [meson_mmc_clk_set_rate_v3] after clock: 0x1000033c
[    4.253028@3] meson-mmc: meson_mmc_probe() : success!
[    4.253272@3] amlogic mtd driver init
[    4.257387@3] aml_vrtc rtc: rtc core: registered aml_vrtc as rtc0
[    4.262330@3] input: aml_vkeypad as /devices/platform/rtc/input/input1
[    4.269718@3] cectx ff80023c.aocec: cec driver date:2019/12/09:sm1 bus check reg define err
[    4.269718@3]
[    4.278895@3] cectx ff80023c.aocec: compatible:amlogic, aocec-sm1
[    4.284709@3] cectx ff80023c.aocec: cecb_ver:0x2
[    4.289311@3] cectx ff80023c.aocec: line_reg:0x1
[    4.293888@3] cectx ff80023c.aocec: line_bit:0x3
[    4.298496@3] cectx ff80023c.aocec: ee_to_ao:0x1
[    4.303206@3] input: cec_input as /devices/virtual/input/input2
[    4.309138@3] cectx ff80023c.aocec: not find 'port_num'
[    4.314181@3] cectx ff80023c.aocec: using cec:1
[    4.318714@3] cectx ff80023c.aocec: no hdmirx regs
[    4.323448@3] cectx ff80023c.aocec: no hhi regs
[    4.329251@3] irq cnt:2, a:38, b37
[    4.331592@3] cectx ff80023c.aocec: wakeup_reason:0x0
[    4.336430@3] cectx ff80023c.aocec: cev val1: 0x0;val2: 0x0
[    4.341920@3] cectx ff80023c.aocec: aml_cec_probe success end
[    4.347951@3] unifykey: storage in base: 0xffffffc005000000
[    4.353177@3] unifykey: storage out base: 0xffffffc005040000
[    4.358810@3] unifykey: storage block base: 0xffffffc005080000
[    4.364608@3] unifykey: probe done!
[    4.368552@3] unifykey: no efuse-version set, use default value: -1
[    4.374326@3] unifykey: key unify config unifykey-num is 14
[    4.379945@3] unifykey: key unify fact unifykey-num is 17
[    4.385247@3] unifykey: unifykey_devno: 1f600000
[    4.390046@3] unifykey: device unifykeys created ok
[    4.394761@3] unifykey: aml_unifykeys_init done!
[    4.399518@3] meson ts init
[    4.402181@3] meson-mmc: card IN
[    4.405286@0] tsensor id: 0
[    4.408168@0] r1p1_tsensor_read  valid cnt is 0
[    4.412569@0] tsensor trim info: 0xfa00004a!
[    4.416782@0] tsensor hireboot: 0xc0ff2a40
[    4.420945@0] meson ts init
[    4.423699@0] tsensor id: 1
[    4.426531@0] r1p1_tsensor_read  valid cnt is 0
[    4.430918@0] tsensor trim info: 0xfa000077!
[    4.435160@0] tsensor hireboot: 0xc0ff2a30
[    4.439377@0] audio_dsp: [dsp]register dsp to char divece(257)
[    4.445250@1] amaudio: amaudio: driver amaudio init!
[    4.450678@2] amaudio: amaudio_init - amaudio: driver amaudio succuess!
[    4.457394@0] amlkaraoke init success!
[    4.460508@0] sysled: module init
[    4.463928@0] meson_wdt ffd0f0d0.watchdog: start watchdog
[    4.468972@0] meson_wdt ffd0f0d0.watchdog: creat work queue for watch dog
[    4.476092@0] meson_wdt ffd0f0d0.watchdog: AML Watchdog Timer probed done
[    4.483128@2] amlogic rfkill init
[    4.486310@2] meson-saradc ff809000.saradc: set delay per tick to <1ms> by default.
[    4.493403@2] meson-saradc ff809000.saradc: set ticks per period to <1> by default.
[    4.502142@2] dmc_monitor_probe
[    4.504315@2] page_trace_module_init, create sysfs failed
[    4.506417@3] meson-mmc: normal card in
[    4.514363@2] atv_demod: aml_atvdemod_init: OK, atv demod version: V2.15.
[    4.520329@2] defendkey ff630218.defendkey: Reserved memory is not enough!
[    4.526952@2] defendkey: probe of ff630218.defendkey failed with error -22
[    4.534250@2] input: vt-input as /devices/virtual/input/input3
[    4.540190@2] Virtual-Key input driver registered!!
[    4.545180@2] usbcore: registered new interface driver snd-usb-audio
[    4.552404@2] aml_codec_T9015 ff632000.t9015: aml_T9015_audio_codec_probe
[    4.557570@2] T9015 acodec used by auge, tdmout:2
[    4.564062@2] Error: Driver 'spdif-dit' is already registered, aborting...
[    4.569579@2] asoc debug: aml_audio_controller_probe-130
[    4.574814@2] aml_tdm_platform_probe, tdm ID = 2, lane_cnt = 4
[    4.580181@2] TDM id 2 i2s2hdmi:1
[    4.583451@2] snd_tdm ff660000.audiobus:tdm@2: lane_mask_out = 1, lane_oe_mask_out = 0
[    4.591456@2] snd_tdm ff660000.audiobus:tdm@2: aml_tdm_get_pins error!
[    4.597832@2] aml_tdm_platform_probe(), share en = 1[    4.602603@2] No channel mask node Channel_Mask
[    4.608173@2] aml_spdif_platform_probe, register soc platform
[    4.612968@2] aml_spdif_platform_probe, register soc platform
[    4.619273@2] audio-ddr-manager ff660000.audiobus:ddr_manager: 0, irqs toddr 24, frddr 28
[    4.626729@2] audio-ddr-manager ff660000.audiobus:ddr_manager: 1, irqs toddr 25, frddr 29
[    4.629108@3] meson-mmc: actual_clock :400000, HHI_nand: 0x80
[    4.629111@3] meson-mmc: [meson_mmc_clk_set_rate_v3] after clock: 0x1000033c
[    4.647600@2] audio-ddr-manager ff660000.audiobus:ddr_manager: 2, irqs toddr 26, frddr 30
[    4.655753@2] audio-ddr-manager ff660000.audiobus:ddr_manager: 3, irqs toddr 27, frddr 31
[    4.664670@2] audiolocker_platform_probe
[    4.669858@2] Register vad
[    4.693172@3] meson-mmc: actual_clock :50000000, HHI_nand: 0x80
[    4.693457@3] meson-mmc: [meson_mmc_clk_set_rate_v3] after clock: 0x10000354
[    4.700588@3] sd: new high speed SDHC card at address 59b4
[    4.705969@3] sd: clock 50000000, 4-bit-bus-width
 [    4.715321@3] mmcblk1: sd:59b4 SMI   15.0 GiB
[    4.716411@3]  mmcblk1: p1 p2
[    4.877169@2] aml_dai_spdif_probe
[    4.878081@2] asoc-aml-card auge_sound: dummy <-> SPDIF mapping ok
[    4.881095@2] master_mode(1), binv(1), finv(1) out_skew(2), in_skew(3)
[    4.887847@2] asoc-aml-card auge_sound: T9015-audio-hifi <-> TDM-C mapping ok
[    4.898121@2] snd_card_add_kcontrols card:ffffffc0602f0818
[    4.900079@2] effect_v2 is not init
[    4.903558@2] Failed to add VAD controls
[    4.907466@2] eq/drc v1 function enable
[    4.911262@2] no node audio_effect for eq/drc info!
[    4.916115@2] Failed to add audio effects v1 controls
[    4.921331@2] GACT probability NOT on
[    4.924775@2] Mirror/redirect action on
[    4.928606@2] u32 classifier
[    4.931450@2]     Actions configured
[    4.935012@2] Netfilter messages via NETLINK v0.30.
[    4.940076@2] nf_conntrack version 0.5.0 (16384 buckets, 65536 max)
[    4.946335@2] ctnetlink v0.93: registering with nfnetlink.
[    4.952404@2] xt_time: kernel timezone is -0000
[    4.956148@2] ipip: IPv4 and MPLS over IPv4 tunneling driver
[    4.962095@2] IPv4 over IPsec tunneling driver
[    4.966574@2] ip_tables: (C) 2000-2006 Netfilter Core Team
[    4.971755@2] arp_tables: arp_tables: (C) 2002 David S. Miller
[    4.977464@2] Initializing XFRM netlink socket
[    4.982280@2] NET: Registered protocol family 10
[    4.987415@2] mip6: Mobile IPv6
[    4.989553@2] ip6_tables: (C) 2000-2006 Netfilter Core Team
[    4.995733@2] sit: IPv6, IPv4 and MPLS over IPv4 tunneling driver
[    5.001971@2] NET: Registered protocol family 17
[    5.005764@2] NET: Registered protocol family 15
[    5.010346@2] bridge: filtering via arp/ip/ip6tables is no longer available by default. Update your scripts to load br_netfilter if you need this.
[    5.023503@2] Bluetooth: RFCOMM TTY layer initialized
[    5.028443@2] Bluetooth: RFCOMM socket layer initialized
[    5.033745@2] Bluetooth: RFCOMM ver 1.11
[    5.037628@2] Bluetooth: BNEP (Ethernet Emulation) ver 1.3
[    5.043083@2] Bluetooth: BNEP filters: protocol multicast
[    5.048456@2] Bluetooth: BNEP socket layer initialized
[    5.053570@2] Bluetooth: HIDP (Human Interface Emulation) ver 1.2
[    5.059636@2] Bluetooth: HIDP socket layer initialized
[    5.064771@2] l2tp_core: L2TP core driver, V2.0
[    5.069267@2] l2tp_ppp: PPPoL2TP kernel driver, V2.0
[    5.074192@2] l2tp_ip: L2TP IP encapsulation support (L2TPv3)
[    5.079929@2] l2tp_netlink: L2TP netlink interface
[    5.084709@2] l2tp_eth: L2TP ethernet pseudowire support (L2TPv3)
[    5.090771@2] l2tp_debugfs: L2TP debugfs support
[    5.095339@2] l2tp_ip6: L2TP IP encapsulation support for IPv6 (L2TPv3)
[    5.101955@2] NET: Registered protocol family 35
[    5.106690@2] Key type dns_resolver registered
[    5.111729@2] Registered swp emulation handler
[    5.115369@2] Registered cp15_barrier emulation handler
[    5.120566@2] Registered setend emulation handler
[    5.125269@2] disable EAS feature
[    5.130171@2] registered taskstats version 1
[    5.144688@3] dwc3 ff500000.dwc3: Configuration mismatch. dr_mode forced to host
[    5.149269@3] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    5.152091@3] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 1
[    5.160269@3] xhci-hcd xhci-hcd.0.auto: hcc params 0x0228fe6c hci version 0x110 quirks 0x20010010
[    5.168783@3] xhci-hcd xhci-hcd.0.auto: irq 14, io mem 0xff500000
[    5.175486@1] hub 1-0:1.0: USB hub found
[    5.178731@1] hub 1-0:1.0: 2 ports detected
[    5.183233@1] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    5.188504@1] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 2
[    5.196354@1] usb usb2: We don't know the algorithms for LPM for this host, disabling LPM.
[    5.205147@2] hub 2-0:1.0: USB hub found
[    5.208443@2] hub 2-0:1.0: 1 port detected
[    5.213153@2] aml_vrtc rtc: setting system clock to 2015-01-01 00:00:12 UTC (1420070412)
[    5.220883@2] dwc_otg: usb0: type: 2 speed: 0, config: 0, dma: 0, id: 0, phy: ffe09000, ctrl: 0
[    5.329866@2] dwc_otg: Core Release: 3.30a
[    5.329893@2] dwc_otg: Setting default values for core params
[    5.334063@2] dwc_otg: curmode: 0, host_only: 0
[    5.350807@2] dwc_otg: Using Buffer DMA mode
[    5.350830@2] dwc_otg: OTG VER PARAM: 1, OTG VER FLAG: 1
[    5.354730@2] dwc_otg: Working on port type = SLAVE
[    5.359585@2] dwc_otg: Dedicated Tx FIFOs mode
[    5.365806@2] meson_cdev probe
[    5.367042@2] thermal: read gpupp failed
[    5.371070@2] meson_cdev index: 0
[    5.374371@2] thermal: read gpupp failed
[    5.378220@2] meson_cdev index: 1
[    5.381430@2] cpucore_cooling_register, max_cpu_core_num:4
[    5.387027@2] meson_cdev index: 2
[    5.390184@2] thermal: read gpupp failed
[    5.394139@2] meson_cdev index: 3
[    5.397430@2] find tzd id: 0
[    5.400346@2] find tzd id: 0
[    5.403138@2] meson_cdev probe done
[    5.406768@2] gxbb_pm: enter meson_pm_probe!
[    5.410812@2] no vddio3v3_en pin[    5.413849@2] pm-meson aml_pm: Can't get switch_clk81
[    5.419753@2] gxbb_pm: meson_pm_probe done
[    5.4235    5.429477@2] meson_uart ff803000.serial: ttyS0 use xtal(24M) 24000000 change 115200 to 115200
[    5.434249@0] Freeing unused kernel memory: 5056K
[    5.453197@0] init: init first stage started!
[    5.453307@0] init: First stage mount skipped (recovery mode)
[    5.458035@0] init: Using Android DT directory /proc/device-tree/firmware/android/
[    5.465419@0] init: Skipped setting INIT_AVB_VERSION (not vbmeta compatible)
[    5.472507@0] init: Loading SELinux policy
[    5.513047@1] usb 1-1: new high-speed USB device number 2 using xhci-hcd
[    5.588879@0] audit: type=1403 audit(1420070412.868:2): policy loaded auid=4294967295 ses=4294967295
[    5.592665@0] selinux: SELinux: Loaded policy from /sepolicy
[    5.592665@0]
[    5.603901@0] selinux: SELinux: Loaded file_contexts
[    5.603901@0]
[    5.609987@0] init: init second stage started!
[    5.624951@0] init: Using Android DT directory /proc/device-tree/firmware/android/
[    5.628086@0] audit: type=1400 audit(1420070412.912:3): avc:  denied  { read } for  pid=1 comm="init" name="uuid" dev="sysfs" ino=15937 scontext=u:r:init:s0 tcontext=u:object_r:sysfs:s0 tclass=file permissive=1
[    5.645653@0] audit: type=1400 audit(1420070412.932:4): avc:  denied  { open } for  pid=1 comm="init" path="/sys/class/efuse/uuid" dev="sysfs" ino=15937 scontext=u:r:init:s0 tcontext=u:object_r:sysfs:s0 tclass=file permissive=1
[    5.669589@0] selinux: SELinux: Loaded file_contexts
[    5.669589@0]
[    5.672229@0] init: Running restorecon...
[    5.680450@0] selinux: SELinux:  Could not stat /dev/block: No such file or directory.
[    5.680450@0]
[    5.686303@0] init: waitid failed: No child processes
[    5.690949@0] init: Couldn't load property file '/system/etc/prop.default': open() failed: No such file or directory: No such file or directory
[    5.707569@0] init: Couldn't load property file '/product/build.prop': open() failed: No such file or directory: No such file or directory
[    5.716072@0] init: Couldn't load property file '/odm/default.prop': open() failed: No such file or directory: No such file or directory
[    5.728330@0] init: Couldn't load property file '/vendor/default.prop': open() failed: No such file or directory: No such file or directory
[    5.728470@1] hub 1-1:1.0: USB hub found
[    5.740743@1] hub 1-1:1.0: 4 ports detected
[    5.754065@0] audit: type=1400 audit(1420070413.036:5): avc:  denied  { create } for  pid=1 comm="init" name="cgroup.procs" scontext=u:r:init:s0 tcontext=u:object_r:rootfs:s0 tclass=file permissive=1
[    5.757357@1] ueventd: ueventd started!
[    5.760668@1] selinux: SELinux: Loaded file_contexts
[    5.760668@1]
[    5.760719@1] ueventd: Parsing file /ueventd.rc...
[    5.761492@1] ueventd: Parsing file /vendor/ueventd.rc...
[    5.761549@1] ueventd: Unable to read config file '/vendor/ueventd.rc': open() failed: No such file or directory
[    5.761590@1] ueventd: Parsing file /odm/ueventd.rc...
[    5.761640@1] ueventd: Unable to read config file '/odm/ueventd.rc': open() failed: No such file or directory
[    5.761745@1] ueventd: Parsing file /ueventd.odroidc4.rc...
[    5.762305@1] ueventd: /ueventd.odroidc4.rc: 102: /sys/ lines must have 5 entries
[    5.817703@2] usb 2-1: new SuperSpeed USB device number 2 using xhci-hcd
[    5.831856@0] audit: type=1400 audit(1420070413.116:6): avc:  denied  { write } for  pid=1 comm="init" path="/acct/uid_0/pid_2121/cgroup.procs" dev="rootfs" ino=660 scontext=u:r:init:s0 tcontext=u:object_r:rootfs:s0 tclass=file permissive=1
[    5.948790@2] hub 2-1:1.0: USB hub found
[    5.949026@2] hub 2-1:1.0: 4 ports detected
[    6.165620@3] ueventd: Coldboot took 0.4 seconds
[    6.170647@1] audit: type=1400 audit(1420070413.452:7): avc:  denied  { write } for  pid=1 comm="init" name="watermark_scale_factor" dev="proc" ino=1336 scontext=u:r:init:s0 tcontext=u:object_r:proc_vm_writable:s0 tclass=file permissive=1
[    6.190487@2] audit: type=1400 audit(1420070413.472:8): avc:  denied  { execute } for  pid=2508 comm="kworker/u8:1" name="busybox" dev="rootfs" ino=10410 scontext=u:r:kernel:s0 tcontext=u:object_r:rootfs:s0 tclass=file permissive=1
[    6.206646@2] audit: type=1400 audit(1420070413.488:9): avc:  denied  { execute_no_trans } for  pid=2508 comm="kworker/u8:1" path="/sbin/busybox" dev="rootfs" ino=10410 scontext=u:r:kernel:s0 tcontext=u:object_r:rootfs:s0 tclass=file permissive=1
[    6.228645@2] audit: type=1400 audit(1420070413.508:10): avc:  denied  { read } for  pid=2508 comm="modprobe" name="__properties__" dev="tmpfs" ino=564 scontext=u:r:kernel:s0 tcontext=u:object_r:properties_device:s0 tclass=dir permissive=1
[    6.249543@2] audit: type=1400 audit(1420070413.532:11): avc:  denied  { open } for  pid=2508 comm="modprobe" path="/dev/__properties__" dev="tmpfs" ino=564 scontext=u:r:kernel:s0 tcontext=u:object_r:properties_device:s0 tclass=dir permissive=1
[    6.271415@2] audit: type=1400 audit(1420070413.552:12): avc:  denied  { read } for  pid=2508 comm="modprobe" name="stat" dev="proc" ino=4026531958 scontext=u:r:kernel:s0 tcontext=u:object_r:proc_stat:s0 tclass=file permissive=1
[    6.291266@2] audit: type=1400 audit(1420070413.572:13): avc:  denied  { open } for  pid=2508 comm="modprobe" path="/proc/stat" dev="proc" ino=4026531958 scontext=u:r:kernel:s0 tcontext=u:object_r:proc_stat:s0 tclass=file permissive=1
[    6.311991@2] audit: type=1400 audit(1420070413.592:14): avc:  denied  { getattr } for  pid=2508 comm="modprobe" path="/proc/stat" dev="proc" ino=4026531958 scontext=u:r:kernel:s0 tcontext=u:object_r:proc_stat:s0 tclass=file permissive=1
[    6.342057@0] healthd: No battery devices found
[    6.342360@0] healthd: battery none chg=
[    6.346562@3] meson-remote ff808040.rc: default protocol = 0x1 and id = 0
[    6.348213@1] file system registered
[    6.355167@3] meson-remote ff808040.rc: reg=0x0, val=0x1f40190
[    6.360970@3] meson-remote ff808040.rc: reg=0x4, val=0x12c00c8
[    6.366777@3] meson-remote ff808040.rc: reg=0x8, val=0x960050
[    6.372497@3] meson-remote ff808040.rc: reg=0xc, val=0x480028
[    6.378217@3] meson-remote ff808040.rc: reg=0x10, val=0x70fa0013
[    6.384197@3] meson-remote ff808040.rc: reg=0x18, val=0x8616800
[    6.390090@3] meson-remote ff808040.rc: reg=0x1c, val=0x9f00
[    6.395723@3] meson-remote ff808040.rc: reg=0x20, val=0x0
[    6.401096@3] meson-remote ff808040.rc: reg=0x24, val=0x0
[    6.406470@3] meson-remote ff808040.rc: reg=0x28, val=0x0
[    6.411851@0] meson-remote ff808040.rc: default protocol = 0x1 and id = 0
[    6.418606@0] meson-remote ff808040.rc: reg=0x0, val=0x1f40190
[    6.424410@0] meson-remote ff808040.rc: reg=0x4, val=0x12c00c8
[    6.430217@0] meson-remote ff808040.rc: reg=0x8, val=0x960050
[    6.435937@0] meson-remote ff808040.rc: reg=0xc, val=0x480028
[    6.441657@0] meson-remote ff808040.rc: reg=0x10, val=0x70fa0013
[    6.447637@0] meson-remote ff808040.rc: reg=0x18, val=0x8616800
[    6.453530@0] meson-remote ff808040.rc: reg=0x1c, val=0x9f00
[    6.459163@0] meson-remote ff808040.rc: reg=0x20, val=0x0
[    6.464536@0] meson-remote ff808040.rc: reg=0x24, val=0x0
[    6.469910@0] meson-remote ff808040.rc: reg=0x28, val=0x0
[    6.475287@1] meson-remote ff808040.rc: default protocol = 0x1 and id = 0
[    6.477733@2] assign_ffs_buffer FFS_BUFFER_MAX=100!!!
[    6.486439@2] read descriptors
[    6.486449@2] read strings
[    6.492797@1] meson-remote ff808040.rc: reg=0x0, val=0x1f40190
[    6.498597@1] meson-remote ff808040.rc: reg=0x4, val=0x12c00c8
[    6.504403@1] meson-remote ff808040.rc: reg=0x8, val=0x960050
[    6.510123@1] meson-remote ff808040.rc: reg=0xc, val=0x480028
[    6.515843@1] meson-remote ff808040.rc: reg=0x10, val=0x70fa0013
[    6.521823@1] meson-remote ff808040.rc: reg=0x18, val=0x8616800
[    6.527717@1] meson-remote ff808040.rc: reg=0x1c, val=0x9f00
[    6.533350@1] meson-remote ff808040.rc: reg=0x20, val=0x0
[    6.538724@1] meson-remote ff808040.rc: reg=0x24, val=0x0
[    6.544096@1] meson-remote ff808040.rc: reg=0x28, val=0x0
# [   11.673029@0] vout: aml_tvout_mode_work: monitor_timeout

#
# [   26.361365@0] systemcontrol: [ubootenv] env data=[rootfstype=ramfs init=/init console=ttyS0,115200n8 no_console_suspend earlyprintk=aml-uart,0xff803000 ramoops.pstore_en=1 ramoops.record_size=0x8000 ramoops.console_size=0x4000 logo=osd1,loaded,0x3d800000 vout=1080p60hz,enable hdmimode=1080p60hz voutmode= cvbsmode=576cvbs osd_reverse=0 video_reverse=0 androidboot.selinux=permissive jtag=disable androidboot.hardware=odroidc4 recovery_part=recovery recovery_offset=0 otg_device=1 buildvariant=eng]
[   26.399485@0] systemcontrol: [ubootenv] key(rootfstype) value(ramfs)systemcontrol: [ubootenv] key(init) value(/init)systemcontrol: [ubootenv] key(console) value(ttyS0)systemcontrol: [ubootenv] key(earlyprintk) value(aml-uart)systemcontrol: [ubootenv] key(ramoops.pstore_en) value(1)systemcontrol: [ubootenv] key(ramoops.record_size) value(0x8000)systemcontrol: [ubootenv] key(ramoops.console_size) value(0x4000)systemcontrol: [ubootenv] key(logo) value(osd1)systemcontrol: [ubootenv] key(outputmode) value(1080p60hz)[   26.445501@2] selinux: avc:  denied  { set } for property=vendor.system.support.dolbyvision pid=2510 uid=0 gid=0 scontext=u:r:recovery:s0 tcontext=u:object_r:vendor_platform_prop:s0 tclass=property_service permissive=1
[   26.445501@2]
[   26.465618@3] VID: VD1 off
[   26.468427@3] fb: osd[0] enable: 0 (recovery)
[   26.477455@0] fb: osd[1] enable: 0 (recovery)
[   26.493938@0] audit: type=1400 audit(1420070433.776:15): avc:  denied  { read } for  pid=2510 comm="recovery" name="u:object_r:vendor_persist_prop:s0" dev="tmpfs" ino=636 scontext=u:r:recovery:s0 tcontext=u:object_r:vendor_persist_prop:s0 tclass=file permissive=1
[   26.515731@0] audit: type=1400 audit(1420070433.800:16): avc:  denied  { open } for  pid=2510 comm="recovery" path="/dev/__properties__/u:object_r:vendor_persist_prop:s0" dev="tmpfs" ino=636 scontext=u:r:recovery:s0 tcontext=u:object_r:vendor_persist_prop:s0 tclass=file permissive=1
[   26.540702@0] audit: type=1400 audit(1420070433.824:17): avc:  denied  { getattr } for  pid=2510 comm="recovery" path="/dev/__properties__/u:object_r:vendor_persist_prop:s0" dev="tmpfs" ino=636 scontext=u:r:recovery:s0 tcontext=u:object_r:vendor_persist_prop:s0 tclass=file permissive=1
[   26.566052@0] hdmitx: system: set hdcp_pwr 1
[   26.590735@1] init: Received control message 'stop' for 'hdcp_tx22' from pid: 2510 (/sbin/recovery)
[   26.594208@1] init: No such service 'hdcp_tx22' for ctl.stop
[   26.620006@2] hdmitx: system: restore hdcp_pwr 0
[   26.622547@2] vout: vmode set to 1080p60hz
[   26.623148@2] fb: current vmode=1080p60hz, cmd: 0x10000
[   26.628296@2] vlock: event MODE_CHANGE_PRE 0
[   26.632522@2] hdmitx: hdmitx_set_current_vmode[4036]
[   26.637457@2] hdmitx: system: recalc before 1080p60hz 2997 50
[   26.643192@2] hdmitx: system: recalc after 1080p60hz 2997 50
[   26.648815@2] hdmitx: system: get current mode: 1080p60hz
[   26.654230@2] hdmitx: system: update physcial size: 16 9
[   26.659486@2] hdmitx: system: [set_disp_mode_auto] ALREADY init VIC = 16
[   26.666151@2] hdmitx: system: update rx hdr info 0
[   26.670910@2] vout: new mode 1080p60hz set ok
[   26.675248@2] DOLBY: vout_notify_callback: VOUT_EVENT_MODE_CHANGE
[   26.681312@2] fb: current vmode=1080p60hz, cmd: 0x20000
[   26.686512@2] fb: outputmode changed to 1080p60hz, reset osd1, (0, 0, 1279, 719) -> (0, 0, 1919, 1079)
[   26.727560@0] fb: osd[1] enable: 1 (recovery)
[   26.744245@0] vlock: event MODE_CHANGE
[   26.744472@0] audit: type=1400 audit(1420070434.028:18): avc:  denied  { read } for  pid=2510 comm="recovery" name="u:object_r:netflix_prop:s0" dev="tmpfs" ino=613 scontext=u:r:recovery:s0 tcontext=u:object_r:netflix_prop:s0 tclass=file permissive=1
[   26.764515@0] audit: type=1400 audit(1420070434.044:19): avc:  denied  { open } for  pid=2510 comm="recovery" path="/dev/__properties__/u:object_r:netflix_prop:s0" dev="tmpfs" ino=613 scontext=u:r:recovery:s0 tcontext=u:object_r:netflix_prop:s0 tclass=file permissive=1
[   26.788208@0] audit: type=1400 audit(1420070434.068:20): avc:  denied  { getattr } for  pid=2510 comm="recovery" path="/dev/__properties__/u:object_r:netflix_prop:s0" dev="tmpfs" ino=613 scontext=u:r:recovery:s0 tcontext=u:object_r:netflix_prop:s0 tclass=file permissive=1
[   26.812772@1] selinux: avc:  denied  { set } for property=vendor.display-size pid=2510 uid=0 gid=0 scontext=u:r:recovery:s0 tcontext=u:object_r:netflix_prop:s0 tclass=property_service permissive=1
[   26.812772@1]
[   27.361064@2] fb: malloc_osd_memory, cma:ffffff800aa0ba60
[   27.361101@2] fb: malloc_osd_memory, 1219, base:0x00000000cd400000, size:8388608
[   27.368276@2] fb: use ion buffer for fb memory, fb_index=0
[   27.373668@2] fb: OSD0 as afbcd mode,afbc_type=2
[   27.385601@2] meson-fb meson-fb: create ion_client ffffffc0c7b1c480, handle=ffffffc0c70b47c0
[   27.388398@2] meson-fb meson-fb: ion memory(0): created fb at 0x00000000e5800000, size 25 MiB
[   27.396902@2] fb:  0, phy: 0x00000000e5800000, vir:0xffffff800aad9000, size=26112K
[   27.396902@2]
[   27.406086@2] fb: Frame buffer memory assigned at[   27.410591@2] fb:  0, phy: 0x00000000e5800000, vir:0xffffff800aad9000, size=26112K
[   27.410591@2]
[   27.419779@2] fb:  0, phy: 0x00000000e5800000, vir:0xffffff800aad9000, size=26112K
[   27.419779@2]
[   27.429018@2] fb: logo_index=1,fb_index=0
[   27.432941@2] fb: ---------------clear fb0 memory ffffff800aad9000
[   27.444449@2] fb: osd[0] canvas.idx =0x40
[   27.444469@2] fb: osd[0] canvas.addr=0xe5800000
[   27.447596@2] fb: osd[0] canvas.width=7680
[   27.451670@2] fb: osd[0] canvas.height=2160
[   27.455830@2] fb: osd[0] frame.width=1920
[   27.459816@2] fb: osd[0] frame.height=1080
[   27.463888@2] fb: osd[0] out_addr_id =0x1
[   27.495004@0] fb: osd_release now.index=0,open_count=1
[   27.511465@0] fb: osd[0] enable: 0 (recovery)
[   27.528404@0] fb: osd[0] enable: 1 (recovery)
[   27.832187@1] fb: osd[0] enable: 0 (recovery)
[   27.845304@1] fb: osd[1] enable: 0 (recovery)
[   27.895269@1] fb: osd[0] enable: 1 (recovery)
[   28.067438@0] audit: type=1400 audit(1420070435.348:21): avc:  denied  { open } for  pid=2510 comm="recovery" path="/dev/__properties__/u:object_r:firstboot_prop:s0" dev="tmpfs" ino=598 scontext=u:r:recovery:s0 tcontext=u:object_r:firstboot_prop:s0 tclass=file permissive=1
[   28.086066@0] audit: type=1400 audit(1420070435.372:22): avc:  denied  { getattr } for  pid=2510 comm="recovery" path="/dev/__properties__/u:object_r:firstboot_prop:s0" dev="tmpfs" ino=598 scontext=u:r:recovery:s0 tcontext=u:object_r:firstboot_prop:s0 tclass=file permissive=1
[   28.110470@0] audit: type=1400 audit(1420070435.396:23): avc:  denied  { open } for  pid=2510 comm="recovery" path="/dev/__properties__/u:object_r:last_boot_reason_prop:s0" dev="tmpfs" ino=600 scontext=u:r:recovery:s0 tcontext=u:object_r:last_boot_reason_prop:s0 tclass=file permissive=1
[   28.135720@0] audit: type=1400 audit(1420070435.416:24): avc:  denied  { getattr } for  pid=2510 comm="recovery" path="/dev/__properties__/u:object_r:last_boot_reason_prop:s0" dev="tmpfs" ino=600 scontext=u:r:recovery:s0 tcontext=u:object_r:last_boot_reason_prop:s0 tclass=file permissive=1
[   64.537018@3] fb: mem_free_work, free memory: addr:800000

#
