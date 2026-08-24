# JPN Pulse VPS 全套餐实测对比：日本三网优化VPS怎么选？CN2/9929/CMIN2 线路到底值不值？（附Hello Japan 85折优惠码与选购避坑指南）

如果你最近在折腾自托管 FoundryVTT、跑 Bitwarden/Vaultwarden 密码管理器，或者给国内用户搭一个中转节点、API 服务，那大概率你已经在搜索引擎里反复输入过 "JPN Pulse VPS" 这几个字了。

说实话，日本机房这条线，水挺深的。便宜的有 RackNerd、Contabo 这类大厂兜底，贵的有 AWS Tokyo、阿里云东京压阵，中间夹着一批号称 "三网优化" 的小厂，价格从几美元到几十美元一个月都有，配置参差不齐，宣传话术却出奇地一致——"CN2 GIA""9929 优化""CMIN2 直连"满屏飞。你点进去一看，要么是晚高峰跑不动 50Mbps 的"伪优化"，要么是 CPU 用着十年前的 Xeon E5 还硬说"企业级"。

我前阵子为了给自己搭一个 FoundryVTT 跑团服务器，顺便托管 Vaultwarden 和几个 Docker 小服务，把日本方向几个热门 VPS 都摸了一遍。最后落在 GoMami 的 JPN Pulse 系列上，用了快两个月，今天就把这套选型思路和实测情况跟你聊聊——不堆术语，不吹不黑，就当朋友之间聊天，把该说的都说清楚。

## 一、先说清楚：JPN Pulse VPS 到底是个啥

JPN Pulse 是 GoMami Networks（圈内人爱叫"狗妈"）旗下的日本东京 VPS 产品线，主打中国大陆访问优化。它跟 GoMami 的 HKG Pulse、SIN Pulse 是同一系列，只是机房放在日本，路由策略略有不同。

GoMami 自己的定位很明确——"The Fastest China Route. The Strongest Performance."（最快中国路由，最强性能）。他们不做那种一年十几美元的廉价 VPS，也不去跟 RackNerd 抢黑五流量，而是盯着"中国大陆访问体验"这一件事做深。JPN Pulse 的核心卖点就三句话：

- **AMD EPYC 7773X / 7K83 处理器，3.5GHz 主频**，不是那种回收来的 Xeon E5 v3/v4 老古董
- **CN2 + AS9929 + CMIN2 三网同时优化**，不是只优化一个运营商就敢叫"三网"
- **600 Gbps DDoS 防护**，不是装个 fail2ban 就敢写"企业级防护"

这三点合在一起，基本就是日本方向 VPS 里比较稀缺的组合。你随便去 LowEndBox、NodeSeek 这些论坛翻翻，会发现大家讨论 JPN Pulse 时，最常提到的就是"晚高峰还能跑满"这件事——这恰恰是大多数所谓"优化线路"VPS 的死穴。

## 二、JPN Pulse VPS 全套餐对比：五个方案到底差在哪

这部分是干货，直接上表。我把 GoMami 官网 JPN Pulse 在售的全部五个套餐都列出来了，一个都没漏。所有套餐都是月付、KVM 虚拟化、NVMe SSD 存储、每日自动备份到 AWS S3、CN2/9929/CMIN2 三网优化，区别只在 CPU、内存、硬盘、流量和端口这几个维度。

