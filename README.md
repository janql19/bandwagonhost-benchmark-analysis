# BandwagonHost Benchmark 测试总让人一头雾水？CPU、磁盘 I/O、网络延迟到底怎么测——YABS、UnixBench、iperf3 实操解析（附全套餐价格对比与最新优惠整理）

> 你买了台 VPS，兴冲冲跑了个测试脚本，结果蹦出来一堆数字：CPU 跑分 1500、磁盘 1.2 GB/s、网络 800 Mbps。然后呢？这些数字到底说明什么？是好是坏？跟别人比起来如何？
>
> 这就是写这篇文章的原因。BandwagonHost benchmark 不是玄学，但确实容易被一堆术语淹没。咱们一步步来，把这件事说清楚。

## 什么是 BandwagonHost Benchmark：三个维度拆开看

简单说，BandwagonHost benchmark 就是用标准化工具对搬瓦工 VPS 做性能基准测试，覆盖三个核心维度：**CPU 运算能力**、**磁盘读写速度（I/O）** 和 **网络传输速率**。

为什么不直接看官网写的 "2 核 CPU、2GB RAM、1Gbps 带宽" 就完事？因为这只是标称值。真实跑分受机房负载、超售程度、邻居噪声（noisy neighbors）、线路质量影响巨大。同样标称 1Gbps 的端口，洛杉矶 DC9 CN2 GIA 在晚高峰跑到 800Mbps 稳如老狗，普通 163 线路可能就掉到 200Mbps 还伴随 30% 丢包。

所以 benchmark 的真正价值在于：**用数据告诉你，你花的钱到底买到了什么**。

## 跑分工具盘点：从 YABS 到 UnixBench，每个测什么

主流的 BandwagonHost benchmark 工具就这么几个，分工明确：

**1. YABS (Yet Another Bench Script)**
现在最流行的一键脚本，跑一遍就能拿到 CPU（Geekbench 评分）、磁盘 I/O（fio 4k/64k 随机读写 + 1M 顺序读写）、网络速度（iperf3 多机房测速）三件套。一条命令搞定，适合新手快速摸底。

**2. UnixBench**
老牌综合跑分工具，跑完会给一个总分（System Benchmark Index Score）。这个分数受 CPU 主频、核心数、内存速度综合影响，**单核分数比总分更值得看**，因为很多 VPS 任务是单线程的。

**3. sysbench**
专门压 CPU 和内存，可以指定线程数跑。如果你想确认搬瓦工宣称的 "2 vCPU" 是不是被超售稀释了，用 sysbench 跑多线程压一压就知道。

**4. fio**
磁盘 I/O 的金标准。重点看两个数：4K 随机读写（对应小文件、数据库场景）和 1M 顺序读写（对应大文件传输）。搬瓦工新上的 AMD EPYC + NVMe RAID-10 节点，4K 随机读通常能跑到 200K+ IOPS，老款 SSD 节点可能只有 50K 左右——差距一眼就能看出来。

**5. iperf3 / speedtest-cli**
网络吞吐测试。iperf3 更精确，speedtest 更方便。但记住一点：**测国内速度必须用国内节点测，用国外节点测出的 800Mbps 对中国用户毫无意义**。

**6. bench.sh / ZBench**
国内玩家常用的整合脚本，把上面几个工具打包，加上了国内三网（电信、联通、移动）延迟和路由追踪。对搬瓦工这种主打中国线路的 VPS，这个最实用。

## BandwagonHost 各机房对跑分的影响：线路决定下限

这是很多人忽略的关键点：**同一个套餐，不同机房跑分天差地别**。搬瓦工在全球有 19 个数据中心，但对中国用户来说，真正值得测的就这么几个：

**洛杉矶 DC9 (USCA_9) — CN2 GIA-E**
当前搬瓦工性价比最高的机房。CN2 GIA (AS4809) + CMIN2 (中国移动 AS58807) + China Unicom Premium (AS10099) 三网premium线路聚合，再加 Google、Cloudflare、Akamai 本地 peering。晚高峰延迟稳定在 150ms 左右，丢包率 <1%。这是电商系列套餐（E-Commerce VPS）所在地。

**洛杉矶 DC6 — CN2 GIA**
老牌 CN2 GIA 机房，性能同样优秀，但容量比 DC9 小一些，套餐选择少。

**香港 CN2 GIA**
延迟最低（50-80ms 到国内），但价格最贵——同样是 2GB RAM 起步要 $89.99/月，是洛杉矶同配置的近 4 倍。适合对延迟极致敏感的场景（VOIP、在线游戏、跨境办公）。

