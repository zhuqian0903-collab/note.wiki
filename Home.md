

main:
--
1.连板子 new session ，选择serial选择com27 115200
2、vo和audio的使用方法
VO:
sample_ 显示所有sample
sample_vo   显示sample_vo的使用方法
sample_vo -p   (针对新版本只有-p功能)
sample_vo -p 0   执行0号case
lsmod 显示所有mod
cd soc 进入soc文件
ls   可在soc文件中查看所有ko文件
insmod ax_vo.ko
lsmod
sample_vo -p 0   执行用例
soc/scripts/nfs_load.sh   加载nfs.ko文件
ifconfig查看版本信息
mount -t nfs -o   nolock 10.126.12.203:/data/user_home/t-zhuqian /mnt/   连接到203zhuqian服务器中
vi test 编辑test文件
chmod 700 test   给test文件上锁（只能自己看写）
cat   /proc/ax_proc/mem_cmm_info 查看sdk信息
watch -n 1 cat   /proc/ax_proc/mem_cmm_info 每隔1s刷新info信息，以便实时监测帧率信息
查询display信息 cat /proc/ax_proc/vo/display_status 查看display信息 主要查看status中（ InFrmcnt OutGrmCnt ）
3、linux基础命令
ifconfig，cd，rm，tar   -zxvf，mkdir，mount，insmod
vi vo.inv   编辑vo.inv文件
I 开始编辑 esc退出编辑模式   wq保存退出，q!强制退出不保存
ifconfig   查看服务器ip信息之类
rm 删除某文件
tar -zxvf   解压tar、gz格式压缩包
mkdir创建新文件夹
mount 挂载
其他：
问题单下一定要备注清楚关闭原因！
Relesase note   是修改记录！
display_status:
display_info中，outinfo应该是display型号（DPI     、BT、SRGB），需要关注是否正确 | display_info中，outinfo应该是display型号（DPI     、BT、SRGB），需要关注是否正确
display_info中，outinfo应该是display型号（DPI     、BT、SRGB），需要关注是否正确
 
