---
title: Paxos 算法詳解
category: 分佈式
tag:
  - 分佈式協議&算法
  - 共識算法
---

## 背景

Paxos 算法是 Leslie Lamport（[萊斯利·蘭伯特](https://zh.wikipedia.org/wiki/萊斯利·蘭伯特)）在 **1990** 年提出了一種分佈式系統 **共識** 算法。這也是第一個被證明完備的共識算法（前提是不存在拜占庭將軍問題，也就是沒有惡意節點）。

爲了介紹 Paxos 算法，蘭伯特專門寫了一篇幽默風趣的論文。在這篇論文中，他虛擬了一個叫做 Paxos 的希臘城邦來更形象化地介紹 Paxos 算法。

不過，審稿人並不認可這篇論文的幽默。於是，他們就給蘭伯特說：“如果你想要成功發表這篇論文的話，必須刪除所有 Paxos 相關的故事背景”。蘭伯特一聽就不開心了：“我憑什麼修改啊，你們這些審稿人就是缺乏幽默細胞，發不了就不發了唄！”。

於是乎，提出 Paxos 算法的那篇論文在當時並沒有被成功發表。

直到 1998 年，系統研究中心 (Systems Research Center，SRC）的兩個技術研究員需要找一些合適的分佈式算法來服務他們正在構建的分佈式系統，Paxos 算法剛好可以解決他們的部分需求。因此，蘭伯特就把論文發給了他們。在看了論文之後，這倆大佬覺得論文還是挺不錯的。於是，蘭伯特在 **1998** 年重新發表論文 [《The Part-Time Parliament》](http://lamport.azurewebsites.net/pubs/lamport-paxos.pdf)。

論文發表之後，各路學者直呼看不懂，言語中還略顯調侃之意。這誰忍得了，在 **2001** 年的時候，蘭伯特專門又寫了一篇 [《Paxos Made Simple》](http://lamport.azurewebsites.net/pubs/paxos-simple.pdf) 的論文來簡化對 Paxos 的介紹，主要講述兩階段共識協議部分，順便還不忘嘲諷一下這羣學者。

《Paxos Made Simple》這篇論文就 14 頁，相比於 《The Part-Time Parliament》的 33 頁精簡了不少。最關鍵的是這篇論文的摘要就一句話：

![](./images/paxos/paxos-made-simple.png)

> The Paxos algorithm, when presented in plain English, is very simple.

翻譯過來的意思大概就是：當我用無修飾的英文來描述時，Paxos 算法真心簡單！

有沒有感覺到來自蘭伯特大佬滿滿地嘲諷的味道？

## 介紹

Paxos 算法是第一個被證明完備的分佈式系統共識算法。共識算法的作用是讓分佈式系統中的多個節點之間對某個提案（Proposal）達成一致的看法。提案的含義在分佈式系統中十分寬泛，像哪一個節點是 Leader 節點、多個事件發生的順序等等都可以是一個提案。

蘭伯特當時提出的 Paxos 算法主要包含 2 個部分:

- **Basic Paxos 算法**：描述的是多節點之間如何就某個值(提案 Value)達成共識。
- **Multi-Paxos 思想**：描述的是執行多個 Basic Paxos 實例，就一系列值達成共識。Multi-Paxos 說白了就是執行多次 Basic Paxos ，核心還是 Basic Paxos 。

由於 Paxos 算法在國際上被公認的非常難以理解和實現，因此不斷有人嘗試簡化這一算法。到了 2013 年才誕生了一個比 Paxos 算法更易理解和實現的共識算法—[Raft 算法](https://javaguide.cn/distributed-system/theorem&algorithm&protocol/raft-algorithm.html) 。更具體點來說，Raft 是 Multi-Paxos 的一個變種，其簡化了 Multi-Paxos 的思想，變得更容易被理解以及工程實現。

針對沒有惡意節點的情況，除了 Raft 算法之外，當前最常用的一些共識算法比如 **ZAB 協議**、 **Fast Paxos** 算法都是基於 Paxos 算法改進的。

針對存在惡意節點的情況，一般使用的是 **工作量證明（POW，Proof-of-Work）**、 **權益證明（PoS，Proof-of-Stake ）** 等共識算法。這類共識算法最典型的應用就是區塊鏈，就比如說前段時間以太坊官方宣佈其共識機制正在從工作量證明(PoW)轉變爲權益證明(PoS)。

區塊鏈系統使用的共識算法需要解決的核心問題是 **拜占庭將軍問題** ，這和我們日常接觸到的 ZooKeeper、Etcd、Consul 等分佈式中間件不太一樣。

下面我們來對 Paxos 算法的定義做一個總結：

- Paxos 算法是蘭伯特在 **1990** 年提出了一種分佈式系統共識算法。
- 蘭伯特當時提出的 Paxos 算法主要包含 2 個部分: Basic Paxos 算法和 Multi-Paxos 思想。
- Raft 算法、ZAB 協議、 Fast Paxos 算法都是基於 Paxos 算法改進而來。

## Basic Paxos 算法

Basic Paxos 中存在 3 個重要的角色：

1. **提議者（Proposer）**：也可以叫做協調者（coordinator），提議者負責接受客戶端的請求併發起提案。提案信息通常包括提案編號 (Proposal ID) 和提議的值 (Value)。
2. **接受者（Acceptor）**：也可以叫做投票員（voter），負責對提議者的提案進行投票，同時需要記住自己的投票歷史；
3. **學習者（Learner）**：如果有超過半數接受者就某個提議達成了共識，那麼學習者就需要接受這個提議，並就該提議作出運算，然後將運算結果返回給客戶端。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/up-890fa3212e8bf72886a595a34654918486c.png)

爲了減少實現該算法所需的節點數，一個節點可以身兼多個角色。並且，一個提案被選定需要被半數以上的 Acceptor 接受。這樣的話，Basic Paxos 算法還具備容錯性，在少於一半的節點出現故障時，集羣仍能正常工作。

## Multi Paxos 思想

Basic Paxos 算法的僅能就單個值達成共識，爲了能夠對一系列的值達成共識，我們需要用到 Multi Paxos 思想。

⚠️**注意**：Multi-Paxos 只是一種思想，這種思想的核心就是通過多個 Basic Paxos 實例就一系列值達成共識。也就是說，Basic Paxos 是 Multi-Paxos 思想的核心，Multi-Paxos 就是多執行幾次 Basic Paxos。

由於蘭伯特提到的 Multi-Paxos 思想缺少代碼實現的必要細節(比如怎麼選舉領導者)，所以在理解和實現上比較困難。

不過，也不需要擔心，我們並不需要自己實現基於 Multi-Paxos 思想的共識算法，業界已經有了比較出名的實現。像 Raft 算法就是 Multi-Paxos 的一個變種，其簡化了 Multi-Paxos 的思想，變得更容易被理解以及工程實現，實際項目中可以優先考慮 Raft 算法。

## 參考

- <https://zh.wikipedia.org/wiki/Paxos>
- 分佈式系統中的一致性與共識算法：<http://www.xuyasong.com/?p=1970>

<!-- @include: @article-footer.snippet.md -->
