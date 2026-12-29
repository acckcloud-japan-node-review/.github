AcckCloud（acck.io）是一家 2024 年成立的国人 VPS 商家，主打低价加内置 DNS 流媒体解锁，日本机房最低 ¥7.30/月，香港 ¥8.88/月，台湾 ¥14.88/月。先把结论放在前面：它适合预算有限、主要用来看 Netflix、Disney+、ChatGPT 这类流媒体和 AI 服务的用户；如果你要大陆直连低延迟线路、或者想拿来建站跑业务，它都不是合适的选择。

这篇会覆盖三部分内容：各机房在售套餐的完整价格、已公开的实测数据（三网延迟、路由走向、解锁范围、性能），以及只写在服务协议里的退款和限制条款。

<img width="2505" height="1234" alt="image" src="https://github.com/user-attachments/assets/0f3238e2-be80-41e4-9e0f-e23a6eefca9d" />

> **选购速览**：只是想低成本解锁流媒体、跑个代理出口，选日本 JPLite-One（3C 特供，¥7.30/月）或香港 NHKLite-One（¥8.88/月）就够了，月付试水。需要大陆访问速度更快，看香港 HKCM 系列（¥24.99 起）。👉 [查看 AcckCloud 当前全部套餐与库存](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1)

## 这家的背景和风险，先讲清楚

AcckCloud 成立于 2024 年，运营时间不长。有两个细节值得知道：一是它的管理界面和 AkileCloud 几乎一模一样，且多份测评发现它分配的 IP 属于 Akile 旗下 ASN（台湾机器 ISP 显示为 Akile Ltd，日本节点 ASN 为 AS61112 AKILE LTD），两家大概率存在上下游关系；二是它的服务协议写明服务开始后通常不再受理退款，也不接受以“买错地区”为由退款。

对这类新商家，通行的做法是月付观望，确认稳定性之后再考虑续费。👉 [用月付开通一台先试水](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1)

## 全部套餐与价格一览

套餐和库存会随活动调整，以下按机房整理自官方下单页信息，最终以下单页实时显示为准。所有套餐均为 KVM 虚拟化，自带 1 个 IPv4（HKCM 系列除外），流量超额后限速到共享 10Mbps，不断网。

**香港：NHK 系列（国际互联，HE/Cogent/EIE/HKGIX，IPv4+IPv6 双栈）**