**东京 CN2 GIA**
延迟介于香港和洛杉矶之间（80-120ms），1.5Gbps 端口比香港的 1Gbps 略快，价格也介于两者之间。Tokyo 大盘 16GB 套餐 $329.99/月，比香港同档便宜近一半。

**普通 KVM 套餐所在机房（纽约、洛杉矶普通线路等）**
走的是 AS4134 (ChinaNet/163) 普通线路，价格便宜（$49.99/年起），但晚高峰丢包率可达 30%+。benchmark 跑分可能很漂亮（CPU/磁盘不受线路影响），但实际用起来卡到怀疑人生。

> 一句话总结：**CPU 和磁盘跑分跟机房关系不大，网络跑分跟机房关系极大**。买搬瓦工如果不看线路只看跑分，等于买跑车只在小区里开。

## BandwagonHost 全套餐对比表：从入门到旗舰

下面这张表整理了搬瓦工官网当前在售的全部套餐，覆盖基础 KVM、洛杉矶 CN2 GIA-E、香港 CN2 GIA、东京 CN2 GIA 四大系列，方便你横向对比配置、价格和线路。

### 基础 KVM VPS 套餐（普通线路，多机房可选）

| 套餐 | CPU | 内存 | SSD (RAID-10) | 月流量 | 端口 | 价格 | 购买 |
|------|-----|------|---------------|--------|------|------|------|
| 20G KVM | 2x Xeon | 1GB | 20GB | 1TB | 1Gbps | $49.99/年 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Fvps-hosting.php) |
| 40G KVM | 3x Xeon | 2GB | 40GB | 2TB | 1Gbps | $52.99/半年 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Fvps-hosting.php) |
| 80G KVM | 4x Xeon | 4GB | 80GB | 3TB | 1Gbps | $19.99/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Fvps-hosting.php) |
| 160G KVM | 5x Xeon | 8GB | 160GB | 4TB | 1Gbps | $39.99/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Fvps-hosting.php) |
| 320G KVM | 6x Xeon | 16GB | 320GB | 5TB | 1Gbps | $79.99/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Fvps-hosting.php) |
| 480G KVM | 7x Xeon | 24GB | 480GB | 6TB | 1Gbps | $119.99/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Fvps-hosting.php) |

### 洛杉矶 CN2 GIA-E 套餐（USCA_9 电商系列，三网 premium 线路）

| 套餐 | CPU | 内存 | SSD (RAID-10) | 月流量 | 端口 | 价格 | 购买 |
|------|-----|------|---------------|--------|------|------|------|
| CN2 GIA-E 20GB | 2核 | 1GB | 20GB | 1TB | 2.5Gbps | $49.99/季度 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) |
| CN2 GIA-E 40GB | 3核 | 2GB | 40GB | 2TB | 2.5Gbps | $89.99/季度 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) |
| CN2 GIA-E 80GB | 4核 | 4GB | 80GB | 3TB | 2.5Gbps | $56.99/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) |
| CN2 GIA-E 160GB | 6核 | 8GB | 160GB | 5TB | 5Gbps | $86.99/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) |
| CN2 GIA-E 320GB | 8核 | 16GB | 320GB | 8TB | 5Gbps | $159.99/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) |
| CN2 GIA-E 640GB | 10核 | 32GB | 640GB | 10TB | 10Gbps | $289.99/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) |
| CN2 GIA-E 1TB (12TB) | 12核 | 64GB | 1TB | 12TB | 10Gbps | $549.99/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) |
| CN2 GIA-E 1TB (15TB) | 12核 | 64GB | 1TB | 15TB | 10Gbps | $679.00/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) |
| CN2 GIA-E 1TB (20TB) | 12核 | 64GB | 1TB | 20TB | 10Gbps | $899.00/月 | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) |

### 香港 CN2 GIA 套餐（最低延迟，价格最高）

| 套餐 | CPU | 内存 | SSD | 月流量 | 端口 | 价格 | 购买 |
|------|-----|------|-----|--------|------|------|------|
| 香港 CN2 GIA 2GB | 2核 | 2GB | 40GB | 500GB | 1Gbps | $89.99/月（$899.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FHong%2520Kong) |
| 香港 CN2 GIA 2GB+ | 4核 | 2GB | 80GB | 1TB | 1Gbps | $155.99/月（$1599.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FHong%2520Kong) |
| 香港 CN2 GIA 8GB | 6核 | 8GB | 160GB | 2TB | 1Gbps | $299.99/月（$2999.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FHong%2520Kong) |
| 香港 CN2 GIA 16GB | 8核 | 16GB | 320GB | 4TB | 1Gbps | $589.99/月（$5899.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FHong%2520Kong) |
| 香港 CN2 GIA 32GB | 10核 | 32GB | 640GB | 6TB | 1Gbps | $989.99/月（$9989.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FHong%2520Kong) |
| 香港 CN2 GIA 64GB | 12核 | 64GB | 1TB | 8TB | 1Gbps | $1889.99/月（$18989.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FHong%2520Kong) |

