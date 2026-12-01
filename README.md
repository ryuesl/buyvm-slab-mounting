# BuyVM Slab 挂载怎么做：存储块多少钱、买错机房为什么挂不上、Linux 与 Windows 开机自动挂载怎么设置（附 2TB 以上分区避坑）

BuyVM 的存储块挂载就三步：在 Stallion 面板把 slab attach 到 VPS，进系统分区格式化，最后写进 `/etc/fstab` 做开机自动挂载。官方计价是每 TB 每月 5 美元，最小 256GB 档 $1.25/月，单块最大 10TB，一台 KVM Slice 最多挂 8 块。

真正容易翻车的是两件事：slab 必须和 VPS 在同一个机房，买错了根本挂不上；格式化那一步选错设备，会把启动盘抹掉。下面从选购讲到 Linux、Windows 两套挂载流程，再单独说 2TB 以上必须用 parted 的原因。

## 先看价格：256GB 起，按 256GB 一档往上加

官方 Block Storage Slabs 页面写得很直接：按 256GB 为一个单位卖，每单位 $1.25/月，1TB 是 $5.00/月，10TB 是 $50.00/月。下面是整理到的在售档位，下单页显示的价格为准。

| 容量 | 月付价格 | 折合每 TB | 适合什么 | 下单 |
| --- | --- | --- | --- | --- |
| 256 GB | $1.25 | $5 | 下载缓存、临时中转、小站备份 | [选 256GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| 512 GB | $2.50 | $5 | 个人网盘、图床原图 | [选 512GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| 1 TB | $5.00 | $5 | 资源站主存储、Goodsync 目标端 | [选 1TB 档](https://my.frantech.ca/aff.php?aff=7343) |
| 2 TB | $10.00 | $5 | 影视库、多站点集中备份 | [选 2TB 档](https://my.frantech.ca/aff.php?aff=7343) |
| 3 TB | $15.00 | $5 | 过了 2TB 线，要做 GPT 分区 | [选 3TB 档](https://my.frantech.ca/aff.php?aff=7343) |
| 10 TB | $50.00 | $5 | 单块上限，大容量归档 | [选 10TB 档](https://my.frantech.ca/aff.php?aff=7343) |

512GB、2TB、3TB 这几档是按 256GB 单位线性折算出来的，官方 FAQ 只点名了 256GB、1TB、10TB 三个价格锚点，计价规则一致，不会出现阶梯折扣。

大多数买来下载、备份、中转的读者，256GB 或 1TB 就够。存储块的单价不随容量下降，1TB 和 10TB 的每 TB 成本都是 $5，选容量的依据应该是你现在有多少数据，而不是“买大点更划算”。如果拿不准，先上 256GB，官方支持后续升级到更大容量，反向降级不行。

计费周期有月付、季付、半年付、年付四档。付款支持 PayPal、信用卡和支付宝，支付宝走加元结算。

👉 [查看 BuyVM Block Storage Slabs 当前档位与价格](https://my.frantech.ca/aff.php?aff=7343)

## 下单前必须确认的三件事

**第一，slab 不能单独买。** 官方 FAQ 明确写了：必须有一个同机房的 KVM Dedicated Server Slice 配合，才能使用 Block Storage Slab。手上没有 BuyVM 的 VPS，买了存储块也没地方挂。

**第二，机房必须一致。** 官方文档的说法是 slab 只能 attach 或重新 attach 到“同一 facility 内”的 KVM Slice。中文教程里反复强调的也是同一句：拉斯维加斯的 VPS 只能配拉斯维加斯的存储块，纽约配纽约，卢森堡配卢森堡。下单时选错机房，面板里根本不会出现可 attach 的目标。

目前能确认提供块存储的是拉斯维加斯、纽约、卢森堡三个机房。买之前先登进 Stallion，看 Storage Volumes 里能不能正常下单，比看任何教程都准。

**第三，数量与容量上限。** 单块 slab 最大 10TB，一台 KVM Slice 最多同时挂 8 块。8 × 10TB 就是 80TB，实际用不到这个量级的话不用考虑。

## Linux 挂载：官方推荐的 8 步

官方 wiki 在这一节开头放了一句全大写的警告，值得原样抄在这里：

> WARNING, please make sure you follow this guide correctly or you risk wiping your boot drive.
>
> （操作不当有抹掉启动盘的风险。）

系统盘在 KVM 里通常是 `vda`，slab 是 `sda`，但不同镜像下顺序可能不同，所以每一步都要靠设备特征确认，不能靠猜。

**Step 1｜在面板 attach。** 登录 [Stallion](https://my.frantech.ca/aff.php?aff=7343)，进 `Storage Volumes`，找到刚买的存储块，点右侧齿轮，选 `Attach to Virtual Server`，选中目标 VPS。

**Step 2｜确认设备路径。**

bash
sudo lsblk -o name,vendor,model,size


官方示例输出长这样：


NAME   VENDOR   MODEL             SIZE
sda    BUYVM    SLAB                250G
sr0    QEMU     QEMU DVD-ROM     1024M
vda    0x1af4                      10G
├─vda1                            9.5G
└─vda2                            512M


认两个标识：`VENDOR` 是 `BUYVM`，`MODEL` 是 `SLAB`。符合这两个条件的设备就是存储块，示例里是 `/dev/sda`。256GB 的盘显示 250G，是 1000 进制和 1024 进制的换算差异，不是少给了容量。

**Step 3｜建 GPT 分区表并分区。**

bash
parted /dev/sda mklabel gpt
parted /dev/sda mkpart primary 0% 100%


`0% 100%` 表示用满整块容量。有些系统默认没装 parted，用包管理器装一下即可（Debian/Ubuntu 是 `apt install parted`，CentOS 是 `yum install parted`）。

**Step 4｜再确认一次分区出现。**

bash
sudo lsblk -o name,vendor,model,size


这时 `sda` 下面应该多出一个 `sda1`。

**Step 5｜格式化。**

bash
mkfs.ext4 /dev/sda1


注意对象是分区 `sda1`，不是整盘 `sda`。盘越大耗时越长，几秒到几十秒都正常。

**Step 6｜取 UUID 并写 fstab。**

bash
blkid


输出里找到类似这一行：


/dev/sda1: UUID="1cb43a43-105c-46f1-9d7f-1c736c10ffdf" TYPE="ext4"


然后编辑 `/etc/fstab`，在末尾加：


UUID=1cb43a43-105c-46f1-9d7f-1c736c10ffdf /mnt/slab ext4 defaults 0 0


挂载点可以换成你喜欢的路径，改后面那一项就行。

**Step 7｜创建挂载点。**

bash
mkdir /mnt/slab/


**Step 8｜挂载并验证。**

bash
mount -a
df -h


官方示例的输出是：


/dev/sda1       251G  81M   250G   1% /mnt/slab


能看到这一行就成功了。

## 另一种写法：直接格式化整盘，用 by-id 挂载

中文圈更常见的是另一套流程，不建分区，直接格式化整块盘，用 `/dev/disk/by-id/` 下的固定名字挂载。

bash
ls /dev/disk/by-id/


输出里会出现 `scsi-0BUYVM_SLAB_VOLUME-7788` 这样的名字，结尾的数字是这块存储盘的序列号，换成你自己的。

bash
mkfs.ext4 -F /dev/disk/by-id/scsi-0BUYVM_SLAB_VOLUME-7788
mkdir -p /data/slab
mount -o discard,defaults /dev/disk/by-id/scsi-0BUYVM_SLAB_VOLUME-7788 /data/slab
df -h


fstab 里写：


/dev/disk/by-id/scsi-0BUYVM_SLAB_VOLUME-7788 /data/slab ext4 defaults,nofail,discard 0 0


两种做法都能用，区别在管理习惯。官方流程先建分区再格式化，后续要重新划分、要扩容、要看分区表都方便；整盘格式化的好处是设备名唯一，即使以后系统里增减了其他磁盘，`/dev/sda` 变成 `/dev/sdb` 也不影响挂载。注重稳妥就选 by-id 写法，注重规范就按官方 8 步来，不要两种混着用。

`discard` 是第三方教程里的挂载选项，官方示例没有加。想加可以加，不必把它当成性能承诺。`nofail` 的作用是挂载失败时不阻塞开机流程，对远程 VPS 有意义：fstab 写错导致系统起不来，只能进救援模式改文件。

👉 [按官方流程给自己的 VPS 加一块存储盘](https://my.frantech.ca/aff.php?aff=7343)

## 超过 2TB 必须换 parted，这里有个常见错误

`fdisk` 默认创建 MBR 分区表，单块盘最大只能寻址 2TB。买 3TB、10TB 档的时候，用它分出来的分区覆盖不了整块盘。

正确做法是先用 GPT，再用 parted 把分区扩到实际容量。以 3TB 为例，parted 的 `print` 会显示这块盘最大 3299GB：

bash
parted /dev/sda
print
mklabel gpt
mkpart primary 0GB 3299GB
quit


然后照常格式化分区：

bash
mkfs.ext4 /dev/sda1


网上流传的一份英文教程在这一步写的是 `mkfs /dev/sda`，格式化对象变成了整盘，和前面用 parted 建分区的逻辑对不上。照着敲会把刚建好的分区表覆盖掉。看到这条命令请跳过，格式化分区本身永远是对 `sda1` 操作。

2TB 及以下的盘用官方那套 `parted mklabel gpt` + `mkpart primary 0% 100%` 就通吃，不用纠结 fdisk 和 parted 的分工。

## 开机自动挂载与几个常见坑

**fstab 里别写 `/dev/sda1`。** 设备名会随系统识别顺序变化，重启后可能变成 `sdb1`，fstab 找不到设备就挂不上。UUID 或 `by-id` 路径是绑定到文件系统和设备序列号上的，不会漂。

**改完 fstab 一定要 `mount -a`。** 这条命令会把 fstab 里所有没挂载的条目挂一遍，报错会直接打在屏幕上。确认没报错再 `reboot`，重启后 `df -h` 复查一次。

**attach 了不等于分好区了。** 后台挂上之后，系统里只是多了一块没有文件系统的裸盘，`df -h` 看不到它是正常的，`lsblk` 才看得到。分区和格式化必须在系统里做完。

**别把 `vda` 当 slab。** `lsblk` 里 `vda` 是系统盘，`BUYVM`/`SLAB` 才是存储块。格式化前多看一眼 VENDOR 和 MODEL 两列，能省掉一次重装。

**买错机房是最难救的一种。** slab 只能在同一 facility 内 attach 和迁移，跨机房买错就是挂不上，只能联系客服处理。下单时把 VPS 所在机房和存储块机房对一遍。

## Windows 挂载步骤

官方文档说这套流程适用于 Windows Server 2012 R2、2016、2019。前提同样是先在 Stallion 上 attach。

1. 开始菜单搜索 `Disk Management` 并打开。
2. 会弹出 `Initialize Disk` 窗口，存储块显示为 `Disk 1`，选中后点 OK。
3. 磁盘出现在磁盘管理列表里，找到那块未分配空间。
4. 右键，选 `New Simple Volume`。
5. 向导里分配盘符，或挂载到空文件夹。
6. 文件系统选 NTFS，勾选快速格式化，卷标随意填，一路 Next。
7. 完成后在文件资源管理器里就能看到这块盘。

Windows 下不需要手动分区，系统会自己写分区表。同样要注意别选错磁盘，`Disk 0` 一般是系统盘。

## 性能预期：机械盘加缓存，不是全闪存

官方对硬件口径写得很明确：企业级 7200RPM 机械硬盘，配 NVMe 读写缓存，节点之间走 40Gbit+ 的 InfiniBand RDMA 存储网络，官方称能提供“接近本地存储”的性能。

这句话要正确理解。缓存扛的是热点读写，落到冷数据上仍然是机械盘的随机 IO。拿来存下载资源、做站点备份、跑媒体分发、当中转盘都没问题；跑高 IOPS 的数据库、放大量小文件频繁读写，就不合适了，那种场景该用 VPS 自带的 NVMe 系统盘。

带宽上还有一条现实约束：BuyVM 的 VPS 是共享 1Gbps 端口、不限流量，但长期跑满会被限速。拿存储块做大流量下载站的话，自己控制一下峰值，比被商家处理更省事。

## 几个高频问题

**挂载完 `df -h` 看不到盘？**
按顺序查三处：Stallion 里 slab 是否真的 attach 到了这台 VPS；`lsblk` 里有没有 `BUYVM`/`SLAB` 设备；有没有对它做过分区和 `mkfs`。三步缺一步，`df` 都不会显示。

**重启后掉盘？**
先看 `/etc/fstab` 那一行有没有拼错 UUID 或挂载点，再手动跑 `mount -a` 看报什么错。挂载点目录被删掉也会导致挂载失败，`mkdir` 一下再挂。

**单块能有多大，能挂几块？**
单块最大 10TB，一台 KVM Slice 最多 8 块。这个上限写在官方 FAQ 里，不是第三方推测。

**以后能换到另一台 VPS 上吗？**
可以在同一机房内的 KVM Slice 之间迁移，Stallion 面板里有对应操作，官方说迁移是热迁移，不需要关机或重启。

**能降级容量吗？**
不能。官方 FAQ 写的是只支持升级到最大 10TB，降级需要重新下单买一块小的，数据自己搬。

**能不能只买存储块不用 VPS？**
不行，必须有同机房的 KVM Slice。

## 怎么选：按你手上的数据量倒推

只做下载缓存、临时中转、小站备份，256GB 档 $1.25/月就够，用满了再升级。
要存 1TB 以上的资源、做多站点集中备份，直接从 1TB（$5/月）或 2TB（$10/月）起步，省掉后面搬数据的麻烦。
打算上 3TB 以上，先确认自己会用 `parted` 建 GPT 分区，或者照着上面的步骤走一遍，别用 fdisk 硬分。
下单前的最后两件事：确认 VPS 在拉斯维加斯、纽约还是卢森堡，存储块选同一个机房；确认账号里已经有一台 KVM Slice。

👉 [去 BuyVM 挑一块和你的 VPS 同机房的存储块](https://my.frantech.ca/aff.php?aff=7343)
