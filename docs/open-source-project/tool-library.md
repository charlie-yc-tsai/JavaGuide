---
title: Java 優質開源工具類
category: 開源項目
icon: codelibrary-fill
---

## 代碼質量

- [Lombok](https://github.com/rzwitserloot/lombok) :一個能夠簡化 Java 代碼的強大工具庫。通過使用 Lombok 的註解，我們可以自動生成常用的代碼邏輯，例如 `getter`、`setter`、`equals`、`hashCode`、`toString` 方法，以及構造器、日誌變量等內容。
- [Guava](https://github.com/google/guava "guava")： Google 開發的一組功能強大的核心庫，擴展了 Java 的標準庫功能。它提供了許多有用的工具類和集合類型，例如 `Multimap`（多值映射）、`Multiset`（多重集合）、`BiMap`（雙向映射）和不可變集合，此外還包含圖形處理庫和併發工具。Guava 還支持 I/O 操作、哈希算法、字符串處理、緩存等多種實用功能。
- [Hutool](https://github.com/looly/hutool "hutool") : 一個全面且用戶友好的 Java 工具庫，旨在通過最小的依賴簡化開發任務。它封裝了許多實用的功能，例如文件操作、緩存、加密/解密、日誌、文件操作。

## 問題排查和性能優化

- [Arthas](https://github.com/alibaba/arthas "arthas")：Alibaba 開源的 Java 診斷工具，可以實時監控和診斷 Java 應用程序。它提供了豐富的命令和功能，用於分析應用程序的性能問題，包括啓動過程中的資源消耗和加載時間。
- [Async Profiler](https://github.com/async-profiler/async-profiler)：低開銷的異步 Java 性能分析工具，用於收集和分析應用程序的性能數據。
- [Spring Boot Startup Report](https://github.com/maciejwalkowiak/spring-boot-startup-report)：用於生成 Spring Boot 應用程序啓動報告的工具。它可以提供詳細的啓動過程信息，包括每個 bean 的加載時間、自動配置的耗時等，幫助你分析和優化啓動過程。
- [Spring Startup Analyzer](https://github.com/linyimin0812/spring-startup-analyzer/blob/main/README_ZH.md)：採集 Spring 應用啓動過程數據，生成交互式分析報告(HTML)，用於分析 Spring 應用啓動卡點，支持 Spring Bean 異步初始化，減少優化 Spring 應用啓動時間。UI 參考[Spring Boot Startup Report](https://github.com/maciejwalkowiak/spring-boot-startup-report)實現。

## 文檔處理

### 文檔解析

- [Tika](https://github.com/apache/tika)：Apache Tika 工具包能夠檢測並提取來自超過一千種不同文件類型（如 PPT、XLS 和 PDF）的元數據和文本內容。

### Excel

- [EasyExcel](https://github.com/alibaba/easyexcel) :快速、簡單避免 OOM 的 Java 處理 Excel 工具。不過，這個個項目不再維護，遷移至了 [FastExcel](https://github.com/fast-excel/fastexcel)。
- [Excel Spring Boot Starter](https://github.com/pig-mesh/excel-spring-boot-starter)：基於 FastExcel 實現的 Spring Boot Starter，用於簡化 Excel 的讀寫操作。
- [Excel Streaming Reader](https://github.com/monitorjbl/excel-streaming-reader)：Excel 流式代碼風格讀取工具（只支持讀取 XLSX 文件），基於 Apache POI 封裝，同時保留標準 POI API 的語法。
- [MyExcel](https://github.com/liaochong/myexcel)：一個集導入、導出、加密 Excel 等多項功能的工具包。

### Word

- [poi-tl](https://github.com/Sayi/poi-tl)：基於 Apache POI 的 Word 模板引擎，可以根據 Word 模板和數據生成 Word 文檔，所見即所得！

### JSON

- [JsonPath](https://github.com/json-path/JsonPath)：處理 JSON 數據的工具庫。

### PDF

對於簡單的 PDF 創建需求，OpenPDF 是一個不錯的選擇，它開源免費，API 簡單易用。對於需要解析、轉換和提取文本等操作的複雜場景，可以選擇 Apache PDFBox。當然了，複雜場景如果不介意 LGPL 許可也可以選擇 iText。

- [x-easypdf](https://gitee.com/dromara/x-easypdf)：一個用搭積木的方式構建 PDF 的框架（基於 pdfbox/fop），支持 PDF 導出和編輯，適合簡單的 PDF 文檔生成場景。
- [iText](https://github.com/itext/itext7)：一個用於創建、編輯和增強 PDF 文檔的 Java 庫。iText 7 社區版採用 AGPL 許可證，如果你的項目是閉源商業項目，需要購買商業許可證。 iText 5 仍然是 LGPL 許可，可以免費用於商業用途，但已經停止維護。
- [OpenPDF](https://github.com/LibrePDF/OpenPDF)：完全開源免費 (LGPL/MPL 雙重許可)，基於 iText 的一個分支，可以作爲 iText 的替代品，簡單易用，但功能相比於 iText 更少一些（對於大多數場景已經足夠）。
- [Apache PDFBox](https://github.com/apache/pdfbox) :完全開源免費 (Apache 許可證)，功能強大，支持 PDF 的創建、解析、轉換和提取文本等。不過，由於其功能過於豐富，因此 API 設計相對複雜，學習難度會大一些。
- [FOP](https://xmlgraphics.apache.org/fop/) : Apache FOP 用於將 XSL-FO（Extensible Stylesheet Language Formatting Objects）格式化對象轉換爲多種輸出格式，最常見的是 PDF。

## 圖片處理

- [Thumbnailator](https://github.com/coobird/thumbnailator)：一個圖像處理工具庫，主要功能是縮放圖像、添加水印、旋轉圖像、調整圖片大小以及區域裁剪。
- [Imglib](https://github.com/nackily/imglib)：一個輕量級的 JAVA 圖像處理庫，致力於簡化對圖像的常見處理，主要提供三部分的能力：圖像收集、圖像處理（基於 Thumbnailator 實現）、聚合與分裂。

## 驗證碼

- [EasyCaptcha](https://gitee.com/whvse/EasyCaptcha)：Java 圖形驗證碼，支持 gif、中文、算術等類型，可用於 Java Web、JavaSE 等項目。
- [AJ-Captcha](https://gitee.com/anji-plus/captcha)：行爲驗證碼(滑動拼圖、點選文字)，前後端(java)交互。
- [tianai-captcha](https://gitee.com/tianai/tianai-captcha)：好看又好用的滑塊驗證碼。

## 短信&郵件

- [SMS4J](https://github.com/dromara/SMS4J)：短信聚合框架，解決接入多個短信 SDK 的繁瑣流程。
- [Simple Java Mail](https://github.com/bbottema/simple-java-mail)：最簡單的 Java 輕量級郵件庫，同時能夠發送複雜的電子郵件。

## 在線支付

- [Jeepay](https://gitee.com/jeequan/jeepay)：一套適合互聯網企業使用的開源支付系統，已實現交易、退款、轉賬、分賬等接口，支持服務商特約商戶和普通商戶接口。已對接微信，支付寶，雲閃付官方接口，支持聚合碼支付。
- [YunGouOS-PAY-SDK](https://gitee.com/YunGouOS/YunGouOS-PAY-SDK)：YunGouOS 微信支付接口、微信官方個人支付接口、非二維碼收款，非第四方清算。個人用戶可提交資料開通微信支付商戶，完成對接。
- [IJPay](https://gitee.com/javen205/IJPay)：聚合支付，IJPay 讓支付觸手可及，封裝了微信支付、QQ 支付、支付寶支付、京東支付、銀聯支付、PayPal 支付等常用的支付方式以及各種常用的接口。

## 其他

- [oshi](https://github.com/oshi/oshi "oshi")：一款爲 Java 語言提供的基於 JNA 的（本機）操作系統和硬件信息庫。
- [ip2region](https://github.com/lionsoul2014/ip2region) :最自由的 ip 地址查詢庫，ip 到地區的映射庫，提供 Binary,B 樹和純內存三種查詢算法，媽媽再也不用擔心我的 ip 地址定位。
- [agrona](https://github.com/real-logic/agrona)：Java 高性能數據結構（`Buffers`、`Lists`、`Maps`、`Scalable Timer Wheel`……）和實用方法。
