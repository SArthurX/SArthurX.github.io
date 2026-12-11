---
title: "Kernel Space 亂走"
description: "學習 Linux Kernel 開發筆記"
pubDate: 2026-12-12
---

# Kernel Space 亂走

## 開發環境
wip

## Qemu 
為了不每次都要重新擦拔sd卡，可以用Qemu來模擬硬體

qemu-system-riscv64 包含在 qemu-system-misc 這個套件裡（會一併帶入內建的 OpenSBI 韌體 \
gdb-multiarch 用來做跨架構（x86_64 除錯 RISC-V）單步除錯 \
cpio 後面打包最小檔案系統 (initramfs) 會用到。

``` bash
sudo apt update
sudo apt install -y qemu-system-misc gdb-multiarch cpio
```



可以這樣確認是否安裝成功
```bash
qemu-system-riscv64 --version
gdb-multiarch --version
```

1. QEMU是什麼
把 qemu-system-riscv64 想像成「跑在電腦軟體裡的一塊完整 RISC-V 開發板」——它模擬了 CPU 核心、RAM、中斷控制器（PLIC/CLINT）、UART、Timer、虛擬磁碟與網路。

2. QEMU 常用參數

| 實體開發板做的事 | QEMU 對應參數 | 說明 |
| --- | --- | --- |
| 選一塊開發板 | `-M virt` | QEMU 內建的通用虛擬平臺 |
| 決定 CPU 核數與 RAM | `-smp 2 -m 512M` | 2 顆 RISC-V 核心、512MB RAM |
| 內建 Bootloader (OpenSBI) | `-bios default` | 預設自動載入 OpenSBI（類似實機的 FSBL/OpenSBI 階段） |
| 載入 Kernel 映像檔 | `-kernel Image` | 直接把 Linux Kernel 放進記憶體開機 |
| 接 SD 卡 / 根檔案系統 | `-initrd initramfs.cpio.gz` | 最輕量做法：把整個最小 rootfs 載入 RAM 開機 |
| Kernel 開機參數 | `-append "console=ttyS0 ..."` | 等同 U-Boot 的 `bootargs` |
| 接 USB-TTL 看 UART | `-nographic` | 不開圖形視窗，把虛擬板子的 UART0 直接導到你目前的終端機 |
| 接 JTAG / OpenOCD | `-s -S` | `-s` 開啟 GDB Server (`tcp::1234`)；`-S` 開機先暫停 CPU 等 GDB 連上 |
| 匯出 / 替換 Device Tree | `-M virt,dumpdtb=virt.dtb` / `-dtb my.dtb` | 把虛擬板子的 DTB 抓出來研究，或換成你自己改過的 DTB！ |

3. 完整啟動指令範例
```
qemu-system-riscv64 \
  -M virt \
  -smp 2 -m 512M \
  -nographic \
  -bios default \
  -kernel Image \
  -initrd initramfs.cpio.gz \
  -append "console=ttyS0 rdinit=/init nokaslr" \
  -s -S
```

- nokaslr：關閉核心位址隨機化，這樣 GDB 下斷點時符號位址才會完全對得上。
- 加上 -s -S 後，畫面會靜止不動（正常現象，CPU 停在第一條指令），這時開另一個終端機執行：
``` bash
gdb-multiarch vmlinux
(gdb) target remote :1234
(gdb) b start_kernel
(gdb) c
```
4. 一些快捷鍵 \
在 `-nographic` 模式下，按 `Ctrl+C` 只會傳給裡面的 Linux，不會關閉 QEMU。

* 離開 / 強制關閉 QEMU：先按 Ctrl+a，放開後再按 x
* 切換 QEMU Monitor 控制台：先按 Ctrl+a，放開後再按 c（再按一次切回 Linux UART
    * Monitor 裡有很多對 SoC 開發者超有用的指令，例如：
        * info mtree：印出這塊虛擬 SoC 完整的 Memory Map（所有周邊 MMIO 位址！）
        * info registers：看目前 CPU 所有暫存器
        * xp /16xw 0x80200000：直接看實體記憶體內容
        * q：直接結束 QEMU



