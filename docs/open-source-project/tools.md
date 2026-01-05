---
title: Java 優質開源開發工具
category: 開源項目
icon: tool
---

## 代碼質量

- [SonarQube](https://github.com/SonarSource/sonarqube "sonarqube")：靜態代碼檢查工具，，幫助檢查代碼缺陷，可以快速的定位代碼中潛在的或者明顯的錯誤，改善代碼質量，提高開發速度。
- [Spotless](https://github.com/diffplug/spotless)：Spotless 是支持多種語言的代碼格式化工具，支持 Maven 和 Gradle 以 Plugin 的形式構建。
- [CheckStyle](https://github.com/checkstyle/checkstyle "checkstyle") : 類似於 Spotless，可幫助程序員編寫符合編碼標準的 Java 代碼。
- [PMD](https://github.com/pmd/pmd "pmd") : 可擴展的多語言靜態代碼分析器。
- [SpotBugs](https://github.com/spotbugs/spotbugs "spotbugs") : FindBugs 的繼任者。靜態分析工具，用於查找 Java 代碼中的錯誤。
- [P3C](https://github.com/alibaba/p3c "p3c")：Alibaba Java Coding Guidelines pmd implements and IDE plugin。Eclipse 和 IDEA 上都有該插件。

## 項目構建

- [Maven](https://maven.apache.org/)：一個軟件項目管理和理解工具。基於項目對象模型 (Project Object Model，POM) 的概念，Maven 可以從一條中心信息管理項目的構建、報告和文檔。詳細介紹：[Maven 核心概念總結](https://javaguide.cn/tools/maven/maven-core-concepts.html)。
- [Gradle](https://gradle.org/) ：一個開源的構建自動化工具，它足夠靈活，可以構建幾乎任何類型的軟件。Gradle 對你要構建什麼或者如何構建它做了很少的假設，這使得 Gradle 特別靈活。詳細介紹：[Gradle 核心概念總結](https://javaguide.cn/tools/gradle/gradle-core-concepts.html)。

## 反編譯

- [JADX](https://github.com/skylot/jadx)：用於從 Android Dex 和 Apk 文件生成 Java 源代碼的命令行和 GUI 工具。
- [JD-GUI](https://github.com/java-decompiler/jd-gui):一個獨立的 GUI 工具，可顯示 CLASS 文件中的 Java 源代碼。

## 數據庫

### 數據庫建模

- [CHINER](https://gitee.com/robergroup/chiner)：開源免費的國產數據庫建模工具。目標是做一款豐富數據庫生態，獨立於具體數據庫之外的，數據庫關係模型設計平臺。前生是 [PDMan](https://gitee.com/robergroup/pdman)，定位爲 PowerDesigner 的免費替代方案。

開源的數據庫建模工具比較少，以下是一些非開源的數據庫建模工具（部分需要付費才能使用） :

- [MySQL Workbench](https://www.mysql.com/products/workbench/) : MySQL 官方爲數據庫架構師、開發人員和 DBA 提供的一個可視化工具。 MySQL Workbench 支持數據建模，SQL 開發以及服務器配置、用戶管理、性能優化、數據庫備份以及遷移等功能，支持 Windows、Linux 和 Mac OS X 平臺。
- [Navicat Data Modeler](https://www.navicat.com.cn/products/navicat-data-modeler) : 一款強大的和符合成本效益的數據庫設計工具，它能幫助用戶創建高質素的概念、邏輯和物理數據模型。讓你可視化地設計數據庫結構、執行逆向或正向工程程序、從 ODBC 數據源導入模型、生成複雜的 SQL/DDL 和打印模型到文件等。付費。
- [DbSchema](https://dbschema.com/) : 一款功能強大的數據庫設計和管理的可視化工具，支持幾乎所有的關係型和 NoSQL 數據庫。付費。
- [dbdiagram.io](https://dbdiagram.io/home) : 是一款簡單免費的在線 ER 圖繪製工具，通過編寫代碼創建模型，專爲開發人員和數據分析師而設計。它通過一個簡單的自定義語言來生成數據模型，支持 MySQL、PostgreSQL、SQL Server 數據庫 DDL 文件的正向工程和逆向工程、版本歷史、在線共享、導出圖片或者 PDF 等功能。dbdiagram.io 提供了免費版。

### 數據庫管理

- [Chat2DB](https://github.com/alibaba/Chat2DB)：阿里巴巴開源的一款智能的通用數據庫工具和 SQL 客戶端，支持 Windows、Mac 本地安裝，也支持服務器端部署，Web 網頁訪問。和傳統的數據庫客戶端軟件 Navicat、DBeaver 相比 Chat2DB 集成了 AIGC 的能力，支持自然語言生成 SQL、SQL 性能優化等功能。
- [Beekeeper Studio](https://github.com/beekeeper-studio/beekeeper-studio)：跨平臺數據庫管理工具，顏值高，支持 SQLite、MySQL、MariaDB、Postgres、CockroachDB、SQL Server、Amazon Redshift。
- [Sequel Pro](https://github.com/sequelpro/sequelpro)：適用於 macOS 的 MySQL/MariaDB 數據庫管理工具。
- [DBeaver](https://github.com/dbeaver/dbeaver)：一個基於 Java 開發 ，並且支持幾乎所有的數據庫產品的開源數據庫管理工具。DBeaver 社區版不光支持關係型數據庫比如 MySQL、PostgreSQL、MariaDB、SQLite、Oracle、Db2、SQL Server，還比如 SQLite、H2 這些內嵌數據庫。還支持常見的全文搜索引擎比如 Elasticsearch 和 Solr、大數據相關的工具比如 Hive 和 Spark。
- [Kangaroo](https://gitee.com/dbkangaroo/kangaroo)：袋鼠是一款爲熱門數據庫系統打造的管理客戶端(SQLite / MySQL / PostgreSQL / ...) ，支持建表、查詢、模型、同步、導入導出等功能，支持 Windows / Mac / Linux 等操作系統，力求打造成好用、好玩、開發友好的 SQL 工具。
- [Arctype](https://arctype.com/)：一個桌面的數據庫查詢工具，可以連接各種數據庫，在其中執行 SQL 語句，以可視化形式展示數據。
- [Mongood](https://github.com/RenzHoly/Mongood) : MongoDB 圖形化的管理工具。基於微軟 Fluent UI，支持自動黑暗模式。

### Redis

- [Another Redis Desktop Manager](https://github.com/qishibo/AnotherRedisDesktopManager/blob/master/README.zh-CN.md)：更快、更好、更穩定的 Redis 桌面(GUI)管理客戶端，兼容 Windows、Mac、Linux。
- [Tiny RDM](https://github.com/tiny-craft/tiny-rdm)：一個更現代化的 Redis 桌面(GUI)管理客戶端，基於 Webview2，兼容 Windows、Mac、Linux。
- [Redis Manager](https://github.com/ngbdf/redis-manager)：Redis 一站式管理平臺，支持集羣（cluster、master-replica、sentinel）的監控、安裝（除 sentinel）、管理、告警以及基本的數據操作功能。
- [CacheCloud](https://github.com/sohutv/cachecloud)：一個 Redis 雲管理平臺，支持 Redis 多種架構(Standalone、Sentinel、Cluster)高效管理、有效降低大規模 Redis 運維成本，提升資源管控能力和利用率。
- [RedisShake](https://github.com/tair-opensource/RedisShake)：一個用於處理和遷移 Redis 數據的工具。

## Docker

- [Portainer](https://github.com/portainer/portainer)：可視化管理 Docker，Web 應用的形式。
- [lazydocker](https://github.com/jesseduffield/lazydocker)：適用於 docker 和 docker-compose 的簡單終端 UI。

## ZooKeeper

- [PrettyZoo](https://github.com/vran-dev/PrettyZoo)：一個基於 Apache Curator 和 JavaFX 實現的 ZooKeeper 圖形化管理客戶端，顏值非常高，支持 Mac / Windows / Linux 。你可以使用 PrettyZoo 來實現對 ZooKeeper 的可視化增刪改查。
- [zktools](https://zktools.readthedocs.io/en/latest/#installing)：一個低延遲的 ZooKeeper 圖形化管理客戶端，顏值非常高，支持 Mac / Windows / Linux 。你可以使用 zktools 來實現對 ZooKeeper 的可視化增刪改查。

## Kafka

- [Kafka UI](https://github.com/provectus/kafka-ui)：免費的開源 Web UI，用於監控和管理 Apache Kafka 集羣。
- [Kafdrop](https://github.com/obsidiandynamics/kafdrop) : 一個用於查看 Kafka 主題和瀏覽消費者組的 Web UI。
- [EFAK](https://github.com/smartloli/EFAK) （Eagle For Apache Kafka，以前叫做 Kafka Eagle）：一個簡單的高性能監控系統，用於對 Kafka 集羣進行全面的監控和管理。