| 套餐 | vCPU | 内存 | NVMe SSD | 月流量 | 端口速度 | 特性 | 月付原价 | Hello Japan 85折后 | 购买链接 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **JPN.Pulse.Nano** | 2 核 | 2GB | 40GB | 500GB | 1Gbps | 三网优化 + AWS S3 备份 | $29 | $24.65 | [订购 Nano](https://gomami.io/aff.php?aff=415&pid=jpnpulsenano) |
| **JPN.Pulse.Mini** | 2 核 | 4GB | 60GB | 1000GB | 1.5Gbps | 三网优化 + AWS S3 备份 | $49 | $41.65 | [订购 Mini](https://gomami.io/aff.php?aff=415&pid=jpnpulsemini) |
| **JPN.Pulse.Air** | 4 核 | 8GB | 80GB | 2000GB | 1Gbps | 三网优化 + AWS S3 备份 | $89 | $75.65 | [订购 Air](https://gomami.io/aff.php?aff=415&pid=jpnpulseair) |
| **JPN.Pulse.Pro** | 8 核 | 16GB | 100GB | 5000GB | 3Gbps | Windows-ready ⊞ + 三网优化 | $169 | $143.65 | [订购 Pro](https://gomami.io/aff.php?aff=415&pid=jpnpulsepro) |
| **JPN.Pulse.Ultra** | 12 核 | 32GB | 300GB | 10000GB | 3Gbps | Windows-ready ⊞ + 三网优化 | $338 | $287.30 | [订购 Ultra](https://gomami.io/aff.php?aff=415&pid=jpnpulseultra) |

> 说明：表中的"Hello Japan 85折后"价格是套用优惠码 `Hello Japan` 后的月付到手价（85折 = 原价 × 0.85）。这个码目前公开可用，专门针对 JPN Pulse 系列，月付周期就能享受。

### 各套餐适合什么人，我挨个说

**Nano（$29/月，85折后 $24.65）——入门尝鲜、轻量自托管**

2 核 2GB / 40GB / 500GB 流量 / 1Gbps。这是 JPN Pulse 的最低门槛，也是我个人最推荐的"试水款"。如果你只是想跑个 Vaultwarden + Nginx 反代 + 一个小 Docker 容器，500GB 流量绰绰有余。Reddit 上 r/selfhosted 板块有人专门用它跑 Bitwarden，反馈是"2GB 内存跑 Vaultwarden + Nginx + Docker 绰绰有余"。它的局限也很明显——只有 2GB 内存，跑 FoundryVTT 这种吃内存的会吃力，跑 Nextcloud 全家桶基本别想。

**Mini（$49/月，85折后 $41.65）——FoundryVTT 跑团、中型自托管**

2 核 4GB / 60GB / 1TB / 1.5Gbps。注意，Mini 的端口是 1.5Gbps，比 Nano 的 1Gbps 和 Air 的 1Gbps 都高，这是 GoMami 故意做的差异化——Mini 定位就是"带宽敏感型轻量应用"。跑 FoundryVTT 跑团服务器、Node.js API、中型 WordPress 站点，这个配置最舒服。我自己用的就是 Mini，晚高峰跑团 5 个人连进来，地图加载、骰子滚动都很顺，没出现过卡顿。

**Air（$89/月，85折后 $75.65）——多服务并行、Nextcloud 全家桶**

4 核 8GB / 80GB / 2TB / 1Gbps。从 Air 开始 CPU 上到 4 核，EPYC 7773X 的 4 个 vCPU 应付多容器并发就从容多了。如果你要同时跑 Nextcloud + Vaultwarden + Gitea + Jellyfin 这种"全家桶"组合，Air 是性价比甜点。2TB 流量对个人自托管来说基本用不完。

**Pro（$169/月，85折后 $143.65）——Windows 应用、企业级 API**

8 核 16GB / 100GB / 5TB / 3Gbps，并且标注 **Windows-ready ⊞**。这是 JPN Pulse 里第一个明确支持 Windows 的套餐。如果你要跑 Windows Server、.NET 应用、Windows 版 ERP 系统，或者要做 Windows 远程桌面，Pro 是起步线。3Gbps 端口 + 5TB 流量，扛中型电商站点或企业 API 后端都没问题。

**Ultra（$338/月，85折后 $287.30）——重负载、多租户托管**

12 核 32GB / 300GB / 10TB / 3Gbps，同样 Windows-ready。这是 JPN Pulse 的顶配，定位就是"premium VPS"。如果你要给多个客户做托管、跑大型数据库、做视频转码中转，或者就是单纯想要"配置拉满不留遗憾"，Ultra 是终点。10TB 流量在 JPN Pulse 里也是独一份。

## 三、CN2 / 9929 / CMIN2 三网优化，到底优化了啥

这块是 JPN Pulse 最核心的卖点，也是最容易踩坑的地方，得多说几句。

很多人搜"JPN Pulse VPS"的时候，其实真正想问的是："你说的三网优化，跟我花十几美元买的普通日本 VPS 到底有啥区别？"

区别在路由。普通日本 VPS 走的是 China Telecom 的 163 骨干网，这是公网主干，晚高峰一拥堵就完蛋，丢包率能飙到 5%-15%。而 GoMami 的 JPN Pulse 走的是三条精品线路：

- **CN2 GIA**：中国电信的精品骨干网，比 163 骨干拥堵轻得多，电信用户的首选
- **AS9929**：中国联通的精品国际线路，晚高峰拥堵更轻，吞吐更稳
- **CMIN2**：中国移动国际网络二代，移动用户的 newer 路由，持续性能扎实

GoMami 的"China Mainland Optimized Pro"策略是智能调度——电信用户走 CN2，联通用户走 9929，移动用户走 CMIN2。这意味着深圳的电信用户、上海的联通用户、北京的移动用户，都能拿到低延迟的连接，而不是只优化一个运营商就敢叫"三网"。

实测数据方面，社区有人跑过 DigVPS 测评站的 JPN Pulse 测速：电信 995 Mbps、移动 788 Mbps、联通 975 Mbps，晚高峰能稳定在 200-300 Mbps。这个数据在"号称 1Gbps"的 VPS 里属于相当能打的了——很多便宜 VPS 标 1Gbps，晚高峰实际跑不到 50Mbps。

GoMami 官方标注的大陆 RTT（往返延迟）低于 50ms，日本到大陆这个数字属于优秀水准。如果你需要自己验证，可以用他们的 Looking Glass（lg.gomami.io）跑 ping、traceroute、speedtest，下单前就能看个明白。

## 四、Hello Japan 85折 + GOMAMI365 8折，优惠码怎么用最划算

GoMami 目前公开的有效优惠码我整理了两个，都跟 JPN Pulse 直接相关：

**1. `Hello Japan`——JPN Pulse 专属 85折**

这个码专门针对 JPN Pulse 系列，月付周期就能用，85折（原价 × 0.85）。算下来：

- Nano：$29 → $24.65/月
- Mini：$49 → $41.65/月
- Air：$89 → $75.65/月
- Pro：$169 → $143.65/月
- Ultra：$338 → $287.30/月

**2. `GOMAMI365`——全场循环 8折**

这个码适用范围更广，Turin、Peak X5、Pulse 全系列都能用，而且是**循环折扣**（每次续费都打折，不是只打首月）。8折 = 原价 × 0.8。

拿 Mini 举例：

- 用 `Hello Japan`（85折）：$49 × 0.85 = **$41.65/月**
- 用 `GOMAMI365`（8折）：$49 × 0.8 = **$39.2/月**

看出来了吧——`GOMAMI365` 的 8折（0.8）比 `Hello Japan` 的 85折（0.85）更便宜，而且是循环续费都打折。所以如果你确定要长期用，**JPN Pulse 也应该优先用 `GOMAMI365`**，而不是被"Hello Japan 专属"这个名头误导。

> 小提示：两个码不能叠加，只能二选一。算清楚再下单。

## 五、JPN Pulse 适合谁，不适合谁

聊到这，得说点实在的，免得你买完发现不对路。

**适合的场景：**

- 国内用户访问的网站、API、中转节点（CN2/9929/CMIN2 三网同时优化）
- 自托管 FoundryVTT 跑团服务器、Bitwarden/Vaultwarden 密码管理器
- CS2、Minecraft 等游戏服务器（EPYC 7773X 单核够强 + 600Gbps DDoS 防护）
- Windows 应用、.NET 后端（Pro/Ultra 套餐 Windows-ready）
- 企业级 API、电商后端（Pro 套餐 5TB 流量 + 3Gbps 端口）

**不太适合的场景：**

- 纯海外用户、不涉及大陆访问——那 RackNerd、Contabo 这种大厂更便宜
- 极致预算敏感、月预算 10 美元以下——GoMami 不打价格战，Nano 85折后 $24.65 已经是底线
- 需要超大流量、做视频 CDN 分发——10TB 的 Ultra 也撑不住大规模分发

GoMami 官方自己也说过，他们"not competing in the budget VPS space"（不在廉价 VPS 赛道竞争）。你买 JPN Pulse，付的钱买的是：晚高峰不降速的三网路由、AMD EPYC 而不是回收 Xeon、600Gbps DDoS 防护、24 小时无理由退款。这些加起来，才是 $29-$338 这个价格区间的意义。

## 六、下单前必看的几个细节

**1. 24 小时无理由退款**

所有套餐支持 24 小时内无条件退款。这是 GoMami 给的"试错窗口"——你下单后跑一天自己的 benchmark，看路由、看延迟、看晚高峰，不满意直接退，钱原路返回。这个政策对 JPN Pulse 这种"线路党"产品特别重要，因为路由体验跟你所在的城市、运营商强相关，别人测得好不代表你测得好，自己跑一遍最靠谱。

> 注意几个退款红线：24 小时内流量超过 10GB 不退、被 DDoS 攻击不退、有欺诈行为不退。正常自用测试不会踩这些。

**2. 流量超限会限速到 20KB/s**

这是 FAQ 里写明的——流量用完后，带宽会被限到 20 KB/s 直到下个计费周期。所以选套餐时流量要留余量，别卡着上限买。个人自托管 500GB（Nano）通常够用，跑团服务器建议从 Mini 的 1TB 起步。

**3. Windows 支持只在 Pro 和 Ultra**

Nano、Mini、Air 默认是 Linux 系统。要跑 Windows Server、Windows 应用，必须上 Pro（$169）或 Ultra（$338），这两个套餐标注了 "Windows-ready ⊞"。

**4. 支付方式**

GoMami 支持 PayPal 等主流支付方式，IP Push Service（IP 转移服务）也有。具体支付渠道以下单页面显示为准。

**5. IP Transit 与自定义路由**

如果你有 BGP 自治域、想做 IP Transit 对接，GoMami 也支持，需要联系 support@gomami.io 沟通细节。

## 七、我的选购建议：三句话总结

写到这，文章有点长了，给你三句话收个尾：

- **个人自托管尝鲜**：从 👉 [JPN Pulse Nano](https://gomami.io/aff.php?aff=415&pid=jpnpulsenano) 起步，$24.65/月（85折后），跑 Vaultwarden + 小 Docker 够用，不满意 24 小时退
- **FoundryVTT 跑团 / 中型应用**：选 👉 [JPN Pulse Mini](https://gomami.io/aff.php?aff=415&pid=jpnpulsemini)，$41.65/月（85折后），1.5Gbps 端口 + 1TB 流量是甜点
- **Windows 应用 / 企业 API**：直接上 👉 [JPN Pulse Pro](https://gomami.io/aff.php?aff=415&pid=jpnpulsepro)，$143.65/月（85折后），Windows-ready + 3Gbps + 5TB

如果确定长期用、想省更多，记得把 `Hello Japan` 换成 `GOMAMI365`（循环 8折），Mini 能压到 $39.2/月，比 85折还便宜一点。

最后一句实在话：JPN Pulse 不是最便宜的日本 VPS，但它把"中国大陆访问优化"这件事做实了——三网真优化、晚高峰不降速、AMD EPYC 不缩水、600Gbps DDoS 不虚标。如果你折腾的东西跟国内用户访问有关，它值得你用 24 小时退款窗口亲自测一遍。测完觉得不行，钱退回来，你啥也没损失；测完觉得行，那你就找到了一个能长期托付的日本机房。

👉 [去 GoMami JPN Pulse 官方页面看看](https://gomami.io/aff.php?aff=415&pid=jpnpulse)