## Step 1: 建立實驗目錄並編譯給 QEMU 用的 Debug Kernel
```bash
mkdir -p /workspace/qemu-lab/{linux-build,busybox-build,rootfs}

export CROSS_COMPILE=/workspace/duo-buildroot-sdk-v2/host-tools/gcc/riscv64-linux-musl-x86_64/bin/riscv64-unknown-linux-musl-
export ARCH=riscv
export KBUILD_OUT=/workspace/qemu-lab/linux-build

cd /workspace/duo-buildroot-sdk-v2/linux_5.10


# 在 arch/riscv/Kconfig 裡，這份Sophgo把 CONFIG_COMPAT（64 位元核心相容 32 位元 user space 程式）設成了 default y。
# 一旦開了 CONFIG_COMPAT，include/linux/uaccess.h 就會編譯 copy_in_user() 並呼叫 raw_copy_in_user()，但這份 5.10 分支的 arch/riscv 實際上沒有實作 raw_copy_in_user()。
# 原本 Duo 256M 的板級 defconfig 有手動關掉 CONFIG_COMPAT 所以不會出錯，但通用 defconfig 繼承了 default y 就中招了。

# 解法 核心常用小工具：scripts/config，並直接關閉COMPAT
./scripts/config --file $KBUILD_OUT/.config --disable COMPAT
make O=$KBUILD_OUT olddefconfig
make O=$KBUILD_OUT -j$(nproc) Image modules
```

編完後你會得到兩個關鍵檔案：

* `$KBUILD_OUT/arch/riscv/boot/Image`：給 QEMU 開機的 Kernel 映像檔
* `$KBUILD_OUT/vmlinux`：內含完整 DWARF debug symbols（defconfig 已預設開啟 CONFIG_DEBUG_INFO=y），給 gdb-multiarch 載入符號用


## Step 2: 製作最小 BusyBox initramfs.cpio.gz
SDK 的 buildroot/dl/busybox/ 裡已經有 busybox-1.37.0.tar.bz2，直接解壓編一個靜態連結（無外部 .so 相依）的標準 RISC-V BusyBox
``` bash
export CROSS_COMPILE=/workspace/duo-buildroot-sdk-v2/host-tools/gcc/riscv64-linux-musl-x86_64/bin/riscv64-unknown-linux-musl-

cd /workspace/qemu-lab/busybox-1.37.0

# [註1]（關掉 RISC-V 用不到的 x86 SHA 硬體加速選項）
sed -i 's/CONFIG_SHA1_HWACCEL=y/# CONFIG_SHA1_HWACCEL is not set/' ../busybox-build/.config
sed -i 's/CONFIG_SHA256_HWACCEL=y/# CONFIG_SHA256_HWACCEL is not set/' ../busybox-build/.config

# 用 && 串起來，確認編譯成功才執行 install
make O=../busybox-build \
  ARCH=riscv \
  CROSS_COMPILE=$CROSS_COMPILE \
  EXTRA_CFLAGS="-march=rv64imafdc -mabi=lp64d" \
  EXTRA_LDFLAGS="-march=rv64imafdc -mabi=lp64d" \
  -j$(nproc) && \
make O=../busybox-build \
  ARCH=riscv \
  CROSS_COMPILE=$CROSS_COMPILE \
  EXTRA_CFLAGS="-march=rv64imafdc -mabi=lp64d" \
  EXTRA_LDFLAGS="-march=rv64imafdc -mabi=lp64d" \
  CONFIG_PREFIX=/workspace/qemu-lab/rootfs \
  install
```

### 遇到問題 [註1]
```
  CC      libbb/getopt32.o
  CC      libbb/getopt_allopts.o
  CC      libbb/getpty.o
  CC      libbb/hash_md5_sha.o
/workspace/qemu-lab/busybox-1.37.0/libbb/hash_md5_sha.c: In function 'sha1_end':
/workspace/qemu-lab/busybox-1.37.0/libbb/hash_md5_sha.c:1316:28: error: 'sha1_process_block64_shaNI' undeclared (first use in this function); did you mean 'sha1_process_block64'?
 1316 |   || ctx->process_block == sha1_process_block64_shaNI
      |                            ^~~~~~~~~~~~~~~~~~~~~~~~~~
      |                            sha1_process_block64
/workspace/qemu-lab/busybox-1.37.0/libbb/hash_md5_sha.c:1316:28: note: each undeclared identifier is reported only once for each function it appears in
make[2]: *** [/workspace/qemu-lab/busybox-1.37.0/scripts/Makefile.build:198：libbb/hash_md5_sha.o] 错误 1
make[1]: *** [/workspace/qemu-lab/busybox-1.37.0/Makefile:744：libbb] 错误 2
make: *** [Makefile:112：install] 错误 2
```

