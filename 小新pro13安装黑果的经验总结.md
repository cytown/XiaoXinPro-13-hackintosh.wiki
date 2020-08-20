# 一些经验总结

## 先说结论

实现了基本稳定的黑苹果，体验接近白苹果MBP的9成，速度比白果快，但由于内存限制，应该不如最高配的32GMBP13，当然那个价格也超过16k。

问题现存

1. 内置的mic不起作用，但对我来说影响不大，基本上都只用耳机
1. 睡眠问题，模拟hibernatemode 3是可以正常使用的，但25完全不行，测试了很多efi，以及HibernationFixUp也不行，现象是睡眠后重启以后选择进入Mac（并不能自动识别hibernate并恢复，需要手动选择进入Mac），结果没有任何输出，黑屏死机状态，有时会自动重启，但更多是锁死了，只能强制关机，然后再正常启动。加了很多日志，但没有一个有日志文件产生。所以目前这个还无解，希望大家谁成功了说下经验。
1. ~~补充睡眠问题有点严重，设置的mode 3会每小时耗电2%，有点恐怖，正在想办法解决，持续更新(08-02)~~ 更新，最新的正式版0.60by宪武每小时耗电1%左右
1. 配置为AAPL,ig-platform-id=00009B3E ~~偶尔会快闪花屏一下，但~~ 启动系统和休眠回来并不花屏，之前配置0400A53E 启动时大概率花屏，但休眠回来和平常使用不会快闪花屏，如何选择，大家各自选择吧。另外，两种配置外接显示器都会偶尔黑一下屏幕，不是必现，但出现了不会消失，可以更改刷新频率，然后拔插typec基本能解决。 更新， ~~00009B3E在修改了bios以后好像没有快闪花屏了，所以建议使用。~~ 再次更新，00009B3E在休眠恢复以后分辨率会有问题，同时还是会出现快闪花屏，所以我还是改回了0400A53E。
1. 腾讯手游助手无法正常安装，提示说是csr的问题，但看csrutil的输出，是正常disable的状态，也不知道如何解决

## 硬件配置：

* 19款i7小新Pro13，mx250，三星981aSSD
* 更换硬盘 WD SN750，后来换成了Intel 2T 660
* 更换DW1820a，屏蔽了5针脚

## 建议安装顺序

1. 用原来系统的win10或者PE启动，修改bois里面的dvmt和cfglock，修改方法链接在[这里](https://derrors.cn/hackintosh/dvmt-cfglock.html)，但注意里面的**工具是错的**！正确的工具是这个：[工具链接](https://github.com/cytown/XiaoXinPro-13-hackintosh/releases/download/v.0.0.0/h2ouve.zip) [网盘链接](https://pan.baidu.com/s/1x908jVkcG_DykO-GlKmbXg) 提取码: agxp

1. 按照小兵的教程制作u盘，然后用[小兵的链接](https://github.com/daliansky/XiaoXinPro-13-hackintosh/releases/download/v2.1/Pro13_I7_Installer_DW1820A_and_UMIS_12-4-2019_by_.zip)里面解压出来替换制作好的u盘上的EFI

1. 按照教程安装，注意要准备好一个usb的鼠标，因为中间会有没有触摸板的情况。安装到最后一步，复制u盘EFI文件到SSD上时，**注意要使用这个[小兵的文件](https://github.com/daliansky/XiaoXinPro-13-hackintosh/releases/download/v1.8/EFI-CLOVER-PRO13.zip)，而不是u盘上的EFI**。

1. 安装好clover进入系统后，先不要着急登录apple，实际上也登录不上去。这时候可以使用[宪武的OC0803](https://github.com/daliansky/XiaoXinPro-13-hackintosh/releases/download/v2.2.0/EFI-OC06-PRO13-1820A.zip)这个解压出来，替换原来的EFI。 ~~注意如果你使用的是DW1820a网卡的话，因为宪武这个OC配置是没有相关设置的，这里就必须增加DW1820a相关的修改~~ （更新）宪武这个配置是包含了1820A的设置，只需要修改PlatformInfo里面的Generic项目（可以用Hacktools获得）。

1. 如果一切修改正确，可以进入小兵U盘上的PE，然后修改UEFI相关的信息，增加Opencore，指向/EFI/BOOT/BOOTx64.efi。移到第一项，就可以重启测试进入OC有没有问题了。

1. 这里注意声卡，如果你的系统和我一样发现声音输出缺省只从外接耳机中输出，那么要改alcid=11就可以了。

1. 如果要安装双系统，安装步骤如下：

   1. 在mac里面切割分区，增加一个fat分区（或者exfat都行，主要是分出你需要安装windows的大小

   1. 进入u盘上的PE，用pe里面的diskgenie把刚才分出来的分区格式化成ntfs，注意不要弄错分区，然后把win10的安装iso放到这个ntfs上

   1. 加载win10的安装iso，然后开始安装，一切应该就比较顺利了

   1. 安装好win10后（注意网卡驱动使用[dell的驱动](https://pan.baidu.com/s/1B2eh6X42Bw7zo8-lxtmnvA) 提取码: rb55) ，然后去联想官网下载联想的一键驱动

   1. 重启进入PE，然后uefi设置里面恢复原来的Opencore，最后看是否能正常进入mac

   1. 进入mac前，使用uefi shell工具执行下面的命令

      ```
      FS0:
      map > map.txt
      ```

   1. 进入mac后修改efi下的oc/config.plist，增加windows的登录项，Path填写EFI根目录下map.txt里面的第一项，然后后面增加/\EFI\Microsoft\Boot\bootmgfw.efi

   1. 双系统就此完成了


## 更新
* 【8.13】QQ群有人提供方法，说0400A53E可以不会开机花屏，需要修改framebuffer相关设置，[远景论坛原帖](http://bbs.pcbeta.com/viewthread-1866308-1-1.html)。但经过我测试，是会导致开机不断重启，看日志，还是framebuffer相关设置错误，问了下QQ群，据回复说是可能需要测试版bios，我的并不是。如果是测试版bios的朋友可以去试试。
* 【8.20】QQ群的方法又给了一种配置方式，需要配置下pci端口，但是依然开机直接重启，看来实锤了必须要测试版bios。

### 大家有什么需要讨论的，可以到[Issues](https://github.com/cytown/XiaoXinPro-13-hackintosh/issues)中讨论

### 放个短链接： http://suo.im/6etLsl