### 东京 CN2 GIA 套餐（延迟与价格折中，1.5Gbps 端口）

| 套餐 | CPU | 内存 | SSD | 月流量 | 端口 | 价格 | 购买 |
|------|-----|------|-----|--------|------|------|------|
| 东京 CN2 GIA 2GB | 2核 | 2GB | 40GB | 500GB | 1.5Gbps | $89.99/月（$899.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FTokyo) |
| 东京 CN2 GIA 2GB+ | 4核 | 2GB | 80GB | 1TB | 1.5Gbps | $155.99/月（$1599.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FTokyo) |
| 东京 CN2 GIA 8GB | 6核 | 8GB | 160GB | 2TB | 1.5Gbps | $299.99/月（$2999.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FTokyo) |
| 东京 CN2 GIA 16GB | 8核 | 16GB | 320GB | 4TB | 1.5Gbps | $329.99/月（$3199.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FTokyo) |
| 东京 CN2 GIA 32GB | 10核 | 32GB | 640GB | 6TB | 1.5Gbps | $549.99/月（$5549.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FTokyo) |
| 东京 CN2 GIA 64GB | 12核 | 64GB | 1TB | 8TB | 1.5Gbps | $1059.99/月（$10559.99/年） | [立即购买](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FTokyo) |

## 哪个套餐跑分最值：按预算给具体建议

跑分最高不等于最值。一台 12 核 64GB 的旗舰机 CPU 跑分当然爆表，但如果你只是个人博客 + 小流量站点，跑分根本用不上，钱就白花了。

**预算 < $60/年（入门尝鲜）**
选 👉 [基础 20G KVM](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Fvps-hosting.php)，$49.99/年。CPU/磁盘跑分够用，普通线路国内访问一般，适合做学习、跳板、海外小站。想体验 CN2 GIA 又不想年付，可以看 👉 [CN2 GIA-E 20GB 季付](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9)，$49.99/季度起步，跑分没强多少但线路质变。

**预算 $300-600/年（性价比甜点）**
👉 [CN2 GIA-E 80GB](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) 年付 $549.99，4核 4GB，3TB 流量，2.5Gbps 端口。这是搬瓦工目前公认的"黄金套餐"——配置够撑中型站点，CN2 GIA-E 三网 premium 线路晚高峰稳，价格还没上天。

**预算 $800-1500/年（进阶生产）**
👉 [CN2 GIA-E 160GB](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9) 年付 $879.99，6核 8GB，5TB 流量，5Gbps 端口。跑中型电商、SaaS、跨境办公都够。CPU 多线程跑分比 80GB 套餐高一档。