### 排查思路
看報錯行號：打開 hash_md5_sha.c，這行包在 #if ENABLE_SHA1_HWACCEL 裡。\
看關鍵字線索：shaNI 是 x86 的 Intel SHA-NI 指令集，RISC-V 並沒有這支函式，但 BusyBox 1.37.0 的 defconfig 預設開了 CONFIG_SHA1_HWACCEL=y / CONFIG_SHA256_HWACCEL=y，且上游程式碼漏了架構判斷。 \
為什麼 SDK 的 ./build.sh 編同一個 BusyBox 卻沒報錯？ 去翻 Buildroot 的套件目錄 buildroot/package/busybox/，看到裡面藏了一張 0010-libbb-sha-add-missing-sha-NI-guard.patch——Buildroot 編譯時會自動幫 tarball 打 patch，我們手動解壓所以沒打到 patch！

> 之後手動編任何開源套件報錯、但 SDK 原本編得過時，第一時間去 buildroot/package/<套件名>/ 看 *.patch！

file 驗證一下產物是否真的是靜態連結的標準 RISC-V 執行檔
```bash 
file /workspace/qemu-lab/rootfs/bin/busybox
```

接著補上最小 Linux 開機目錄、/init 腳本，打包成 initramfs.cpio.gz：
``` bash
cd /workspace/qemu-lab/rootfs
mkdir -p proc sys dev etc/init.d lib/modules

cat << 'EOF' > init
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev
mkdir -p /sys/kernel/debug
mount -t debugfs none /sys/kernel/debug

echo "=========================================="
echo "  Welcome to RISC-V Linux 5.10 on QEMU!"
echo "=========================================="

# 開啟有 job control 的 shell（Ctrl+C 可正常運作）
exec setsid cttyhack /bin/sh
EOF

chmod +x init
```
* mount -t proc/sysfs/devtmpfs/debugfs：這四個都是核心的虛擬檔案系統（不佔磁碟空間，所以來源寫 none），掛載後才能看到/proc/iomem、/sys/firmware/devicetree/base、/dev/ttyS0 和 /sys/kernel/debug。

* exec setsid cttyhack /bin/sh：
    * exec 讓 /bin/sh 直接取代 PID 1（PID 1 絕不能退出，退出會 Kernel Panic）。
    * setsid + cttyhack 把 UART 綁定為控制終端機，避免出現 can't access tty; job control turned off，讓 Ctrl+C 在 shell 裡正常運作。
* chmod +x init：核心透過 execve 執行 /init，若漏了執行權限會開機失敗。


# 打包成 initramfs
``` bash
find . -print0 | cpio --null -ov --format=newc | gzip -9 > /workspace/qemu-lab/initramfs.cpio.gz
```

* find . -print0：把 rootfs/ 內所有檔案與 symlink 以 \0 分隔列出（避免檔名空白出錯）。
* cpio --null -ov --format=newc：-o 打包、-v 印出清單；--format=newc 是核心內建解包器唯一認得的 cpio 格式。
* gzip -9：壓縮成 .gz，核心開機時會自動偵測 gzip header 解壓到記憶體。


# Step 3：第一次開機！
``` bash
cd /workspace/qemu-lab

qemu-system-riscv64 \
  -M virt \
  -smp 2 -m 512M \
  -nographic \
  -bios default \
  -kernel linux-build/arch/riscv/boot/Image \
  -initrd initramfs.cpio.gz \
  -append "console=ttyS0 rdinit=/init nokaslr"
```

* -M virt：QEMU 內建的 RISC-V 標準虛擬開發板；-smp 2 -m 512M：雙核 512MB RAM。
* -bios default：自動載入 OpenSBI（M-mode Bootloader，位址 0x80000000），初始化完把控制權交給 S-mode 的 Linux Kernel（0x80200000）。
* -nographic：把虛擬板子的 UART0 直接導到目前的終端機。
* -append "console=ttyS0 rdinit=/init nokaslr"：等同 U-Boot bootargs——指定輸出到 ttyS0、從 initramfs 執行 /init、並關閉核心位址隨機化（nokaslr）為下一步 GDB 除錯鋪路。

