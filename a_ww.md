+ [Windows Terminal - 在 Windows 上免費下載並安裝 | Microsoft Store](https://apps.microsoft.com/detail/9n0dx20hk701?hl=zh-tw&gl=TW)
```
{signal: [
  {name: 'clk', wave: 'n................................'},
  {name: 'dat', wave: '1010.1.0101.010.10.101.01.01.01.0'},

]}
```


```
$ sudo apt install libmpc-dev libgmp-dev libmpfr-dev
```

```
$ cpio -idv < initrd.cpio
```

```
#!/bin/bash

help()
{
    echo "usage: %0 <svd path>"
    exit -1
}

if [ $# != 1 ]; then
    help
fi

svd_path=$1

svd2gui $svd_path \
    -peri HWTRIM -peri UID \
    -peri GPIO -peri AFIO \
    -peri SYSCFG -peri AMISC

```


```
#!/bin/bash

#
#// dir architecture (https://gitlab.com/zbitsemi/rv_link.git)
# nuclei-dlink
# nuclei-dlink_gdbserver
# nuclei-sdk
#

cd nuclei-dlink
make BOARD=gd32vf103v_rvstar clean
make BOARD=gd32vf103v_rvstar -j dasm
```

+ [luizinhosuraty/pciemu: PCIe Device Emulation in QEMU](https://github.com/luizinhosuraty/pciemu/tree/master)
+ [SimpleGUI: 一个面向单色显示屏的开源GUI接口库。](https://gitee.com/Polarix/simplegui)

## OpenOCD

+ Target Event
    - [4.3 Target Event使用: iT 邦幫忙](https://ithelp.ithome.com.tw/m/articles/10193006)
    - `stm32f4x.cfg`
        ```
        $_TARGETNAME configure -event reset-init {
            # Configure PLL to boost clock to HSI x 4 (64 MHz)
            mww 0x40023804 0x08012008   ;# RCC_PLLCFGR 16 Mhz /8 (M) * 128 (N) /4(P)
            mww 0x40023C00 0x00000102   ;# FLASH_ACR = PRFTBE | 2(Latency)
            mmw 0x40023800 0x01000000 0 ;# RCC_CR |= PLLON
            sleep 10                    ;# Wait for PLL to lock
            mmw 0x40023808 0x00001000 0 ;# RCC_CFGR |= RCC_CFGR_PPRE1_DIV2
            mmw 0x40023808 0x00000002 0 ;# RCC_CFGR |= RCC_CFGR_SW_PLL

            # Boost JTAG frequency
            adapter speed 8000
        }

        $_TARGETNAME configure -event reset-start {
            # Reduce speed since CPU speed will slow down to 16MHz with the reset
            adapter speed 2000
        }
        ```

+ [关于openocd的reset\_config配置 - zlyang - 博客园](https://www.cnblogs.com/zl-yang/p/10422676.html)

## RISC-V
+ [RISC-V: 深入淺出從入門到放棄 :: 2022 iThome 鐵人賽](https://ithelp.ithome.com.tw/users/20151385/ironman/5332?page=1)

## SystemC
+ [SystemC: 哈囉，暖個身吧 - iT 邦幫忙::一起幫忙解決難題，拯救 IT 人的一天](https://ithelp.ithome.com.tw/articles/10265558)

## Telnet
+ [seanmiddleditch/libtelnet: Simple RFC-complient TELNET implementation as a C library.](https://github.com/seanmiddleditch/libtelnet/tree/develop)
+ [thekamik/Telnet-Client: Basic Telnet Client for Windows](https://github.com/thekamik/Telnet-Client/tree/main)
+ [OpenOCD/OpenOCD.py at master · screwer/OpenOCD](https://github.com/screwer/OpenOCD/blob/master/OpenOCD.py)
+ [imjustadog/openocd\_gd32e230\_flash: python scripts to flash GD32E230 with on-board GD-link, openocd](https://github.com/imjustadog/openocd_gd32e230_flash/blob/master/openocd_erase_flash.py)

## NFS
+ [QEMU网络配置\_qemu 网络配置-CSDN博客](https://blog.csdn.net/JiMoKuangXiangQu/article/details/129321664?spm=1001.2101.3001.6650.14&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-14-129321664-blog-86426482.235%5Ev43%5Epc_blog_bottom_relevance_base4&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-14-129321664-blog-86426482.235%5Ev43%5Epc_blog_bottom_relevance_base4&utm_relevant_index=25)
+ [qemu arm虚拟机联网\_qemu搭建的虚拟机连不上网-CSDN博客](https://blog.csdn.net/lunhui2016/article/details/123751622)
+ [Ubuntu-20.04 双网卡：qemu桥接+上网配置 - 知乎](https://zhuanlan.zhihu.com/p/433736602)
+ [qemu 对于外部网卡的配置方式qemu 对于外部网卡的配置方式 - 掘金](https://juejin.cn/post/7491899094076866598)
+ [Linux arm 内核选项和busybox选项 加载tun模块 -- 创建/dev/tun 字符设备\_linux .config tun-CSDN博客](https://blog.csdn.net/weixin_42191545/article/details/113184869)
+ [Linux中TUN设备的详细讲解\_linux tun-CSDN博客](https://blog.csdn.net/LONG_Yi_1994/article/details/148154376?spm=1001.2101.3001.6650.2&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7Ebaidujs_baidulandingword%7ECtr-2-148154376-blog-113184869.235%5Ev43%5Epc_blog_bottom_relevance_base4&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7Ebaidujs_baidulandingword%7ECtr-2-148154376-blog-113184869.235%5Ev43%5Epc_blog_bottom_relevance_base4&utm_relevant_index=5)
+ [qemu 配置tftp/nfs\_qenu-CSDN博客](https://blog.csdn.net/gITACHI/article/details/102674126)

--


+ [使用QEMU搭建基于aarch64架构的 U-boot+Linux+NFS开发环境\_专栏\_易百纳技术社区](https://www.ebaina.com/articles/140000016889)
+ [ARM64 Linux Kernel and rootfs(busybox or buildroot) via NFS over QEMU with GDB\_基于aarch64-linux-gnu架构开发的代码示例-CSDN博客](https://blog.csdn.net/zhuwade/article/details/127173739)

+ [07步：挂载NFS根文件系统 - QEMU教程 | 宅学部落](https://www.zhaixue.cc/qemu/qemu-mount_nfs_rootfs.html)
+ [在Ubuntu18.04下安装qemu，搭建u-boot+Linux+NFS学习环境 - 知乎](https://zhuanlan.zhihu.com/p/262274834)
+ [Qemu搭建ARM vexpress开发环境(三)----NFS网络根文件系统\_历史上今天-电子工程世界](https://www.eeworld.com.cn/mcu/hisic488238.html)
+ [Mastering-Embedded-Linux-Programming-Second-Edition/Chapter05/run-qemu-nfsroot.sh at master · PacktPublishing/Mastering-Embedded-Linux-Programming-Second-Edition](https://github.com/PacktPublishing/Mastering-Embedded-Linux-Programming-Second-Edition/blob/master/Chapter05/run-qemu-nfsroot.sh)
+ [qemu模拟vexpress编译linux内核(四)[完结篇] - 知乎](https://zhuanlan.zhihu.com/p/686924703)
+ [Qemu搭建ARM vexpress开发环境(三)----NFS网络根文件系统\_qemu 启动 arm 根文件系统-CSDN博客](https://blog.csdn.net/kunkliu/article/details/129913921)
+ [*【Qemu调试Linux内核，实现nfs挂载】\_qemu nfs-CSDN博客](https://blog.csdn.net/wulaladamowang/article/details/144122698)
+ [使用nfs挂载rootfs](https://github.com/beacer/notes/blob/master/kernel/kernel-qemu-gdb.md#%E4%BD%BF%E7%94%A8nfs%E6%8C%82%E8%BD%BDrootfs)