**预算无上限（旗舰与延迟敏感）**
要延迟极致选 👉 [香港 CN2 GIA 8GB](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fultra%2FHong%2520Kong)（$2999.99/年），50ms 内到国内主要城市；要带宽和性价比选 👉 [CN2 GIA-E 1TB 64GB 旗舰](https://bwh81.net/aff.php?aff=79616&url=https%3A%2F%2Fbandwagonhost.com%2Forder%2Fecommerce%2FLos%2520Angeles%2FUSCA_9)（$5499.99/年起，12核 64GB + 10Gbps），CPU/磁盘跑分接近物理机水准。

## BandwagonHost Benchmark 实操步骤：从 KiwiVM 到出报告

下面是一套完整的实操流程，跟着做就行。

**第一步：登录 KiwiVM 控制面板**
搬瓦工自研的 KiwiVM 面板，下单后立即开通。在面板里能看到 VPS 的 IP、root 密码、机房位置。如果发现机房不对（比如想要 DC9 但被分到普通机房），可以在面板里免费迁移，**搬家不丢数据**。

**第二步：SSH 连接**
本地终端 `ssh root@你的IP`，输入 KiwiVM 里显示的 root 密码（首次登录建议立即改密码）。

**第三步：跑 YABS 一键脚本**
bash
curl -sL yabs.sh | bash

等 5-10 分钟，自动输出 Geekbench CPU 评分、fio 磁盘 4K/64K/1M 读写、iperf3 全球节点测速。这是最快的"全身体检"。

**第四步：跑国内三网测速（关键）**
YABS 默认测的是国外节点，对中国用户参考价值有限。补一个国内三网测速：
bash
bash <(curl -sL bench.sh)

bench.sh 会自动测国内电信/联通/移动节点的下载速度和延迟，这才是搬瓦工 benchmark 对中国用户的真正价值。

**第五步：路由追踪看线路**
bash
besttrace 你的目标IP

确认你的 VPS 走的是 CN2 GIA (AS4809)、CMIN2 (AS58807) 还是普通 163。CN2 GIA-E 套餐应该看到三网都走 premium 线路；如果电信走了 163，说明你买错套餐了。

**第六步：晚高峰复测**
这一步最容易被忽略。白天的跑分不能代表晚高峰。**晚上 8-11 点（北京时间）再跑一遍 bench.sh**，对比丢包率和速度下降幅度。CN2 GIA 的优势就在这时候体现——普通线路掉 70%，CN2 GIA 可能只掉 10%。

## BandwagonHost 最新优惠与省钱技巧

搬瓦工的促销方式跟别的 VPS 商不太一样，**很少搞"全场半价"那种大促**，更多是套餐本身的定价策略 + 偶发的优惠码 + 限量补货特供套餐。

**官方常驻优惠码**
搬瓦工常年提供 `BWH3HYATVBJW` 这类优惠码（具体码请以官网当前显示为准），新用户下单时可减免 6% 左右。金额不大，但年付套餐省下来也有几十块。

**限量补货套餐（Specials）**
搬瓦工不定期放出限量特供套餐，通常是"配置缩一点、价格砍一半"的年付套餐，比如历史上出现过的 $39/年 20GB SSD CN2 套餐。这类套餐补货即秒空，关注官网 Specials 页面或者订阅邮件通知比较靠谱。

**计费周期省钱的逻辑**
搬瓦工的年付比月付便宜不少——以 CN2 GIA-E 80GB 为例，月付 $56.99，年付 $549.99，相当于月付的 80%。如果你确定长期用，直接上年付，相当于 **省一个月钱 + 锁定当前价格**（搬瓦工历史上调过几次价，老套餐用户一般不受影响）。

**30 天退款保底**
所有套餐都有 30 天退款政策。所以买之前不用纠结太久，**先下单、先跑分、不满意就退款**，比看一堆别人的 benchmark 都靠谱。下单入口直接走 👉 [搬瓦工官方 AFF 通道](https://bit.ly/BandwagonHost)，比从乱七八糟的代理渠道走安全得多。

## 跑分之外的常见误区：这些坑别踩

**误区一：只看总分不看分布**
UnixBench 跑出 2000 分就觉得好，但如果是 8 核堆出来的总分，单核只有 300，跑 WordPress（单线程为主）照样慢。**搬瓦工 benchmark 一定要看单核分数 + 多核分数两组数据**。

**误区二：把国外测速当国内速度**
很多测评文章贴 speedtest 全球节点截图，800Mbps 看着唬人，但你网站用户在国内，跟这 800Mbps 没半毛钱关系。**国内速度只能用国内节点测**。

**误区三：忽略超售影响**
CPU 跑分今天 1500、明天 900，别急着骂搬瓦工——可能是邻居在跑压测。搬瓦工是 self-managed VPS，超售是行业常态。判断是否严重超售，要看**连续一周同一时段的跑分稳定性**，而不是单次跑分。

**误区四：拿 4K 随机读 IOPS 跟顺序写比**
有人贴 fio 报告，4K 随机读 200K IOPS 看着爆炸，但顺序写只有 200MB/s，就吐槽"磁盘不行"。这俩测的根本不是一回事。**4K 随机看数据库性能，1M 顺序看大文件传输**，别混为一谈。

**误区五：CN2 GIA 一定比 CN2 GT 快**
不一定。CN2 GT 在非高峰期跟 CN2 GIA 差距不大，甚至某些路由 CN2 GT 还更短。但**晚高峰 CN2 GIA 的稳定性碾压 CN2 GT**——这是花大价钱买 GIA 的核心理由。所以测 CN2 GIA 套餐，一定要测晚高峰。

## 结语：跑分是工具，不是答案

说到底，BandwagonHost benchmark 给你的不是"这台 VPS 好不好"的答案，而是"这台 VPS 适不适合你的具体场景"的判断依据。一台跑分普通的 CN2 GIA-E 套餐，对一个跨境做微信小程序后端的开发者来说，可能比跑分爆炸的普通线路旗舰机实用十倍。

记住三件事：**测你要用的场景**、**测晚高峰**、**对比同价位竞品**。剩下的事，搬瓦工的 KiwiVM 面板和 30 天退款政策会帮你兜底——先试再说，永远比看别人的跑分靠谱。

如果你想直接从官方渠道下单，所有套餐的官方购买入口都整理在上面的对比表里了，👉 [点这里进入搬瓦工官方 AFF 通道](https://bit.ly/BandwagonHost) 也能看到当前在售的全部方案和最新优惠码。