## bring up

``` bash
cd /workspace/qemu-lab

qemu-system-riscv64 \
  -M virt \
  -smp 2 -m 512M \
  -nographic \
  -bios default \
  -kernel linux-build/arch/riscv/boot/Image \
  -initrd initramfs.cpio.gz \
  -append "console=ttyS0 rdinit=/init nokaslr"

OpenSBI v1.3
   ____                    _____ ____ _____
  / __ \                  / ____|  _ \_   _|
 | |  | |_ __   ___ _ __ | (___ | |_) || |
 | |  | | '_ \ / _ \ '_ \ \___ \|  _ < | |
 | |__| | |_) |  __/ | | |____) | |_) || |_
  \____/| .__/ \___|_| |_|_____/|___/_____|
        | |
        |_|

Platform Name             : riscv-virtio,qemu
Platform Features         : medeleg
Platform HART Count       : 2
Platform IPI Device       : aclint-mswi
Platform Timer Device     : aclint-mtimer @ 10000000Hz
Platform Console Device   : uart8250
Platform HSM Device       : ---
Platform PMU Device       : ---
Platform Reboot Device    : sifive_test
Platform Shutdown Device  : sifive_test
Platform Suspend Device   : ---
Platform CPPC Device      : ---
Firmware Base             : 0x80000000
Firmware Size             : 332 KB
Firmware RW Offset        : 0x40000
Firmware RW Size          : 76 KB
Firmware Heap Offset      : 0x4a000
Firmware Heap Size        : 36 KB (total), 2 KB (reserved), 9 KB (used), 24 KB (free)
Firmware Scratch Size     : 4096 B (total), 760 B (used), 3336 B (free)
Runtime SBI Version       : 1.0

Domain0 Name              : root
Domain0 Boot HART         : 0
Domain0 HARTs             : 0*,1*
Domain0 Region00          : 0x0000000002000000-0x000000000200ffff M: (I,R,W) S/U: ()
Domain0 Region01          : 0x0000000080040000-0x000000008005ffff M: (R,W) S/U: ()
Domain0 Region02          : 0x0000000080000000-0x000000008003ffff M: (R,X) S/U: ()
Domain0 Region03          : 0x0000000000000000-0xffffffffffffffff M: (R,W,X) S/U: (R,W,X)
Domain0 Next Address      : 0x0000000080200000
Domain0 Next Arg1         : 0x000000009fe00000
Domain0 Next Mode         : S-mode
Domain0 SysReset          : yes
Domain0 SysSuspend        : yes

Boot HART ID              : 0
Boot HART Domain          : root
Boot HART Priv Version    : v1.12
Boot HART Base ISA        : rv64imafdch
Boot HART ISA Extensions  : time,sstc
Boot HART PMP Count       : 16
Boot HART PMP Granularity : 4
Boot HART PMP Address Bits: 54
Boot HART MHPM Count      : 16
Boot HART MIDELEG         : 0x0000000000001666
Boot HART MEDELEG         : 0x0000000000f0b509

### 結果就卡在這裡
```



一、遇到「OpenSBI 跳進 0x80200000 後完全沒任何 printk」，先懷疑它死在進 start_kernel() 之前的組語階段。這時在 QEMU 加上 -s（不用 -S），讓它卡住後用 gdb-multiarch linux-build/vmlinux 連上去看五個 RISC-V 關鍵 CSR 暫存器：

抓到的現場數據：
* pc = 0xffffffe000201040 → 停在 head.S:96，就在 csrw CSR_SATP, a0 開啟 MMU 的下一條指令！
* satp = 0x800000000008137c → 最高位 8 代表 Sv39 MMU 剛剛打開。
* scause = 0xc (12) → RISC-V 規格書定義 Exception Code 12 = Instruction Page Fault（取指分頁錯誤）！
* stval = 0xffffffe000201040 → 失敗的虛擬位址就是 pc 自己（而且 stvec 當時也指著這裡，於是觸發無窮靜默迴圈）。

為什麼 MMU 一打開就 Page Fault？

