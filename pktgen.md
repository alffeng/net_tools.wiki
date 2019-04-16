pktgen是一个位于linux内核层的高性能网络测试工具，pktgen的配置与统计信息查看都使用/proc/net/pktgen完成

Pktgen在默认条件下的发包流程图概要
http://blog.sina.com.cn/s/blog_90cfda2f0102ws79.html

pktgen-dpdk源码解析
https://blog.csdn.net/zhongyoubing/article/details/79497190

DPDK pktgen官网
https://pktgen-dpdk.readthedocs.io/en/latest/index.html

DPDK pktgen 使用用例
https://chenong.github.io/2017/04/24/dpdk-pktgen-usage/

利用pktgen发包工具做性能测试
https://blog.csdn.net/S100400507/article/details/43668557?utm_source=blogxgwz1

用 TestPMD 测试 DPDK 性能和功能
https://blog.csdn.net/fengfengdiandia/article/details/76727411?utm_source=blogxgwz0

Testing DPDK Performance and Features with TestPMD
https://software.intel.com/en-us/articles/testing-dpdk-performance-and-features-with-testpmd

使用dpdk测试网卡性能 (使用l2fwd 和l3fwd 对比测试网卡的性能)
https://www.jianshu.com/p/a7c7d5e80a14

编译pktgen-dpdk
编译时依赖的库
apt-get install lua5.3 lua5.3-dev  libpcap-dev

You may also wish to edit your .bashrc, .profile or .cshrc files to permanently add the environment variables that you set up above:
export RTE_SDK=<DPDKInstallDir>
export RTE_TARGET=x86_64-native-linuxapp-gcc

运行pktgen 
eg：
./app/pktgen -l 0-4 -n 3 -- -P -m "[1:3].0, [2:4].1

以非root用户运行时，需要在前面执行 sudo -E ./xxxx
