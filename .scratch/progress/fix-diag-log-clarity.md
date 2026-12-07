分支名: fix/diag-log-clarity
负责人: dev
状态: review

当前子任务: 日志文本修正 (a) fill 无快照时 fill_empty / fill_below_avg 输出 -1、(b) 日志字段 edge 改名 net_evidence=。
下一步: 交验收；不运行实测、不碰用户进程
卡点: 无

不做: 改分类逻辑、改阈值、增删类别、运行 build-vs 产物、碰用户进程、读写 %APPDATA%

======================================================================
(a) fill_empty / fill_below_avg 的「无数据」约定
======================================================================
问题：无 fill 快照时 fill 打印 -1%（无数据），但因为 fillSnap 默认 0，
      fillNearEmpty（0 < 0.05）与 fillBelowAvg（0 < fillAvg*ratio）都为真，
      日志会同时打印 fill_empty=1 / fill_below_avg=1，自相矛盾。

做法：只改打印，不改任何判定表达式。
- 分类器三个布尔量与原来逐字相同：
      const bool fillNearEmpty = fillSnap < NETDIAG_FILL_NEAR_EMPTY;
      const bool fillBelowAvg  = fillAvg > 0.05f && fillSnap < fillAvg * NETDIAG_FILL_COLLAPSE_RATIO;
      const bool fillCollapsed = fillFresh && (fillNearEmpty || fillBelowAvg);
      const bool fillFull      = fillFresh && fillSnap >= NETDIAG_FILL_FULL_MIN;
  它们继续原样参与 DEVICE-XRUN > NETWORK-BURST > LOCAL-FULL > LOCAL-CONSUMER > OTHER
  的 first-match-wins 判定，所以分类结果与修改前完全一致。
- 打印处新增两个仅用于输出的局部值：
      const int fillEmptyOut    = fillFresh ? (int) fillNearEmpty : -1;
      const int fillBelowAvgOut = fillFresh ? (int) fillBelowAvg  : -1;
  即「没有快照 → -1（未知）」，与 fill=-1% 的约定一致。
- fill_collapsed 仍按原值打印 0：它的定义本身含 fillFresh 之与，无快照时确实是
  「未崩塌」= 0，不存在矛盾，故不改成 -1。
- fill_full 同理（含 fillFresh），无快照时 0 是真值。

分类不变的依据：被改的只有 diag 字符串的构造，分类布尔量的表达式、阈值常量、
if/else 链顺序一个字符都没动；新增的两个 int 只出现在 diag << ... 里。

======================================================================
(b) evidence= → net_evidence=
======================================================================
- 输出字段改名：`" net_evidence=" << netEvidenceStr`（原 `" evidence=" << evidence`）。
- 局部变量一并改名 evidence → netEvidenceStr（只在本函数内，纯可读性）。
- 分类器上方长注释里提到 evidence= 的那句同步改为 net_evidence=。
- 语义未动：取值仍是 ping_sd / resent / both / none，仍只表示「哪个信号支撑
  NETWORK-BURST」，仍只在日志闸内计算与输出。
- grep 全仓 `evidence=`（排除 .scratch）：改动后源码中只剩分类器注释的一处
  `net_evidence=` 与输出的一处 `net_evidence=`，没有别的 evidence= 输出点。

======================================================================
改动文件
======================================================================
Source/SonobusPluginProcessor.cpp  （仅此一个源文件，.h 未改）
构建：cmake --build build-vs --config Release → exit 0
本次修改文件无新增警告；全量警告均为仓库原有（RandomSentenceGenerator.h 的 C4819、
ConnectView/ChannelGroupsView/PeersContainerView 的 C4068、<numeric> 的 C4244）。

最近 commit: 待填
更新时间: 2026-12-08
