# 技术背景

OTN：光传输网，Optical Transport Network。

OTN与传统设备相比：

* 容量可扩展性，业务信号透明传输，异步映射消除了全网同步的限制；

* 更强的FEC纠错、维护管理能力，灵活的光电调度能力；

* 光域内实现业务信号的传递、复用、路由选择、监控，并保证其性能要求和生存性；

* 支持多种上层业务或协议，如SONET/SDH、ATM、Ethernet、IP、PDH、Fiber channel、GFP、MPLS、OTN虚级联、ODU复用等；

OTN有强大的开销功能，可以彻底抛开SDH，实现光网络的运营、维护和管理；G.709就是为此应用而定义。

# OTN结构

## OTN子层结构

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/898e2f25-bcb6-408b-b8c2-8455d0805a91)

OTS：光传输段层

OMS：光复用段层

OCh：光通道层