status状态（在init之前是uninit，init之后是init，enable时时start，disable之后是stop）
测试bt接口屏幕的color bar   sample如下：
bt11120板子   1120芯片是-t 3 （p：18，i：19），601芯片是 -t 1 （p：10；i：11），656芯片是 -t 1（p：15；i：16）
1、insmod   soc/ko/ax_vo.ko
2 ifconfig
3.   ./gsv2011_601_1120_P -i 2 -t 3 -r 0 （bt1120执行逐行输出文件（./gsv2011i -i 2 -t 3 -r 0 执行隔行输出文件）
./gsv2011_601_1120_P   -i 2 -t 1 -r 0 （601 用 -i 2 -t 1 -r 0）
./gsv2011_656_P -i 2 -t 2 -r 0 (656用-i 2 -t 2 -r 0)
sample_vo -p 19
sample_vo -p 18
测试VO Function：
(三个文件：MOUNT_INFO，sh_mount.sh   , usage)
vi MOUNT_INFO   编辑挂载信息
10.126.12.203:/data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin/
( remote path:
10.126.12.203:/data/user_home/wangzhenlei/workspace/axspider_testcase/l_AX615_SDK_V0.17.0/msp/out/arm_glibc/AxSpider/bin
10.126.12.203:/data/nfs/resource
local path:
/mnt/workspace
/media
chmod 777   sh_mount.sh 把sh权限放给所有人
/soc/scripts/nfs_load.sh   加载nfs ko
./sh_mount.sh   执行mount文件，挂载完成
cd /mnt/workspace/
ls 能看到所有function
./vo_function     --gtest_list_tests 能看到所有vo的测试case | ./vo_function     --gtest_list_tests 能看到所有vo的测试case
./vo_function     --gtest_list_tests 能看到所有vo的测试case
./vo_function   BT1120P_Che 执行1120芯片相关case
 
升级之后初始化加载信息：
1、记得先在根目录下放文件
gsv2011p
gsv2011i
MOUNT_INFO
sh_mount
usage
2、在/etc/init.d/S01syslogd   文件中编辑加上
cd /etc/init.d
ls
vi S01syslogd
3、在return之前加上mount信息如下
#   ------------------------mount----------------------
timeout 20s sh -c   '
while ! ip a show   eth0 \| grep -q "inet"; do
sleep 1
echo "eth0   has not been assigned IP address"
done
'
/soc/scripts/nfs_load.sh
sh /sh_mount.sh
insmod   /soc/ko/ax_vo.ko
#   ----------------------------------------------------
4.MOUNT_INFO   挂载信息记得修改路径里的版本信息
/data/user_home/t-zhuqian/sdk//AX615_SDK_V0.18.0_20251107163405_NO1040/msp/out/arm_glibc/AxSpider/bin/
( remote path:：
10.126.12.203:/data/user_home/wangzhenlei/workspace/axspider_testcase/l_AX615_SDK_V0.17.0/msp/out/arm_glibc/AxSpider/bin
10.126.12.203:/data/nfs/resource
local path:
/mnt/workspace
/media
5. 把sh_mount.sh   、gsv2011p 、gsv2011p 的权限放给所有人
chmod 777   sh_mount.sh
chmod 777 gsv2011p
chmod 777 gsv2011i
查看vo的优先级：
ps -T \| grep 'vo'
14903 root 0:00   sample_vo -p 18
14904 root 0:00   {AX_Log} sample_vo -p 18
14905 root 0:00   {vo0-event-threa} sample_vo -p 18
14906 root 0:00   sample_vo -p 18
15341 root 0:00   grep vo
chrt -p 14905
pid 14905's   current scheduling policy: SCHED_FIFO
pid 14905's   current scheduling priority: 99
测试logo：
1、需要修改文件：AX615_emmc_defconfig
Z:\AX615_SDK_V0.17.0_20251030201352_NO994\boot\uboot\u-boot-2020.04\configs
搜索DPI，将上方BT修改为   CONFIG_DISPLAY_AXERA_DPI=y
2、烧入AXPL的时候，在Setting页面将LOGO的路径进行修改，选择图片所在路径
送帧状态有：阻塞，非阻塞，超时
测试送帧为阻塞状态时是否有报错信息，或者是否有等待
拉开发的代码：
ln -s   /data/user_home/wangzhenlei/workspace/developer/ my_developer 创建软连接
/data/user_home/wangzhenlei/workspace/developer/
测试阻塞状态
my_developer/kernel/osdrv/private_drv/vo   vo模块核心代码位置
在private_drv目录下make   p=AX615_emmc vo -j128
修改：
1、修改private_drv/vo/src/ax_vo_pool.c的vo_push_to_infifo，让其返回值一直为AX_ERR_VO_QUEUE_FULL
if (!bReady) { AX_VO_DEBUG("VO, input fifo is not   ready\n"); return AX_ERR_VO_QUEUE_FULL; }
2、在private_drv/vo/src/ax_vo_core.c中的send_frame函数中的else   if (timeout < 0)后加入调试信息AX_VO_ERR("nRet:%x", ret);
} else if (timeout < 0) { AX_VO_ERR("nRet:%x",   ret);
3.   在private_drv目录下make p=AX615_emmc vo -j128 or make p=AX615_nand vo -j128
4.新生成的ko文件在如下路径，可以拉到根目录下，rm掉原来soc/ko文件夹中的ax.ko，重新insmod根目录下ax.ko
cd   /data/user_home/wangzhenlei/workspace/developer/build/out/AX615_nand_uclibc/objs/kernel/osdrv/private_drv/vo/
rmmod   /soc/ko/ax_vo.ko
insmod ax_vo.ko
5.测试的时候因为异常用ctrl+c无法关闭进程，需要捕获vo进程再用kill强行关闭
ps -T \|grep vo   捕获vo进程
kill -9 xxx   xxx为vo的进程号
疑问：
1、当有输入帧信息时，但是FrmSize为0，这是合理的吗？
2、当Fbc（输入帧压缩模式）为none（非压缩）时，但是Level（有损压缩等级）为1，这是合理的吗？ | 2、当Fbc（输入帧压缩模式）为none（非压缩）时，但是Level（有损压缩等级）为1，这是合理的吗？
2、当Fbc（输入帧压缩模式）为none（非压缩）时，但是Level（有损压缩等级）为1，这是合理的吗？
自动改烧录配置文件：
bash make_axp.sh
 
测试log等级
cd /proc/ax_proc
cat logctl
echo klog 3 7 >   /proc/ax_proc/logctl
更改log等级后，运行sample_vo   -p 0
去syslog中查看打印信息，log文件目录:   /opt/data/AXSyslog/
/data/user_home/t-zhuqian/push/AX615_SDK_V0.19.0_20251114153125_NO1080/AxSpider
/data/user_home/t-zhuqian/push/AX615_SDK_V0.19.0_20251114153125_NO1080/AxSpider/ut/vo/
/data/user_home/t-zhuqian/push/AX615_SDK_V0.19.0_20251114153125_NO1080/msp/out/arm_glibc/AxSpider/bin/
/data/user_home/t-zhuqian/push/AX615_SDK_V0.19.0_20251114153125_NO1080/msp/out/arm_glibc/AxSpider/bin/
/data/user_home/t-zhuqian/workspace/AX615_SDK_V0.19.0_20251114153125_NO1080/msp/out/arm_glibc/AxSpider/bin/
测试RGB需要修改https://wiki.aixin-chip.com/pages/viewpage.action?pageId=220479760
&spi1 { status = "okay"; spidev_user@0 {   status = "okay"; compatible = "axera,spidev"; reg =   <0>; spi-max-frequency = <26000000>; }; };
查看203使用情况：watch -n 1 'ps -eo user,pid,%mem,%cpu,args --sort=-%cpu \| head   -50'
TEST_F(AudioTest, AOPauseAndDisableDev) { std::thread thMain   = {}; AOStart(AX_TRUE, AX_FALSE, 0.3); AO_PLAY_INFO_T stAoPlayInfo;   stAoPlayInfo.nLoopNum = -1; thMain = std::thread(&AudioTest::AOPlay,   this, std::ref(stAoPlayInfo)); sleep(3); EXPECT_EQ(AX_SUCCESS,   AX_AO_PauseRecvFrame(m_nAoCard, m_nAoDev)); sleep(3); EXPECT_EQ(AX_SUCCESS,   AX_AO_ResumeRecvFrame(m_nAoCard, m_nAoDev)); sleep(1); EXPECT_EQ(AX_SUCCESS,   AX_AO_PauseRecvFrame(m_nAoCard, m_nAoDev)); // EXPECT_EQ(AX_SUCCESS,   AX_AO_DisableDev(m_nAoCard, m_nAoDev)); // EXPECT_EQ(AX_SUCCESS,   AX_AO_EnableDev(m_nAoCard, m_nAoDev)); sleep(5); m_bExitFlag = AX_TRUE;   AudioThreadJoin(&thMain); AOStop(AX_TRUE); }



</body>

</html>
main:
1.连板子 new session ，选择serial选择com27 115200
2、vo和audio的使用方法
VO:
sample_ 显示所有sample
sample_vo 显示sample_vo的使用方法
sample_vo -p (针对新版本只有-p功能)
sample_vo -p 0 执行0号case
lsmod 显示所有mod
cd soc 进入soc文件
ls 可在soc文件中查看所有ko文件
insmod ax_vo.ko
lsmod
sample_vo -p 0 执行用例
soc/scripts/nfs_load.sh 加载nfs.ko文件
ifconfig查看版本信息
mount -t nfs -o nolock 10.126.12.203:/data/user_home/t-zhuqian /mnt/ 连接到203zhuqian服务器中
vi test 编辑test文件
chmod 700 test 给test文件上锁（只能自己看写）
cat /proc/ax_proc/mem_cmm_info 查看sdk信息
watch -n 1 cat /proc/ax_proc/mem_cmm_info 每隔1s刷新info信息，以便实时监测帧率信息
查询display信息 cat /proc/ax_proc/vo/display_status 查看display信息 主要查看status中（ InFrmcnt OutGrmCnt ）
3、linux基础命令
ifconfig，cd，rm，tar -zxvf，mkdir，mount，insmod
vi vo.inv 编辑vo.inv文件
I 开始编辑 esc退出编辑模式 wq保存退出，q!强制退出不保存
ifconfig 查看服务器ip信息之类
rm 删除某文件
tar -zxvf 解压tar、gz格式压缩包
mkdir创建新文件夹
mount 挂载
其他：
问题单下一定要备注清楚关闭原因！
Relesase note 是修改记录！
display_status:
display_info中，outinfo应该是display型号（DPI 、BT、SRGB），需要关注是否正确

status状态（在init之前是uninit，init之后是init，enable时时start，disable之后是stop）
测试bt接口屏幕的color bar sample如下：
bt11120板子 1120芯片是-t 3 （p：18，i：19），601芯片是 -t 1 （p：10；i：11），656芯片是 -t 1（p：15；i：16）
1、insmod soc/ko/ax_vo.ko
2 ifconfig
3. ./gsv2011_601_1120_P -i 2 -t 3 -r 0 （bt1120执行逐行输出文件（./gsv2011i -i 2 -t 3 -r 0 执行隔行输出文件）
./gsv2011_601_1120_P -i 2 -t 1 -r 0 （601 用 -i 2 -t 1 -r 0）
./gsv2011_656_P -i 2 -t 2 -r 0 (656用-i 2 -t 2 -r 0)
sample_vo -p 19
sample_vo -p 18
测试VO Function：
(三个文件：MOUNT_INFO，sh_mount.sh , usage)
vi MOUNT_INFO 编辑挂载信息
10.126.12.203:/data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin/
( remote path:
10.126.12.203:/data/user_home/wangzhenlei/workspace/axspider_testcase/l_AX615_SDK_V0.17.0/msp/out/arm_glibc/AxSpider/bin
10.126.12.203:/data/nfs/resource
local path:
/mnt/workspace
/media
chmod 777 sh_mount.sh 把sh权限放给所有人
/soc/scripts/nfs_load.sh 加载nfs ko
./sh_mount.sh 执行mount文件，挂载完成
cd /mnt/workspace/
ls 能看到所有function
./vo_function --gtest_list_tests 能看到所有vo的测试case
./vo_function BT1120P_Che 执行1120芯片相关case

升级之后初始化加载信息：
1、记得先在根目录下放文件
gsv2011p
gsv2011i
MOUNT_INFO
sh_mount
usage
2、在/etc/init.d/S01syslogd 文件中编辑加上
cd /etc/init.d
ls
vi S01syslogd
3、在return之前加上mount信息如下
# ------------------------mount----------------------
timeout 20s sh -c '
while ! ip a show eth0 | grep -q "inet"; do
sleep 1
echo "eth0 has not been assigned IP address"
done
'
/soc/scripts/nfs_load.sh
sh /sh_mount.sh
insmod /soc/ko/ax_vo.ko
# ----------------------------------------------------
4.MOUNT_INFO 挂载信息记得修改路径里的版本信息
/data/user_home/t-zhuqian/sdk//AX615_SDK_V0.18.0_20251107163405_NO1040/msp/out/arm_glibc/AxSpider/bin/
( remote path:：
10.126.12.203:/data/user_home/wangzhenlei/workspace/axspider_testcase/l_AX615_SDK_V0.17.0/msp/out/arm_glibc/AxSpider/bin
10.126.12.203:/data/nfs/resource
local path:
/mnt/workspace
/media
5. 把sh_mount.sh 、gsv2011p 、gsv2011p 的权限放给所有人
chmod 777 sh_mount.sh
chmod 777 gsv2011p
chmod 777 gsv2011i
查看vo的优先级：
ps -T | grep 'vo'
14903 root 0:00 sample_vo -p 18
14904 root 0:00 {AX_Log} sample_vo -p 18
14905 root 0:00 {vo0-event-threa} sample_vo -p 18
14906 root 0:00 sample_vo -p 18
15341 root 0:00 grep vo
chrt -p 14905
pid 14905's current scheduling policy: SCHED_FIFO
pid 14905's current scheduling priority: 99
测试logo：
1、需要修改文件：AX615_emmc_defconfig
Z:\AX615_SDK_V0.17.0_20251030201352_NO994\boot\uboot\u-boot-2020.04\configs
搜索DPI，将上方BT修改为 CONFIG_DISPLAY_AXERA_DPI=y
2、烧入AXPL的时候，在Setting页面将LOGO的路径进行修改，选择图片所在路径
送帧状态有：阻塞，非阻塞，超时
测试送帧为阻塞状态时是否有报错信息，或者是否有等待
拉开发的代码：
ln -s /data/user_home/wangzhenlei/workspace/developer/ my_developer 创建软连接
/data/user_home/wangzhenlei/workspace/developer/
测试阻塞状态
my_developer/kernel/osdrv/private_drv/vo vo模块核心代码位置
在private_drv目录下make p=AX615_emmc vo -j128
修改：
1、修改private_drv/vo/src/ax_vo_pool.c的vo_push_to_infifo，让其返回值一直为AX_ERR_VO_QUEUE_FULL
if (!bReady) { AX_VO_DEBUG("VO, input fifo is not ready\n"); return AX_ERR_VO_QUEUE_FULL; }
2、在private_drv/vo/src/ax_vo_core.c中的send_frame函数中的else if (timeout < 0)后加入调试信息AX_VO_ERR("nRet:%x", ret);
} else if (timeout < 0) { AX_VO_ERR("nRet:%x", ret);
3. 在private_drv目录下make p=AX615_emmc vo -j128 or make p=AX615_nand vo -j128
4.新生成的ko文件在如下路径，可以拉到根目录下，rm掉原来soc/ko文件夹中的ax.ko，重新insmod根目录下ax.ko
cd /data/user_home/wangzhenlei/workspace/developer/build/out/AX615_nand_uclibc/objs/kernel/osdrv/private_drv/vo/
rmmod /soc/ko/ax_vo.ko
insmod ax_vo.ko
5.测试的时候因为异常用ctrl+c无法关闭进程，需要捕获vo进程再用kill强行关闭
ps -T |grep vo 捕获vo进程
kill -9 xxx xxx为vo的进程号
疑问：
1、当有输入帧信息时，但是FrmSize为0，这是合理的吗？
2、当Fbc（输入帧压缩模式）为none（非压缩）时，但是Level（有损压缩等级）为1，这是合理的吗？
自动改烧录配置文件：
bash make_axp.sh

测试log等级
cd /proc/ax_proc
cat logctl
echo klog 3 7 > /proc/ax_proc/logctl
更改log等级后，运行sample_vo -p 0
去syslog中查看打印信息，log文件目录: /opt/data/AXSyslog/
/data/user_home/t-zhuqian/push/AX615_SDK_V0.19.0_20251114153125_NO1080/AxSpider
/data/user_home/t-zhuqian/push/AX615_SDK_V0.19.0_20251114153125_NO1080/AxSpider/ut/vo/
/data/user_home/t-zhuqian/push/AX615_SDK_V0.19.0_20251114153125_NO1080/msp/out/arm_glibc/AxSpider/bin/
/data/user_home/t-zhuqian/push/AX615_SDK_V0.19.0_20251114153125_NO1080/msp/out/arm_glibc/AxSpider/bin/
/data/user_home/t-zhuqian/workspace/AX615_SDK_V0.19.0_20251114153125_NO1080/msp/out/arm_glibc/AxSpider/bin/
[测试RGB需要修改https://wiki.aixin-chip.com/pages/viewpage.action?pageId=220479760](https://wiki.aixin-chip.com/pages/viewpage.action?pageId=220479760)
&spi1 { status = "okay"; spidev_user@0 { status = "okay"; compatible = "axera,spidev"; reg = <0>; spi-max-frequency = <26000000>; }; };
查看203使用情况：watch -n 1 'ps -eo user,pid,%mem,%cpu,args --sort=-%cpu | head -50'





执行用例：
--
1.cat   /proc/ax_proc/version 查看版本信息
ifconfig 查看网段服务器信息
2.新建telnet 连接ip   new session -telnet- host填写上面查看的ip user name root 进入后密码123456
3.   去网段服务器中查看proc/vo/display_status
ls
cat   /proc/ax_proc/vo/display_status
4.insmod   /soc/ko/ax_ 查看所有ko文件
insmode   /soc/ko/ax_vo.ko 加载vo.ko文件
sample_vo -p 0   开始测试sample
目前要加载的资源：
insmod   /soc/ko/ax_vo.ko
/soc/scripts/nfs_load.sh
sh /sh_mount.sh 注意挂载信息得先拉到路径下
下载新版本：
1.wget   --no-check-certificate --http-user=t-zhuqian --http-password=Abcd.1234   --auth-no-challenge https://jenkins.aixin-chip.com/job/AX615/job/Dailybuild_ax615_trunk/994/artifact/build/out/AX615_SDK_V0.17.0_20251030201352_NO994.tgz
或者直接到网页中找到V0.17.tgz（倒数第二个）直接下载 | 或者直接到网页中找到V0.17.tgz（倒数第二个）直接下载
或者直接到网页中找到V0.17.tgz（倒数第二个）直接下载
 
2.tar -zxvf   AX615_SDK_V0.17.0_20251030201352_NO994.tgz
3.cd   AX615_SDK_V0.17.0_20251030201352_NO994
4.unpack_20l
烧录使用：glibc和ulibc都可，最好用glibc：
AX615_nand_mis20s1_os04d10_sc438hai_sc533hai_sc465sl_V0.17.0_20251030201352_NO994_glibc_sdk.axp
5.按照SOP修改pin角   (https://wiki.aixin-chip.com/pages/viewpage.action?pageId=220479760)
5.1     修改build\tools\pinmux\AX615Q_pinmux.xlsm(615Q板的配置)，按下面方法配置pinmux为vo输出 | 5.1     修改build\tools\pinmux\AX615Q_pinmux.xlsm(615Q板的配置)，按下面方法配置pinmux为vo输出
5.1     修改build\tools\pinmux\AX615Q_pinmux.xlsm(615Q板的配置)，按下面方法配置pinmux为vo输出
 
修改完成后点击Export，同一个路径下会生成以下头文件：AX615Q_pinmux.h   ，把34-57行复制到以下路径的头文件中
5.2   export后把配置合入projects/AX615_nand/pinmux/AX615Q_pinmux.h (nand板)
or   projects/AX615_emmc/pinmux/AX615Q_pinmux.h （emmc板）
6.再去Z:\AX615_SDK_V0.17.0_20251030201352_NO994\kernel\linux\linux-4.19.125\arch\arm\boot\dts\axera\AX615_nand.dts   （nand板）文件中修改I2C2节点
Z:\AX615_SDK_V0.17.0_20251030201352_NO994\kernel\linux\linux-4.19.125\arch\arm\boot\dts\axera\AX615_emmc.dts   （emmc板）
&i2c2 {
status = "okay";
};
-
7.再去203中到sdk/AX615/buid     目录下make axp文件 | 7.再去203中到sdk/AX615/buid     目录下make axp文件
7.再去203中到sdk/AX615/buid     目录下make axp文件
 
make p=AX615_nand all install axp LIBC=glibc   -j128 （nand板）
or
make p=AX615_emmc all install axp LIBC=glibc   -j128 （emmc板）
8.   AXPL烧录，按download键时同时关闭打开电源等待烧录新版本
使用Emma时，板子上pin角   2，3 on
使用nand时，板子上pin角1，3     on | 使用nand时，板子上pin角1，3     on
使用nand时，板子上pin角1，3     on
 
9.cat   /proc/ax_proc/version 查看是否烧入ok
编译makefile文件
AxSpider：
1、先从git中clone代码下来到本地
在203中   ~/sdk/0.17_no994/ 路径下 ，记得AxSpider要放在版本路径下
git clone git@git-ext.axera-tech.com:axera_test/AxSpider.git   （从https://git-ext.axera-tech.com/axera_test/AxSpider ，点击code，clone with ssh ）
2、cd AxSpider   到AxSpider路径下 git pull、git branch、git branch -a（查看所有分支）、
source ~/.bashrc   加载资源（makefile命令存放在aaa命令中，如需使用需要加载）
3、在整个AxSpider下makefile
makefile：   看到底是用nand还是emmc
make p=AX615_emmc   all LIBC=glibc -j128
clean：
make p=AX615_emmc   clean LIBC=glibc
只编VO模块
make p=AX615_emmc   LIBC=glibc test_vo -j128
4、在vo模块下makefile
cd test
cd ut
cd vo
可在vo目录下makefile：make   p=AX615_nand all LIBC=glibc   -j128 （
make p=AX615_emmc   LIBC=glibc test_vo -j128
目的是：INSTALL   vo_function to   /data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin）
cd     /data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin | cd     /data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin
cd     /data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin
cd   /data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin   所有function在此目录下
 
ls -lrt   查看各个文件权限以及时间
截帧
ffmpeg -s 400x240   -pix_fmt nv12 -i 800x480_cheliangdaolu2_30fps_60f_nv12.yuv -vframes 1 -f rawvideo frame2.yuv
ffmpeg -s 400x240   -pix_fmt nv12 -i 800x480_cheliangdaolu2_30fps_60f_nv12.yuv -vf "select=gte(n\,30)" -vframes 1 frame30.yuv
push 代码
参考https://wiki.aixin-chip.com/pages/viewpage.action?pageId=133100453
~/push/AX615_SDK_V0.19.0_20251114153125_NO1080/AxSpider$
git diff
git status
git add   test/ut/vo/vo_function.h add修改的文件
git status 查看状态
git commit -m   "add two cases" 提交代码
git push   --set-upstream origin ax615_trunk:vo_ax615_trunk 推送代码到远端分支
如有再次新增，直接给git add   git commit git push（不要--set-upstrem）
git push origin   ax615_trunk:audio_ax615_trunk
/切分支
git branch -a
git checkout -b   ax615_trunk remotes/origin/ax615_trunk
git pull
git restore xxx   丢弃更改文件
# 设置当前分支跟踪远程分支
git branch -u   origin/分支名
SRGB版本烧-录
测试RGB需要修改https://wiki.aixin-chip.com/pages/viewpage.action?pageId=220479760
1、在build\tools\pinmux\AX615Q_pinmux.xlsm修改G5pin角为VO之后合入projects/AX615_emmc/pinmux/AX615Q_pinmux.h
2、新增一个spi1：
&spi1 { status = "okay"; spidev_user@0 {   status = "okay"; compatible = "axera,spidev"; reg =   <0>; spi-max-frequency = <26000000>; }; };
3.make axp
make p=AX615_emmc all install axp LIBC=glibc   -j128
4、把spidev_test放到203服务器中后，挂载到板子上
然后初始化配置
/soc/scripts/nfs_load.sh
insmod   /soc/ko/ax_vo.ko
mount -t nfs -o   nolock 10.126.12.203:/data/user_home/t-zhuqian/backup /mnt/
用spidev_test对屏做初始化配置spidev_test
chmod 777   spidev_test
./spidev_test -D   /dev/spidev1.0 -H -O -v -p "\x00\x0F"
./spidev_test -D   /dev/spidev1.0 -H -O -v -p "\x00\x05"
./spidev_test -D   /dev/spidev1.0 -H -O -v -p "\x00\x0F"
./spidev_test -D   /dev/spidev1.0 -H -O -v -p "\x60\x02"
4、到vo.ini文件中新增以下内容
cd /opt/etc
vi vo.ini
在case 4中新增：
chn_frame_stride =   368
5.执行sample
sample_vo -p 4
mount -t nfs -o   nolock   10.126.12.203:/data/user_home/t-zhuqian/push/AX615_SDK_V0.20.0_20251121221706_NO1126/msp/out/arm_glibc/AxSpider/bin/   /mnt/
给命令起别名
在~路径下vi .bashrc
添加别名：alias   make_axp='sh /data/user_home/t-zhuqian/util//make_axp/make_axp.sh'
加载数据：source   .bashrc
就可以直接在版本路径下直接使用make_axp去执行make_axp脚本了
修改VO sample
1.修改opt/etc/vo.ini   文件中相对应的case 19
新增chn_file_name =   /media/VO/1280x720_compLevel4_tile128_8bit_lossy.raw
2.在msp、sample、vo、common、sample_vo_common.c文件中把435行注释掉
//pstDisplayThreadParam->u32FrameCnt--;
3.在/msp/sample/vo中编译make   p=AX615_emmc all LIBC=glibc -j128
4.挂载sample的文件位置/data/user_home/t-zhuqian/workspace/AX615_SDK_V1.4.0_20260108115955_NO1432/msp/out/arm_glibc/bin



</body>

</html>
执行用例：
1.cat /proc/ax_proc/version 查看版本信息
ifconfig 查看网段服务器信息
2.新建telnet 连接ip new session -telnet- host填写上面查看的ip user name root 进入后密码123456
3. 去网段服务器中查看proc/vo/display_status
ls
cat /proc/ax_proc/vo/display_status
4.insmod /soc/ko/ax_ 查看所有ko文件
insmode /soc/ko/ax_vo.ko 加载vo.ko文件
sample_vo -p 0 开始测试sample
目前要加载的资源：
insmod /soc/ko/ax_vo.ko
/soc/scripts/nfs_load.sh
sh /sh_mount.sh 注意挂载信息得先拉到路径下
下载新版本：
1.wget --no-check-certificate --http-user=t-zhuqian --http-password=Abcd.1234 --auth-no-challenge https://jenkins.aixin-chip.com/job/AX615/job/Dailybuild_ax615_trunk/994/artifact/build/out/AX615_SDK_V0.17.0_20251030201352_NO994.tgz
或者直接到网页中找到V0.17.tgz（倒数第二个）直接下载

2.tar -zxvf AX615_SDK_V0.17.0_20251030201352_NO994.tgz
3.cd AX615_SDK_V0.17.0_20251030201352_NO994
4.unpack_20l
烧录使用：glibc和ulibc都可，最好用glibc：
[AX615_nand_mis20s1_os04d10_sc438hai_sc533hai_sc465sl_V0.17.0_20251030201352_NO994_glibc_sdk.axp](https://jenkins.aixin-chip.com/job/AX615/job/Dailybuild_ax615_trunk/994/artifact/build/out/AX615_nand_mis20s1_os04d10_sc438hai_sc533hai_sc465sl_V0.17.0_20251030201352_NO994_glibc_sdk.axp)
[5.按照SOP修改pin角 (https://wiki.aixin-chip.com/pages/viewpage.action?pageId=220479760)](https://wiki.aixin-chip.com/pages/viewpage.action?pageId=220479760)
5.1 修改build\tools\pinmux\AX615Q_pinmux.xlsm(615Q板的配置)，按下面方法配置pinmux为vo输出

修改完成后点击Export，同一个路径下会生成以下头文件：AX615Q_pinmux.h ，把34-57行复制到以下路径的头文件中
5.2 export后把配置合入projects/AX615_nand/pinmux/AX615Q_pinmux.h (nand板)
or projects/AX615_emmc/pinmux/AX615Q_pinmux.h （emmc板）
6.再去Z:\AX615_SDK_V0.17.0_20251030201352_NO994\kernel\linux\linux-4.19.125\arch\arm\boot\dts\axera\AX615_nand.dts （nand板）文件中修改I2C2节点
Z:\AX615_SDK_V0.17.0_20251030201352_NO994\kernel\linux\linux-4.19.125\arch\arm\boot\dts\axera\AX615_emmc.dts （emmc板）
&i2c2 {
status = "okay";
};
-
7.再去203中到sdk/AX615/buid 目录下make axp文件

make p=AX615_nand all install axp LIBC=glibc -j128 （nand板）
or
make p=AX615_emmc all install axp LIBC=glibc -j128 （emmc板）
8. AXPL烧录，按download键时同时关闭打开电源等待烧录新版本
使用Emma时，板子上pin角 2，3 on
使用nand时，板子上pin角1，3 on

9.cat /proc/ax_proc/version 查看是否烧入ok
编译makefile文件
AxSpider：
1、先从git中clone代码下来到本地
在203中 ~/sdk/0.17_no994/ 路径下 ，记得AxSpider要放在版本路径下
[git clone git@git-ext.axera-tech.com:axera_test/AxSpider.git （从https://git-ext.axera-tech.com/axera_test/AxSpider ，点击code，clone with ssh ）](https://git-ext.axera-tech.com/axera_test/AxSpider)
2、cd AxSpider 到AxSpider路径下 git pull、git branch、git branch -a（查看所有分支）、
source ~/.bashrc 加载资源（makefile命令存放在aaa命令中，如需使用需要加载）
3、在整个AxSpider下makefile
makefile： 看到底是用nand还是emmc
make p=AX615_emmc all LIBC=glibc -j128
clean：
make p=AX615_emmc clean LIBC=glibc
只编VO模块
make p=AX615_emmc LIBC=glibc test_vo -j128
4、在vo模块下makefile
cd test
cd ut
cd vo
可在vo目录下makefile：make p=AX615_nand all LIBC=glibc -j128 （
make p=AX615_emmc LIBC=glibc test_vo -j128
目的是：INSTALL vo_function to /data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin）
cd /data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin
cd /data/user_home/t-zhuqian/sdk/AX615_SDK_V0.17.0_20251030201352_NO994/msp/out/arm_glibc/AxSpider/bin 所有function在此目录下

ls -lrt 查看各个文件权限以及时间
截帧
ffmpeg -s 400x240 -pix_fmt nv12 -i 800x480_cheliangdaolu2_30fps_60f_nv12.yuv -vframes 1 -f rawvideo frame2.yuv
ffmpeg -s 400x240 -pix_fmt nv12 -i 800x480_cheliangdaolu2_30fps_60f_nv12.yuv -vf "select=gte(n\,30)" -vframes 1 frame30.yuv
push 代码
[参考https://wiki.aixin-chip.com/pages/viewpage.action?pageId=133100453](https://wiki.aixin-chip.com/pages/viewpage.action?pageId=133100453)
~/push/AX615_SDK_V0.19.0_20251114153125_NO1080/AxSpider$
git diff
git status
git add test/ut/vo/vo_function.h add修改的文件
git status 查看状态
git commit -m "add two cases" 提交代码
git push --set-upstream origin ax615_trunk:vo_ax615_trunk 推送代码到远端分支
如有再次新增，直接给git add git commit git push（不要--set-upstrem）
git push origin ax615_trunk:audio_ax615_trunk
/切分支
git branch -a
git checkout -b ax615_trunk remotes/origin/ax615_trunk
git pull
git restore xxx 丢弃更改文件
# 设置当前分支跟踪远程分支
git branch -u origin/分支名
SRGB版本烧-录
[测试RGB需要修改https://wiki.aixin-chip.com/pages/viewpage.action?pageId=220479760](https://wiki.aixin-chip.com/pages/viewpage.action?pageId=220479760)
1、在build\tools\pinmux\AX615Q_pinmux.xlsm修改G5pin角为VO之后合入projects/AX615_emmc/pinmux/AX615Q_pinmux.h
2、新增一个spi1：
&spi1 { status = "okay"; spidev_user@0 { status = "okay"; compatible = "axera,spidev"; reg = <0>; spi-max-frequency = <26000000>; }; };
3.make axp
make p=AX615_emmc all install axp LIBC=glibc -j128
4、把spidev_test放到203服务器中后，挂载到板子上
然后初始化配置
/soc/scripts/nfs_load.sh
insmod /soc/ko/ax_vo.ko
mount -t nfs -o nolock 10.126.12.203:/data/user_home/t-zhuqian/backup /mnt/
[用spidev_test对屏做初始化配置spidev_test](https://wiki.aixin-chip.com/download/attachments/220479760/spidev_test?version=1&modificationDate=1760521147430&api=v2)
chmod 777 spidev_test
./spidev_test -D /dev/spidev1.0 -H -O -v -p "\x00\x0F"
./spidev_test -D /dev/spidev1.0 -H -O -v -p "\x00\x05"
./spidev_test -D /dev/spidev1.0 -H -O -v -p "\x00\x0F"
./spidev_test -D /dev/spidev1.0 -H -O -v -p "\x60\x02"
4、到vo.ini文件中新增以下内容
cd /opt/etc
vi vo.ini
在case 4中新增：
chn_frame_stride = 368
5.执行sample
sample_vo -p 4
mount -t nfs -o nolock 10.126.12.203:/data/user_home/t-zhuqian/push/AX615_SDK_V0.20.0_20251121221706_NO1126/msp/out/arm_glibc/AxSpider/bin/ /mnt/
给命令起别名
在~路径下vi .bashrc
添加别名：alias make_axp='sh /data/user_home/t-zhuqian/util//make_axp/make_axp.sh'
加载数据：source .bashrc
就可以直接在版本路径下直接使用make_axp去执行make_axp脚本了
修改VO sample
1.修改opt/etc/vo.ini 文件中相对应的case 19
新增chn_file_name = /media/VO/1280x720_compLevel4_tile128_8bit_lossy.raw
2.在msp、sample、vo、common、sample_vo_common.c文件中把435行注释掉
//pstDisplayThreadParam->u32FrameCnt--;
3.在/msp/sample/vo中编译make p=AX615_emmc all LIBC=glibc -j128
4.挂载sample的文件位置/data/user_home/t-zhuqian/workspace/AX615_SDK_V1.4.0_20260108115955_NO1432/msp/out/arm_glibc/bin