[duo-buildroot-sdk-v2/linux_5.10/arch/riscv/include/asm/pgtable-bits.h](https://github.com/milkv-duo/duo-buildroot-sdk-v2/blob/6f8962c394dd0a05729abb089f0feb7d5cc4aa5e/linux_5.10/arch/riscv/include/asm/pgtable-bits.h#L27)
``` c
/* T-HEAD C9xx extend */
#define _PAGE_SEC   (1UL << 59)   /* Security */
#define _PAGE_SHARE (1UL << 60)   /* Shareable */
#define _PAGE_BUF   (1UL << 61)   /* Bufferable */
#define _PAGE_CACHE (1UL << 62)   /* Cacheable */
#define _PAGE_SO    (1UL << 63)   /* Strong Order */
```

1. 標準 [RISC-V Sv39](https://docs.riscv.org/reference/isa/v20260120/priv/supervisor.html#sv39) 規格規定頁表項（PTE）的 bits [63:54] 是保留位元、必須為 0，只要非零，MMU 硬體就會直接丟出 Page Fault。
2.平頭哥/算能的 linux_5.10 分支把 C906 私有的 Cache/Buffer/Share 屬性位元直接寫死在 PTE 的 59..63 位（另外 cacheflush.c 裡還寫死了平頭哥專屬指令 .long 0x02b5000b）。在實體 Duo 256M 上由原廠 OpenSBI 開啟私有暫存器 mxstatus.MAEE=1 來解讀這些位元；但在標準 QEMU virt 上就會立刻觸發 Sv39 Page Fault。

改用上游的Kernel，清掉舊的編譯輸出，重新編譯標準 RISC-V Debug Kernel
``` bash
cd /workspace/qemu-lab

# 從 kernel.org 官方 CDN 下載標準 Linux 5.10.230 原始碼
curl -LO https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.10.230.tar.xz

# 解壓縮到 qemu-lab/linux-5.10.230/
tar -xf linux-5.10.230.tar.xz

export CROSS_COMPILE=/workspace/duo-buildroot-sdk-v2/host-tools/gcc/riscv64-linux-musl-x86_64/bin/riscv64-unknown-linux-musl-
export ARCH=riscv
export KBUILD_OUT=/workspace/qemu-lab/linux-build

# 清空剛剛編壞的 vendor fork 輸出目錄
rm -rf $KBUILD_OUT && mkdir -p $KBUILD_OUT

cd /workspace/qemu-lab/linux-5.10.230

# 1. 套用標準 RISC-V 通用設定（內建支援 QEMU virt 的 PLIC / CLINT / 8250 UART / VirtIO）
make O=$KBUILD_OUT defconfig

# 2. 明確開啟 DEBUG_INFO（原版 defconfig 預設可能沒開，開了 vmlinux 才有完整 GDB 符號與原始碼行號）
./scripts/config --file $KBUILD_OUT/.config --enable DEBUG_INFO
make O=$KBUILD_OUT olddefconfig

# 3. 編譯核心映像檔（Image）與內建模組（modules）
make O=$KBUILD_OUT -j$(nproc) Image modules
```


# up!
```

qemu-system-riscv64 \
  -M virt \
  -smp 2 -m 512M \
  -nographic \
  -bios default \
  -kernel linux-build/arch/riscv/boot/Image \
  -initrd initramfs.cpio.gz \
  -append "console=ttyS0 rdinit=/init nokaslr"

OpenSBI v1.3
   ____                    _____ ____ _____
  / __ \                  / ____|  _ \_   _|
 | |  | |_ __   ___ _ __ | (___ | |_) || |
 | |  | | '_ \ / _ \ '_ \ \___ \|  _ < | |
 | |__| | |_) |  __/ | | |____) | |_) || |_
  \____/| .__/ \___|_| |_|_____/|___/_____|
        | |
        |_|

Platform Name             : riscv-virtio,qemu
Platform Features         : medeleg
Platform HART Count       : 2
Platform IPI Device       : aclint-mswi
Platform Timer Device     : aclint-mtimer @ 10000000Hz
Platform Console Device   : uart8250
Platform HSM Device       : ---
Platform PMU Device       : ---
Platform Reboot Device    : sifive_test
Platform Shutdown Device  : sifive_test
Platform Suspend Device   : ---
Platform CPPC Device      : ---
Firmware Base             : 0x80000000
Firmware Size             : 332 KB
Firmware RW Offset        : 0x40000
Firmware RW Size          : 76 KB
Firmware Heap Offset      : 0x4a000
Firmware Heap Size        : 36 KB (total), 2 KB (reserved), 9 KB (used), 24 KB (free)
Firmware Scratch Size     : 4096 B (total), 760 B (used), 3336 B (free)
Runtime SBI Version       : 1.0

Domain0 Name              : root
Domain0 Boot HART         : 0
Domain0 HARTs             : 0*,1*
Domain0 Region00          : 0x0000000002000000-0x000000000200ffff M: (I,R,W) S/U: ()
Domain0 Region01          : 0x0000000080040000-0x000000008005ffff M: (R,W) S/U: ()
Domain0 Region02          : 0x0000000080000000-0x000000008003ffff M: (R,X) S/U: ()
Domain0 Region03          : 0x0000000000000000-0xffffffffffffffff M: (R,W,X) S/U: (R,W,X)
Domain0 Next Address      : 0x0000000080200000
Domain0 Next Arg1         : 0x000000009fe00000
Domain0 Next Mode         : S-mode
Domain0 SysReset          : yes
Domain0 SysSuspend        : yes

Boot HART ID              : 0
Boot HART Domain          : root
Boot HART Priv Version    : v1.12
Boot HART Base ISA        : rv64imafdch
Boot HART ISA Extensions  : time,sstc
Boot HART PMP Count       : 16
Boot HART PMP Granularity : 4
Boot HART PMP Address Bits: 54
Boot HART MHPM Count      : 16
Boot HART MIDELEG         : 0x0000000000001666
Boot HART MEDELEG         : 0x0000000000f0b509
[    0.000000] Linux version 5.10.230 (lilin@lilin-ai-server-4090) (riscv64-unknown-linux-musl-gcc (Xuantie-900 linux-5.10.4 musl gcc Toolchain V2.6.1 B-20220906) 10.2.0, GNU ld (GNU Binutils) 2.35) #2 SMP Sun Dec 6 23:37:37 CST 2026
[    0.000000] random: crng init done
[    0.000000] OF: fdt: Ignoring memory range 0x80000000 - 0x80200000
[    0.000000] Machine model: riscv-virtio,qemu
[    0.000000] efi: UEFI not found.
[    0.000000] Initial ramdisk at: 0x(____ptrval____) (774144 bytes)
[    0.000000] Zone ranges:
[    0.000000]   DMA32    [mem 0x0000000080200000-0x000000009fffffff]
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080200000-0x000000009fffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080200000-0x000000009fffffff]
[    0.000000] software IO TLB: mapped [mem 0x000000009b700000-0x000000009f700000] (64MB)
[    0.000000] SBI specification v1.0 detected
[    0.000000] SBI implementation ID=0x1 Version=0x10003
[    0.000000] SBI v0.2 TIME extension detected
[    0.000000] SBI v0.2 IPI extension detected
[    0.000000] SBI v0.2 RFENCE extension detected
[    0.000000] SBI v0.2 HSM extension detected
[    0.000000] riscv: ISA extensions abcdefhilmnoprstuvw
[    0.000000] riscv: ELF capabilities acdfim
[    0.000000] percpu: Embedded 17 pages/cpu s32744 r8192 d28696 u69632
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 128775
[    0.000000] Kernel command line: console=ttyS0 rdinit=/init nokaslr
[    0.000000] Dentry cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] Inode-cache hash table entries: 32768 (order: 6, 262144 bytes, linear)
[    0.000000] Sorting __ex_table...
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] Memory: 429812K/522240K available (7213K kernel code, 3868K rwdata, 4096K rodata, 223K init, 338K bss, 92428K reserved, 0K cma-reserved)
[    0.000000] Virtual kernel memory layout:
[    0.000000]       fixmap : 0xffffffcefee00000 - 0xffffffceff000000   (2048 kB)
[    0.000000]       pci io : 0xffffffceff000000 - 0xffffffcf00000000   (  16 MB)
[    0.000000]      vmemmap : 0xffffffcf00000000 - 0xffffffcfffffffff   (4095 MB)
[    0.000000]      vmalloc : 0xffffffd000000000 - 0xffffffdfffffffff   (65535 MB)
[    0.000000]       lowmem : 0xffffffe000000000 - 0xffffffe01fe00000   ( 510 MB)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
[    0.000000] rcu: Hierarchical RCU implementation.
[    0.000000] rcu:     RCU restricting CPUs from NR_CPUS=8 to nr_cpu_ids=2.
[    0.000000] rcu:     RCU debug extended QS entry/exit.
[    0.000000]  Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 25 jiffies.
[    0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=2
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] riscv-intc: 64 local interrupts mapped
[    0.000000] plic: plic@c000000: mapped 95 interrupts with 2 handlers for 4 contexts.
[    0.000000] riscv_timer_init_dt: Registering clocksource cpuid [0] hartid [0]
[    0.000000] clocksource: riscv_clocksource: mask: 0xffffffffffffffff max_cycles: 0x24e6a1710, max_idle_ns: 440795202120 ns
[    0.000080] sched_clock: 64 bits at 10MHz, resolution 100ns, wraps every 4398046511100ns
[    0.002378] Console: colour dummy device 80x25
[    0.003816] Calibrating delay loop (skipped), value calculated using timer frequency.. 20.00 BogoMIPS (lpj=40000)
[    0.003902] pid_max: default: 32768 minimum: 301
[    0.004550] Mount-cache hash table entries: 1024 (order: 1, 8192 bytes, linear)
[    0.004569] Mountpoint-cache hash table entries: 1024 (order: 1, 8192 bytes, linear)
[    0.019945] rcu: Hierarchical SRCU implementation.
[    0.020853] EFI services will not be available.
[    0.022154] smp: Bringing up secondary CPUs ...
[    0.024660] smp: Brought up 1 node, 2 CPUs
[    0.031591] devtmpfs: initialized
[    0.035426] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.035521] futex hash table entries: 512 (order: 3, 32768 bytes, linear)
[    0.038263] NET: Registered protocol family 16
[    0.061144] vgaarb: loaded
[    0.061759] SCSI subsystem initialized
[    0.062661] usbcore: registered new interface driver usbfs
[    0.063092] usbcore: registered new interface driver hub
[    0.063173] usbcore: registered new device driver usb
[    0.068327] clocksource: Switched to clocksource riscv_clocksource
[    0.077805] NET: Registered protocol family 2
[    0.078640] IP idents hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.080689] tcp_listen_portaddr_hash hash table entries: 256 (order: 1, 10240 bytes, linear)
[    0.080805] TCP established hash table entries: 4096 (order: 3, 32768 bytes, linear)
[    0.080911] TCP bind hash table entries: 4096 (order: 5, 131072 bytes, linear)
[    0.081047] TCP: Hash tables configured (established 4096 bind 4096)
[    0.081572] UDP hash table entries: 256 (order: 2, 24576 bytes, linear)
[    0.081727] UDP-Lite hash table entries: 256 (order: 2, 24576 bytes, linear)
[    0.082337] NET: Registered protocol family 1
[    0.084099] RPC: Registered named UNIX socket transport module.
[    0.084131] RPC: Registered udp transport module.
[    0.084140] RPC: Registered tcp transport module.
[    0.084147] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.084257] PCI: CLS 0 bytes, default 64
[    0.086111] Unpacking initramfs...
[    0.111457] Freeing initrd memory: 752K
[    0.112948] workingset: timestamp_bits=62 max_order=17 bucket_order=0
[    0.119123] NFS: Registering the id_resolver key type
[    0.119633] Key type id_resolver registered
[    0.119657] Key type id_legacy registered
[    0.119859] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[    0.119919] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[    0.120604] 9p: Installing v9fs 9p2000 file system support
[    0.121293] NET: Registered protocol family 38
[    0.121440] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 251)
[    0.121517] io scheduler mq-deadline registered
[    0.121561] io scheduler kyber registered
[    0.125978] pci-host-generic 30000000.pci: host bridge /soc/pci@30000000 ranges:
[    0.126434] pci-host-generic 30000000.pci:       IO 0x0003000000..0x000300ffff -> 0x0000000000
[    0.126710] pci-host-generic 30000000.pci:      MEM 0x0040000000..0x007fffffff -> 0x0040000000
[    0.126743] pci-host-generic 30000000.pci:      MEM 0x0400000000..0x07ffffffff -> 0x0400000000
[    0.127973] pci-host-generic 30000000.pci: ECAM at [mem 0x30000000-0x3fffffff] for [bus 00-ff]
[    0.128481] pci-host-generic 30000000.pci: PCI host bridge to bus 0000:00
[    0.128768] pci_bus 0000:00: root bus resource [bus 00-ff]
[    0.128841] pci_bus 0000:00: root bus resource [io  0x0000-0xffff]
[    0.128850] pci_bus 0000:00: root bus resource [mem 0x40000000-0x7fffffff]
[    0.128857] pci_bus 0000:00: root bus resource [mem 0x400000000-0x7ffffffff]
[    0.129516] pci 0000:00:00.0: [1b36:0008] type 00 class 0x060000
[    0.175697] Serial: 8250/16550 driver, 4 ports, IRQ sharing disabled
[    0.179152] printk: console [ttyS0] disabled
[    0.180032] 10000000.serial: ttyS0 at MMIO 0x10000000 (irq = 2, base_baud = 230400) is a 16550A
[    0.192441] printk: console [ttyS0] enabled
[    0.193462] [drm] radeon kernel modesetting enabled.
[    0.200711] loop: module loaded
[    0.202771] e1000e: Intel(R) PRO/1000 Network Driver
[    0.202869] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    0.203112] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    0.203247] ehci-pci: EHCI PCI platform driver
[    0.203417] ehci-platform: EHCI generic platform driver
[    0.203581] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    0.203724] ohci-pci: OHCI PCI platform driver
[    0.203884] ohci-platform: OHCI generic platform driver
[    0.204495] usbcore: registered new interface driver uas
[    0.204682] usbcore: registered new interface driver usb-storage
[    0.205218] mousedev: PS/2 mouse device common for all mice
[    0.206807] goldfish_rtc 101000.rtc: registered as rtc0
[    0.207370] goldfish_rtc 101000.rtc: setting system clock to 2026-12-06T15:39:23 UTC (1796571563)
[    0.209015] syscon-poweroff poweroff: pm_power_off already claimed 00000000d6e53cff sbi_shutdown
[    0.209224] syscon-poweroff: probe of poweroff failed with error -16
[    0.209826] usbcore: registered new interface driver usbhid
[    0.209930] usbhid: USB HID core driver
[    0.210793] NET: Registered protocol family 10
[    0.214687] Segment Routing with IPv6
[    0.214961] sit: IPv6, IPv4 and MPLS over IPv4 tunneling driver
[    0.216521] NET: Registered protocol family 17
[    0.217276] 9pnet: Installing 9P2000 support
[    0.217512] Key type dns_resolver registered
[    0.217954] debug_vm_pgtable: [debug_vm_pgtable         ]: Validating architecture page table helpers
[    0.220761] clk: Disabling unused clocks
[    0.243590] Freeing unused kernel memory: 220K
[    0.244952] Run /init as init process
==========================================
  Welcome to RISC-V Linux 5.10 on QEMU!
==========================================
```



# TODO
驗証
1. 頁表（PTE）格式不相容（致命原因）：
    * 2020 年 Linux 5.10 發布時，RISC-V 官方的頁表記憶體屬性標準 Svpbmt 還沒定案。
    * 但真實晶片必須區分一段記憶體是「一般可快取 RAM（Cacheable）」還是「周邊暫存器 MMIO（Strong-Order / Uncacheable）」。平頭哥於是自己擴充了一套私有設計，在 pgtable-bits.h 直接把 PTE 的 bits 59–63 寫死成 _PAGE_SEC / _PAGE_SHARE / _PAGE_BUF / _PAGE_CACHE / _PAGE_SO。
    * 在 Milk-V 實體板子上，平頭哥版 OpenSBI 會開啟私有 CSR mxstatus.MAEE=1，讓 C906 硬體認得這五個位元；但 標準 RISC-V Sv39 規格嚴格規定 PTE 的 bits 54–63 必須為 0，QEMU 照標準實作，於是 MMU 一打開就直接丟 Instruction Page Fault (scause = 12)。
2. 私有 Cache 指令寫死：
    * 同理，當時 RISC-V 標準 Cache 管理指令 Zicbom 也還沒定案，所以 Milk-V 核心在 cacheflush.c 直接硬塞了平頭哥私有機碼 .long 0x02b5000b（dcache.cipa a0），標準 RISC-V CPU 執行到也會觸發非法指令例外。