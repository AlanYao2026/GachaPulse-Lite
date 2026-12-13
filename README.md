# 号脉 · 星签｜原神抽卡小占卜工具  /  GachaPulse Lite

《号脉·星签》是一款给原神玩家抽卡用的小占卜工具。选一个 UID，摇醒签筒边的小星星，看看今天几点、去提瓦特哪里祈愿。**仅供娱乐，不改变抽卡概率。**

[下载 Windows x64 版 · Download](https://github.com/AlanYao2026/GachaPulse-Lite/releases/latest) · 免费 · 中文 / EN

<img src="images/cup.png" width="32%" alt="选择演示 UID 起签"> <img src="images/spark.png" width="32%" alt="鸣笛入梦，至冬堡列车总站"> <img src="images/lesson.png" width="32%" alt="六步推演中的第四步">

## 第一次玩，跟着这三张图走

1. **下载并打开。** 点上方「下载 Windows x64 版」，在 **Assets** 里选 **GachaPulse-Lite-v0.2.0-win-x64.zip**。页面里的 Source code 只有介绍和图片。右键 ZIP 选「全部解压」，打开文件夹，双击 **号脉.exe**。保留同目录的 DLL 和 licenses。
2. **左图 · 选个号。** 直接点签筒下方的 UID 就会摇签。有好几个号，先点右侧人像核对完整数字。列表里没有自己的号，也可以点人像手填游戏 UID。无需登录游戏，别填密码或验证码。
3. **中图 · 看时间和地点。** 等小星星送签，看签名下面一行。图里的「17:34:22 · 至冬堡 · 列车总站站台」就是建议按电脑本地时间，去游戏里的至冬堡列车总站站台。留意签上日期，有时会排到明天。工具不会替你操作游戏，看看签文也能玩，不必真的抽卡。
4. **右图 · 看懂这支签。** 点飞出来的竹签读解签文字，再点右侧书本，按「下一步」看六步推演。圆箭头可以重播动画，EN 切换英文。

还没抽签也能点书本，试解一道小题 **「数到五，门去哪儿了？」**

**打不开怎么办？** 先确认已完整解压，程序与 DLL 在同一目录。仅支持 Windows x64，运行需要 .NET Framework 4.8 和 Edge WebView2 Runtime。程序未签名，Windows 可能提示发布者未知。可用发行页的 SHA256SUMS.txt 核对下载包。

## 签是怎么算的

程序按电脑本地时间排时家奇门转盘。UID 和签上日期决定宫位，程序再给候选时刻打分。8 个地区共 48 个地点，按 UID 排序，每天一站。每处两支签，48 天后再来，会遇见另一个故事。若你深夜已抽到明日签，第二天再摇仍是同一支。当天没有合适的剩余时刻，就看明天。地点与打分是自创的娱乐玩法，细节见包内《玩法说明》。

## 账号和隐私

在本机查找原神 UidInfo.txt 和 BeyondLocal 存档目录里的 UID 线索。列表可能包含以前的账号，也可能有遗漏。只有选中的 UID 参与起签。无需登录游戏、提供密码或导入抽卡记录。签筒不上传 UID，不保存选择和签文。WebView2 会在本机建立运行目录。

免费使用，支持中英文，盘面保留中文术语。

原神非官方同人小工具。仅供娱乐，不改变祈愿概率。

## GachaPulse Lite · Genshin Impact Wish Fortune Teller

A playful fortune teller for Genshin Impact wishes. Visit 48 locations across 8 regions with two stories per stop, including Snezhnaya and Nod-Krai. Pick a UID to draw a lucky time and an in-game location.

Under Releases → Assets, pick **GachaPulse-Lite-v0.2.0-win-x64.zip**. Extract all files and run **号脉.exe**. Choose **EN** for English. Pick a local UID or enter one via the profile icon. Read the date, local time and in-game location under the slip. The tool never controls your game. Tap the slip to read it, or open the book for a six-step walkthrough. Chart notation stays in Chinese.

Requires .NET Framework 4.8 and the Edge WebView2 Runtime. The executable is unsigned. No game login or wish history is needed. UID matching and calculations run locally. This unofficial fan project is for fun and does not affect wish odds.

