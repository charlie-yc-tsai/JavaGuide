---
title: JVM線上問題排查和性能調優案例
category: Java
tag:
  - JVM
head:
  - - meta
    - name: keywords
      content: JVM 實戰,線上排查,性能調優,內存分析,GC 優化,工具
  - - meta
    - name: description
      content: 彙集 JVM 在生產中的問題排查與優化案例，涵蓋內存與 GC、工具使用等。
---

JVM 線上問題排查和性能調優也是面試常問的一個問題，尤其是社招中大廠的面試。

這篇文章，我會分享一些我看到的相關的案例。

下面是正文。

[一次線上 OOM 問題分析 - 艾小仙 - 2023](https://juejin.cn/post/7205141492264976445)

- **現象**：線上某個服務有接口非常慢，通過監控鏈路查看發現，中間的 GAP 時間非常大，實際接口並沒有消耗很多時間，並且在那段時間裏有很多這樣的請求。
- **分析**：使用 JDK 自帶的`jvisualvm`分析 dump 文件(MAT 也能分析)。
- **建議**：對於 SQL 語句，如果監測到沒有`where`條件的全表查詢應該默認增加一個合適的`limit`作爲限制，防止這種問題拖垮整個系統
- **資料**：[實戰案例：記一次 dump 文件分析歷程轉載 - HeapDump - 2022](https://heapdump.cn/article/3489050)。

[生產事故-記一次特殊的 OOM 排查 - 程語有云 - 2023](https://www.cnblogs.com/mylibs/p/production-accident-0002.html)

- **現象**：網絡沒有問題的情況下，系統某開放接口從 2023 年 3 月 10 日 14 時許開始無法訪問和使用。
- **臨時解決辦法**：緊急回滾至上一穩定版本。
- **分析**：使用 MAT (Memory Analyzer Tool)工具分析 dump 文件。
- **建議**：正常情況下，`-Xmn`參數（控制 Young 區的大小）總是應當小於`-Xmx`參數（控制堆內存的最大大小），否則就會觸發 OOM 錯誤。
- **資料**：[最重要的 JVM 參數總結 - JavaGuide - 2023](https://javaguide.cn/java/jvm/jvm-parameters-intro.html)

[一次大量 JVM Native 內存泄露的排查分析（64M 問題） - 掘金 - 2022](https://juejin.cn/post/7078624931826794503)

- **現象**：線上項目剛啓動完使用 top 命令查看 RES 佔用了超過 1.5G。
- **分析**：整個分析流程用到了較多工作，可以跟着作者思路一步一步來，值得學習借鑑。
- **建議**：遠離 Hibernate。
- **資料**：[Linux top 命令裏的內存相關字段（VIRT, RES, SHR, CODE, DATA）](https://liam.page/2020/07/17/memory-stat-in-TOP/)

[YGC 問題排查，又讓我漲姿勢了！ - IT 人的職場進階 - 2021](https://www.heapdump.cn/article/1661497)

- **現象**：廣告服務在新版本上線後，收到了大量的服務超時告警。
- **分析**：使用 MAT (Memory Analyzer Tool) 工具分析 dump 文件。
- **建議**：學會 YGC（Young GC） 問題的排查思路，掌握 YGC 的相關知識點。

[聽說 JVM 性能優化很難？今天我小試了一把！ - 陳樹義 - 2021](https://shuyi.tech/archives/have-a-try-in-jvm-combat)

通過觀察 GC 頻率和停頓時間，來進行 JVM 內存空間調整，使其達到最合理的狀態。調整過程記得小步快跑，避免內存劇烈波動影響線上服務。 這其實是最爲簡單的一種 JVM 性能調優方式了，可以算是粗調吧。

[你們要的線上 GC 問題案例來啦 - 編了個程 - 2021](https://mp.weixin.qq.com/s/df1uxHWUXzhErxW1sZ6OvQ)

- **案例 1**：使用 guava cache 的時候，沒有設置最大緩存數量和弱引用，導致頻繁觸發 Young GC
- **案例 2**： 對於一個查詢和排序分頁的 SQL，同時這個 SQL 需要 join 多張表，在分庫分表下，直接調用 SQL 性能很差。於是，查單表，再在內存排序分頁，用了一個 List 來保存數據，而有些數據量大，造成了這個現象。

[Java 中 9 種常見的 CMS GC 問題分析與解決 - 美團技術團 - 2020](https://tech.meituan.com/2020/11/12/java-9-cms-gc.html)

這篇文章共 2w+ 字，詳細介紹了 GC 基礎，總結了 CMS GC 的一些常見問題分析與解決辦法。

[給祖傳系統做了點 GC 調優，暫停時間降低了 90% - 京東雲技術團隊 - 2023](https://juejin.cn/post/7311623433817571365)

這篇文章提到了一個在規則引擎系統中遇到的 GC（垃圾回收）問題，主要表現爲系統在啓動後發生了一次較長的 Young GC（年輕代垃圾回收）導致性能下降。經過分析，問題的核心在於動態對象年齡判定機制，它導致了過早的對象晉升，引起了長時間的垃圾回收。

<!-- @include: @article-footer.snippet.md -->