| 套餐 | 配置（CPU/内存/硬盘） | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| NHKLite-One | 1核/1G/5G | 1000M | 1000G | ¥8.88/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=1&nodeId=20&planId=118&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| NHKLite-One（5000M 口） | 1核/1G/5G | 5000M | 1000G | ¥9.99/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=1&nodeId=20&planId=163&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| NHKLite-One 树叶专供 | 1核/1G/5G | 1000M | 1500G | ¥79.99/年 | [ 购买](https://acck.io/store/server?type=traffic&areaId=1&nodeId=20&planId=160&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| NHKLite-Plus | 1核/1G/10G | 5000M | 5000G | ¥43.88/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=1&nodeId=20&planId=120&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| NHK-UNLIMITED-SHARE-1000M | 1核/1G/5G | 1000M | 不限量* | ¥24.99/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=1&nodeId=20&planId=124&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |

*“不限量”受公平使用条款约束，触发上限后同样进入共享 10Mbps 限速，不能当无限制机房用。

**香港：HKCM 系列（大陆三网优化，CMI/4837/CN2 组合，仅 IPv4）**

| 套餐 | 配置（CPU/内存/硬盘） | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| HKCM-MINI | 1核/1G/10G | 50M | 500G | ¥24.99/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=1&nodeId=9&planId=75&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| HKCM-PLUS | 1核/1G/10G | 100M | 1000G | ¥45.99/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=1&nodeId=9&planId=76&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| HKCM-PRO | 2核/2G/20G | 100M | 2000G | ¥99.99/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=1&nodeId=9&planId=77&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |

**日本：JPLite 系列（PCCW/COGENT，DNS 解锁日本流媒体）**

| 套餐 | 配置（CPU/内存/硬盘） | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| JPLite-One（3C特供） | 1核/1G/5G | 1000M | 1000G | ¥7.30/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| JPLite-One | 1核/1.5G/10G | 1000M | 1000G | ¥14.88/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| JPLite-Mini | 1核/2G/10G | 2500M | 2500G | ¥25.88/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| JPLite-Plus | 1核/2G/10G | 2500M | 5000G | ¥48.88/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| JPLite-Pro | 2核/2G/20G | 2500M | 10000G | ¥98.88/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |

**日本：JPIIJ 系列（IIJ 线路，日本流媒体专线）**

| 套餐 | 配置（CPU/内存/硬盘） | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| JPII-One | 1核/512M/5G | 500M | 500G | ¥14.88/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| JPII-Mini | 1核/1G/10G | 1000M | 1200G | ¥25.88/月 | [ 购买](https://acck.io/shop/server?type=traffic&areaId=2&nodeId=2&planId=16&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| JPII-Plus | 1核/1G/20G | 1000M | 2200G | ¥48.88/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| JPII-Pro | 1核/1G/20G | 1000M | 5300G | ¥98.88/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |

**台湾：TWLite 系列（无大陆优化，双栈，DNS 解锁台湾流媒体）**

| 套餐 | 配置（CPU/内存/硬盘） | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| TWLite-One | 1核/1G/5G | 500M | 1000G | ¥14.88/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=3&nodeId=5&planId=50&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| TWLite-Mini | 1核/2G/10G | 1000M | 2500G | ¥25.88/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=3&nodeId=5&planId=51&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| TWLite-Plus | 1核/2G/10G | 1000M | 5000G | ¥43.88/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=3&nodeId=5&planId=52&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| TWLite-Pro | 2核/4G/20G | 1000M | 10000G | ¥98.88/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=3&nodeId=5&planId=53&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| TWLite-Max | 2核/4G/20G | 1000M | 30000G | ¥238.88/月 | [ 购买](https://acck.io/store/server?type=traffic&areaId=3&nodeId=5&planId=54&aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |

**美国洛杉矶：LAX9929 系列（CMIN2+AS9929 双向回国优化，原生 IP）**

| 套餐 | 配置（CPU/内存/硬盘） | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| LAX9929-MINI | 1核/1G/5G | 100M | 1000G | ¥19.99/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| LAX9929-PLUS | 1核/1G/5G | 100M | 2000G | ¥24.99/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |
| LAX9929-PRO | 2核/2G/10G | 100M | 4000G | ¥48.99/月 | [ 购买](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1) |

两点补充：早期测评里的 HKLite/HKVV 系列，目前官网香港线已调整为 NHK（国际向）和 HKCM（大陆优化向）两条产品线，下单前以官网为准；日本另有软银线路补货款，曾出现过年付 ¥99.99 的价格，是否还有货需要自己确认。洛杉矶系列的优惠码 `9929` 曾把 MINI 折到 ¥15.99/月，能否叠加以下单页显示为准。

## 三网延迟和路由：电信联通绕美，移动最顺

这是 AcckCloud 各系列最大的短板，也是它便宜的原因之一。

台湾 TWLite 节点的实测数据能说明问题：全国三网平均延迟 223ms，其中电信平均 297ms、联通 258ms，只有移动相对能看，平均 133ms（广州移动最快 33ms）。港澳台方向延迟只有 14ms 左右，符合台北机房的正常水平。路由上，电信去程走 163 骨干从上海出口后绕到美国圣何塞，再经 PCCW 进 Akari 线路到机房，traceroute 里能清楚看到美国节点上 140ms+ 的延迟；联通走 AS4837 后同样绕美国，再经 HE 中转日本到台湾；移动走香港 PCCW 再进 Akari，是三网里最直的。

日本 JPLite 系列的规律类似：移动直连表现最好，宁波移动实测 iperf 能跑到 417Mbps；联通走日本 NTT，安徽联通实测约 81Mbps；电信绕美是短板，实测只有不到 10Mbps，还伴随上千次重传。JPIIJ 系列稍好一些，电信联通平均延迟 80ms 左右，东部沿海能到 40-60ms，晚高峰涨到 150ms、丢包接近 10%，属于无优化线路的正常水平，看 4K 偶尔会缓冲一下。

香港 NHK 系列原始线路同样一般。有博主实测一台 ¥9.99 的 NHKLite-One，itdog 延迟“全国一片黄”，但通过 Cloudflare Origin Rules 做优选 IP 之后，延迟降到 30ms 左右，晚高峰能跑到 200Mbps。也就是说，香港国际线路的原始体验差，愿意折腾的话有救，不愿意折腾就选 HKCM 系列，它的 CMI/4837/CN2 回程组合在电信和联通方向通常好得多，代价是没有 IPv6、端口上限只有 50M 到 100M。

## 流媒体解锁：开箱即用是核心卖点

AcckCloud 内置 ACCK DNS 解锁，开机不用配置代理规则就能用，这是它和同价位商家的主要差异点，也是多数人买它的理由。按机房实际解锁范围整理如下：

- **日本**：Netflix、Disney+、Amazon Prime Video 日区都能正常看，ChatGPT 和 Claude 可用；JPIIJ 系列对 Abema、DMM 等日本本地平台覆盖更全。两个遗憾：YouTube Premium 不解锁，Google Play 识别为中国区，想低价订阅 YouTube 会员的别指望这台。
- **台湾**：Netflix、Disney+、YouTube、Amazon 等跨国平台正常，同时解锁 KKTV、LiTV、MyVideo、4GTV、LineTV、HamiTV 等台湾本地平台，体育类 Dazn、NBA、Fubo 也可用。
- **香港**：解锁港区内容，MytvSuper 可用。
- **美国洛杉矶**：美区 Netflix、ChatGPT。

需要提醒的是，DNS 解锁的稳定性取决于分到的 IP 特征和平台风控，开通后建议先跑一遍解锁脚本验证，个别平台不支持也不算意外。

## 性能与 IP 质量：够看视频，别指望建站

各节点硬件普遍是 Intel Xeon Gold 6138 或 6133，单核 2.0GHz 上下的主频，磁盘顺序读写 100MB/s 左右，4K 随机 IOPS 约 3864，sysbench 单核 624 events/s。这个水平拿来解锁流媒体、跑轻量脚本完全够用，编译代码、跑数据库、建访问量稍大的站都不合适。系统预装 BBR，支持 Debian、Ubuntu 等常见发行版。

IP 质量分节点看。日本节点相对干净：IP2Location、Scamalytics、AbuseIPDB 均为低风险，439 个黑名单库无命中，25 端口出站可用；但 IPQS 给到 75 分并标记代理特征，日常使用影响不大。台湾节点要留意：IPv4 是毛里求斯广播 IP，IPv6 虽是台湾原生但 iP2Location 风险分高达 99，25 端口不可用。台湾机器更多是当区域出口用，注册账号、发邮件这类对 IP 干净度敏感的事别指望它。

## 写在条款里的限制，下单前看一遍

这几条都来自官方服务协议和退款说明，比测评文章里的体验描述更重要：

1. **退款规则**：退款只能退到账户余额，不退回原支付渠道；一个自然月内最多退 3 台，且同一节点每月只允许退 1 台；只有开通 24 小时内且已用流量不超过 5G 才能全额退款。
2. **达量限速**：月流量跑完后限速共享 10Mbps，需要恢复可以在后台付费重置流量，各套餐价格几元到二十几元不等。
3. **公平使用**：禁止转借或转售账户、长时间高负载跑 P2P/BT/PT，违反可能被终止服务。
4. **价格调整权**：商家保留随时调整价格和资源配置的权利，已付费周期内价格一般不变。

另外，社区里有用户反馈 JPIIJ 节点在促销冲量后高峰期速率明显下滑，这类小商家的资源调度波动是需要计入预期的成本。

## 什么人适合买，什么人不适合

**适合**：预算极低、只需要一台落地机解锁日本/香港/台湾/美国区流媒体的用户；想低成本试水某地区 IP 的测试用途；当第二台备用节点。几块钱一个月的试错成本是它最大的底气。

**不适合**：需要大陆直连低延迟的场景（它全系没有 CN2 GIA 这类精品回国线路，香港 HKCM 已是它的大陆优化上限）；要建站、跑生产业务的用户，同价位的 Evoxt 等商家能给出更强的 CPU 和 NVMe 硬盘；对稳定性要求极高、数据重要的场景，Vultr 这类大厂更稳妥。

## 常见问题

**AcckCloud 能解锁 Netflix 吗？** 日本节点实测可解锁 Netflix 日区，CDN 走东京，1080P 没问题；台湾节点解锁台湾区，香港解锁港区。个别平台（如 YouTube Premium）不在解锁范围内。

**流量用超了会断网吗？** 不会断网，限速到共享 10Mbps，急着用可以付费重置流量。

**支持什么付款方式？** 支付宝、USDT、账户余额，国内用户付款没有障碍。

**跑路风险大吗？** 它是 2024 年才成立的新商家，运营时间短，没有长期稳定性记录，所以前面反复说月付。年付类套餐（比如树叶专供 ¥79.99/年）建议等自己用过一两个月确认稳定后再考虑。

## 最后怎么选

按需求对号入座：纯粹解锁流媒体、预算压到最低，选日本 JPLite-One（3C 特供）¥7.30/月；移动宽带用户日本方向体验最好；电信联通用户在日本方向要有心理准备，改选 JPIIJ 或香港 HKCM 更稳；需要台湾 IP 做区域出口，TWLite-Mini 比 One 加 11 元直接翻倍到 2G 内存和 1Gbps 端口，更值得。👉 [前往 AcckCloud 下单页确认最新价格与库存](https://acck.io/register?aff_code=617f7753-934a-48dd-9a81-67931feea0e1)

下单前确认两件事：一是月付，别把年付的钱压在新商家身上；二是开通 24 小时内跑完解锁检测和三网延迟测试，不满意就在退款窗口期内处理，记得已用流量别超过 5G。
