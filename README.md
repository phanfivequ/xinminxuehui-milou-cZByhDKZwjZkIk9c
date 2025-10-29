[合集 - 系统(8)](https://github.com)

[1.一文搞懂Ubuntu Server 22.04.2安装及使用2023-07-01](https://github.com/singless233/p/17520190.html)[2.Linux服务器感染病毒，如何处理？10-29](https://github.com/singless233/p/19174262)[3.Linux-按下开机键后，究竟发生了什么10-29](https://github.com/singless233/p/19174264)

4.如何区分应用所在的运行环境：物理机、虚拟机、容器还是 K8s？10-29

[5.如何编译打包OpenSSH 9.4并实现批量升级10-29](https://github.com/singless233/p/19174354)[6.Linux系统的历史记录添加时间和IP信息10-29](https://github.com/singless233/p/19174374)[7.Legacy模式虚拟机，grub文件丢失如何处理10-29](https://github.com/singless233/p/19174378)[8.UEFI模式虚拟机，grub文件丢失如何处理10-29](https://github.com/singless233/p/19174382)

收起

本文主要介绍如何通过一种简单方式来判断应用当前所在的运行环境。

### 1 物理机

物理机和虚拟机因为都是完整的操作系统。因此可以用dmidecode来检查计算机所在的环境。dmidecode是一个可以将DMI table中的内容以人类可读格式导出的工具。DMI (也被称为[SMBIOS](https://zhida.zhihu.com/search?content_id=243158813&content_type=Article&match_order=1&q=SMBIOS&zhida_source=entity):[wgetCloud](https://wgetcloud6.org)) Table中保存的是该表包含系统硬件组件的描述，以及其他有用的信息，例如序列号和BIOS版本。

```
dmidecode -s system-product-name
```

![](https://pic2.zhimg.com/v2-a003b23cf7fdd78eba948e01dcc7e043_1440w.jpg)

### 2 虚拟机

不同的虚拟平台检查出来的结果会有所不同。

[Kvm](https://zhida.zhihu.com/search?content_id=243158813&content_type=Article&match_order=1&q=Kvm&zhida_source=entity)

![](https://pic2.zhimg.com/v2-fa2634cd6e5c7a7b5ae54c68089b81cb_1440w.jpg)

[OpenStack](https://zhida.zhihu.com/search?content_id=243158813&content_type=Article&match_order=1&q=OpenStack&zhida_source=entity)

![](https://pica.zhimg.com/v2-b5e56decded085d59d1ac03755103f76_1440w.jpg)

[Vmware](https://zhida.zhihu.com/search?content_id=243158813&content_type=Article&match_order=1&q=Vmware&zhida_source=entity)

![](https://pic2.zhimg.com/v2-5b1cc58066ebadf95372f370fcc0fc13_1440w.jpg)

### 3. 容器

[Docker](https://zhida.zhihu.com/search?content_id=243158813&content_type=Article&match_order=1&q=Docker&zhida_source=entity)

docker容器通常会在 "/" 目录下有一个dockerenv文件。一些老版本可能是dockerinit文件

![](https://pic3.zhimg.com/v2-9c2ab4ad92ff49b21e0a862787749c0a_1440w.jpg)

或者可以直接通过查看[cgroup](https://zhida.zhihu.com/search?content_id=243158813&content_type=Article&match_order=1&q=cgroup&zhida_source=entity)信息中是否包含docker字样来判断。在容器技术中，cgroup主要用作资源管理和隔离。

![]()

阿里云的容器

![]()

[k8s](https://zhida.zhihu.com/search?content_id=243158813&content_type=Article&match_order=1&q=k8s&zhida_source=entity)

k8s又分两种情况，使用docker为容器底座和使用[containerd](https://zhida.zhihu.com/search?content_id=243158813&content_type=Article&match_order=1&q=containerd&zhida_source=entity)为容器底座。k8s的pod中都带有k8s的环境变量。

所以我们可以通过env来判断是否是运行在k8s环境。

![]()

如果根目录下有docker文件，且env有k8s环境变量说明容器底座使用的是docker。否则是containerd。也可以通过cgroup进一步确认，cgroup信息中会包含有kube和containerd字样。

![]()

关注公众号 singless，获取更多有价值的文章
