---
title: 分佈式必讀經典書籍
category: 計算機書籍
icon: "distributed-network"
---

## 《深入理解分佈式系統》

![](https://oss.javaguide.cn/github/javaguide/books/deep-understanding-of-distributed-system.png)

**[《深入理解分佈式系統》](https://book.douban.com/subject/35794814/)** 是 2022 年出版的一本分佈式中文原創書籍，主要講的是分佈式領域的基本概念、常見挑戰以及共識算法。

作者用了大量篇幅來介紹分佈式領域中非常重要的共識算法，並且還會基於 Go 語言帶着你從零實現了一個共識算法的鼻祖 Paxos 算法。

實話說，我還沒有開始看這本書。但是！這本書的作者的博客上的分佈式相關的文章我幾乎每一篇都認真看過。作者從 2019 年開始構思《深入理解分佈式系統》，2020 年開始動筆，花了接近兩年的時間才最終交稿。

![](https://oss.javaguide.cn/github/javaguide/books/image-20220706121952258.png)

作者專門寫了一篇文章來介紹這本書的背後的故事，感興趣的小夥伴可以自行查閱：<https://zhuanlan.zhihu.com/p/487534882> 。

最後，放上這本書的代碼倉庫和勘誤地址：<https://github.com/tangwz/DistSysDeepDive> 。

## 《數據密集型應用系統設計》

![](https://oss.javaguide.cn/github/javaguide/books/ddia.png)

強推一波 **[《Designing Data-Intensive Application》](https://book.douban.com/subject/30329536/)** （DDIA，數據密集型應用系統設計），值得讀很多遍！豆瓣有接近 90% 的人看了這本書之後給了五星好評。

這本書主要講了分佈式數據庫、數據分區、事務、分佈式系統等內容。

書中介紹的大部分概念你可能之前都聽過，但是在看了書中的內容之後，你可能會豁然開朗：“哇塞！原來是這樣的啊！這不是某技術的原理麼？”。

這本書我之前專門寫過知乎回答介紹和推薦，沒看過的朋友可以看看：[有哪些你看了以後大呼過癮的編程書？](https://www.zhihu.com/question/50408698/answer/2278198495) 。另外，如果你在閱讀這本書的時候感覺難度比較大，很多地方讀不懂的話，我這裏推薦一下《深入理解分佈式系統》作者寫的[《DDIA 逐章精讀》小冊](https://ddia.qtmuniao.com)。

## 《深入理解分佈式事務》

![](https://oss.javaguide.cn/github/javaguide/books/In-depth-understanding-of-distributed-transactions-xiaoyu.png)

**[《深入理解分佈式事務》](https://book.douban.com/subject/35626925/)** 這本書的其中一位作者是 Apache ShenYu（incubating）網關創始人、Hmily、RainCat、Myth 等分佈式事務框架的創始人。

學習分佈式事務的時候，可以參考一下這本書。雖有一些小錯誤以及邏輯不通順的地方，但對於各種分佈式事務解決方案的介紹，總體來說還是不錯的。

## 《從 Paxos 到 Zookeeper》

![](https://oss.javaguide.cn/github/javaguide/books/image-20211216161350118.png)

**[《從 Paxos 到 Zookeeper》](https://book.douban.com/subject/26292004/)** 是一本帶你入門分佈式理論的好書。這本書主要介紹幾種典型的分佈式一致性協議，以及解決分佈式一致性問題的思路，其中重點講解了 Paxos 和 ZAB 協議。

PS：Zookeeper 現在用的不多，可以不用重點學習，但 Paxos 和 ZAB 協議還是非常值得深入研究的。

## 《深入理解分佈式共識算法》

![](https://oss.javaguide.cn/github/javaguide/books/deep-dive-into-distributed-consensus-algorithms.png)

**[《深入理解分佈式共識算法》](https://book.douban.com/subject/36335459/)** 詳細剖析了 Paxos、Raft、Zab 等主流分佈式共識算法的核心原理和實現細節。如果你想要了解分佈式共識算法的話，不妨參考一下這本書的總結。

## 《微服務架構設計模式》

![](https://oss.javaguide.cn/github/javaguide/books/microservices-patterns.png)

**[《微服務架構設計模式》](https://book.douban.com/subject/33425123/)** 的作者 Chris Richardson 被評爲世界十大軟件架構師之一、微服務架構先驅。這本書彙集了 44 個經過實踐驗證的架構設計模式，這些模式用來解決諸如服務拆分、事務管理、查詢和跨服務通信等難題。書中的內容不僅理論紮實，還通過豐富的 Java 代碼示例，引導讀者一步步掌握開發和部署生產級別的微服務架構應用。

## 《鳳凰架構》

![](https://oss.javaguide.cn/github/javaguide/books/f5bec14d3b404ac4b041d723153658b5.png)

**[《鳳凰架構》](https://book.douban.com/subject/35492898/)** 這本書是周志明老師多年架構和研發經驗的總結，內容非常乾貨，深度與廣度並存，理論結合實踐！

正如書名的副標題“構建可靠的大型分佈式系統”所說的那樣，這本書的主要內容就是講：“如何構建一套可靠的分佈式大型軟件系統” ，涵蓋了下面這些方面的內容：

- 軟件架構從單體到微服務再到無服務的演進之路。
- 架構師應該在架構設計時應該注意哪些問題，有哪些比較好的實踐。
- 分佈式的基石比如常見的分佈式共識算法 Paxos、Multi Paxos。
- 不可變基礎設施比如虛擬化容器、服務網格。
- 向微服務邁進的避坑指南。

這本書我推薦過很多次了。詳見歷史文章：

- [周志明老師的又一神書！發現寶藏！](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247505254&idx=1&sn=04faf3093d6002354f06fffbfc2954e0&chksm=cea19aadf9d613bbba7ed0e02ccc4a9ef3a30f4d83530e7ad319c2cc69cd1770e43d1d470046&scene=178&cur_album_id=1646812382221926401#rd)
- [Java 領域的又一神書！周志明老師 YYDS！](https://mp.weixin.qq.com/s/9nbzfZGAWM9_qIMp1r6uUQ)

## 其他

- [《分佈式系統 : 概念與設計》](https://book.douban.com/subject/21624776/)：偏教材類型，內容全而無趣，可作爲參考書籍；
- [《分佈式架構原理與實踐》](https://book.douban.com/subject/35689350/)：2021 年出版的，沒什麼熱度，我也還沒看過。
