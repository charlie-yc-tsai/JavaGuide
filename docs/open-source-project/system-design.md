---
title: Java 優質開源系統設計項目
category: 開源項目
icon: "xitongsheji"
---

## 基礎框架

### Web 框架

- [Spring Boot](https://github.com/spring-projects/spring-boot "spring-boot")：Spring Boot 可以輕鬆創建獨立的生產級基於 Spring 的應用程序，內置 web 服務器讓你可以像運行普通 Java 程序一樣運行項 目。另外，大部分 Spring Boot 項目只需要少量的配置即可，這有別於 Spring 的重配置。
- [SOFABoot](https://github.com/sofastack/sofa-boot)：SOFABoot 基於 Spring Boot ，不過在其基礎上增加了 Readiness Check，類隔離，日誌空間隔離等等能力。 配套提供的還有：SOFARPC（RPC 框架）、SOFABolt（基於 Netty 的遠程通信框架）、SOFARegistry（註冊中心）...詳情請參考：[SOFAStack](https://github.com/sofastack) 。
- [Solon](https://gitee.com/opensolon/solon)：國產面向全場景的 Java 企業級應用開發框架。
- [Javalin](https://github.com/tipsy/javalin)：一個輕量級的 Web 框架，同時支持 Java 和 Kotlin，被微軟、紅帽、Uber 等公司使用。
- [Play Framework](https://github.com/playframework/playframework)：面向 Java 和 Scala 的高速 Web 框架。
- [Blade](https://github.com/lets-blade/blade)：一款追求簡約、高效的 Web 框架，基於 Java8 + Netty4。

### 微服務/雲原生

- [Armeria](https://github.com/line/armeria)：適合任何情況的微服務框架。你可以用你喜歡的技術構建任何類型的微服務，包括[gRPC](https://grpc.io/)、 [Thrift](https://thrift.apache.org/)、[Kotlin](https://kotlinlang.org/)、 [Retrofit](https://square.github.io/retrofit/)、[Reactive Streams](https://www.reactive-streams.org/)、 [Spring Boot](https://spring.io/projects/spring-boot)和[Dropwizard](https://www.dropwizard.io/)
- [Quarkus](https://github.com/quarkusio/quarkus) : 用於編寫 Java 應用程序的雲原生和容器優先的框架。
- [Helidon](https://github.com/helidon-io/helidon)：一組用於編寫微服務的 Java 庫，支持 Helidon MP 和 Helidon SE 兩種編程模型。

### API 文檔

- [Swagger](https://swagger.io/) ：較主流的 RESTful 風格的 API 文檔工具，提供了一套工具和規範，讓開發人員能夠更輕鬆地創建和維護可讀性強、易於使用和交互的 API 文檔。
- [Knife4j](https://doc.xiaominfo.com/)：集 Swagger2 和 OpenAPI3 爲一體的增強解決方案。

### Bean 映射

- [MapStruct](https://github.com/mapstruct/mapstruct)（推薦）：滿足 JSR269 規範的一個 Java 註解處理器，用於爲 Java Bean 生成類型安全且高性能的映射。它基於編譯階段生成 get/set 代碼，此實現過程中沒有反射，不會造成額外的性能損失。
- [MapStruct Plus](https://github.com/linpeilie/mapstruct-plus)：MapStruct 增強版本，支持自動生成 Mapper 接口。
- [JMapper](https://github.com/jmapper-framework/jmapper-core) : 一個高性能且易於使用的 Bean 映射框架。

### 其他

- [Guice](https://github.com/google/guice)：Google 開源的一個輕量級依賴注入框架，相當於一個功能極簡化的輕量級 Spring Boot。在某些情況下非常實用，就比如說我們的項目只需要使用依賴注入，不需要 AOP 等功能特性。
- [Spring Batch](https://github.com/spring-projects/spring-batch) : Spring Batch 是一個輕量級但功能又十分全面的批處理框架，主要用於批處理場景比如從數據庫、文件或隊列中讀取大量記錄。不過，需要注意的是：Spring Batch 不是調度框架。商業和開源領域都有許多優秀的企業調度框架比如 Quartz、XXL-JOB、Elastic-Job。它旨在與調度程序一起工作，而不是取代調度程序。

## 認證授權

### 權限認證

- [Sa-Token](https://github.com/dromara/sa-token)：輕量級 Java 權限認證框架。支持認證授權、單點登錄、踢人下線、自動續簽等功能。相比於 Spring Security 和 Shiro 來說，Sa-Token 內置的開箱即用的功能更多，使用也更簡單。
- [Spring Security](https://github.com/spring-projects/spring-security)：Spring 官方安全框架，能夠用於身份驗證、授權、加密和會話管理，是目前使用最廣泛的 Java 安全框架。
- [Shiro](https://github.com/apache/shiro)：Java 安全框架，功能和 Spring Security 類似，但使用起來更簡單。

### 第三方登錄

- [WxJava](https://github.com/Wechat-Group/WxJava) : WxJava （微信開發 Java SDK），支持包括微信支付、開放平臺、小程序、企業微信/企業號和公衆號等的後端開發。
- [JustAuth](https://github.com/justauth/JustAuth)：小而全而美的第三方登錄開源組件。目前已經集成了諸如：GitHub、Gitee、支付寶、新浪微博、微信、Google、Facebook、Twitter、StackOverflow 等國內外數十家第三方平臺。

### 單點登錄（SSO）

- [CAS](https://github.com/apereo/cas)：企業多語言網絡單點登錄解決方案。
- [MaxKey](https://gitee.com/dromara/MaxKey)：單點登錄認證系統，提供安全、標準和開放的用戶身份管理(IDM)、身份認證(AM)、單點登錄(SSO)、RBAC 權限管理和資源管理等。
- [Keycloak](https://github.com/keycloak/keycloak)：免費、開源身份認證和訪問管理系統，支持高度可配置的單點登錄功能。

## 網絡通訊

- [Netty](https://github.com/netty/netty) : 一個基於 NIO 的 client-server(客戶端服務器)框架，使用它可以快速簡單地開發網絡應用程序。
- [Retrofit](https://github.com/square/retrofit)：適用於 Android 和 Java 的類型安全的 HTTP 客戶端。Retrofit 的 HTTP 請求使用的是 [OkHttp](https://square.github.io/okhttp/) 庫（一款被廣泛使用網絡框架）。
- [Forest](https://gitee.com/dromara/forest)：輕量級 HTTP 客戶端 API 框架，讓 Java 發送 HTTP/HTTPS 請求不再難。它比 OkHttp 和 HttpClient 更高層，是封裝調用第三方 restful api client 接口的好幫手，是 retrofit 和 feign 之外另一個選擇。
- [netty-websocket-spring-boot-starter](https://github.com/YeautyYE/netty-websocket-spring-boot-starter) :幫助你在 Spring Boot 中使用 Netty 來開發 WebSocket 服務器，並像 spring-websocket 的註解開發一樣簡單。

## 數據庫

### 數據庫連接池

- [Druid](https://github.com/alibaba/druid) : 阿里巴巴數據庫事業部出品，爲監控而生的數據庫連接池。
- [HikariCP](https://github.com/brettwooldridge/HikariCP) : 一個可靠的高性能 JDBC 連接池。Springboot 2.0 選擇 HikariCP 作爲默認數據庫連接池。

### 數據庫框架

- [MyBatis-Plus](https://github.com/baomidou/mybatis-plus) : [MyBatis](http://www.mybatis.org/mybatis-3/) 增強工具，在 MyBatis 的基礎上只做增強不做改變，爲簡化開發、提高效率而生。
- [MyBatis-Flex](https://gitee.com/mybatis-flex/mybatis-flex)：一個優雅的 MyBatis 增強框架，無其他任何第三方依賴，支持 CRUD、分頁查詢、多表查詢、批量操作。
- [jOOQ](https://github.com/jOOQ/jOOQ)：用 Java 編寫 SQL 的最佳方式。
- [Redisson](https://github.com/redisson/redisson "redisson")：Redisson 是一款架設在 Redis 基礎之上的 Java 駐內存數據網格 (In-Memory Data Grid)，它充分利用了 Redis 鍵值數據庫的優勢，爲 Java 開發者提供了一系列具有分佈式特性的常用工具類。例如，分佈式 Java 對象（`Set`，`SortedSet`，`Map`，`List`，`Queue`，`Deque` 等）、分佈式鎖等。詳細介紹請看：[Redisson 項目介紹](https://github.com/redisson/redisson/wiki/Redisson%E9%A1%B9%E7%9B%AE%E4%BB%8B%E7%BB%8D "Redisson項目介紹")。

### 數據同步

- [Canal](https://github.com/alibaba/canal "canal") [kə'næl] : Canal 譯意爲水道/管道/溝渠，主要用途是基於 MySQL 數據庫增量日誌解析，提供增量數據訂閱和消費。
- [DataX](https://github.com/alibaba/DataX "DataX")：DataX 是阿里巴巴集團內被廣泛使用的離線數據同步工具/平臺，實現包括 MySQL、Oracle、SqlServer、Postgre、HDFS、Hive、ADS、HBase、TableStore(OTS)、MaxCompute(ODPS)、DRDS 等各種異構數據源之間高效的數據同步功能。相關項目：[DataX-Web](https://github.com/WeiYe-Jing/datax-web) （DataX 集成可視化頁面，選擇數據源即可一鍵生成數據同步任務）。

其他：[Flinkx](https://github.com/DTStack/flinkx) （基於 Flink 的分佈式數據同步工具）。

### 時序數據庫

- [IoTDB](https://github.com/apache/iotdb)：一款 Java 語言編寫的國產時序數據庫，爲用戶提供數據收集、存儲和分析等服務。與 Hadoop、Spark 和可視化工具(如 Grafana)無縫集成，滿足了工業 IoT 領域中海量數據存儲、高吞吐量數據寫入和複雜數據查詢分析的需求。
- [KairosDB](https://github.com/kairosdb/kairosdb)：一個基於 Cassandra 的快速分佈式可擴展時間序列數據庫。

## 搜索引擎

- [Elasticsearch](https://github.com/elastic/elasticsearch "elasticsearch") （推薦）：開源，分佈式，RESTful 搜索引擎。
- [Meilisearch](https://github.com/meilisearch/meilisearch)：一個功能強大、快速、開源、易於使用和部署的搜索引擎，支持中文搜索（不需要添加額外的配置）。
- [Solr](https://lucene.apache.org/solr/) : Solr（讀作“solar”）是 Apache Lucene 項目的開源企業搜索平臺。
- [Easy-ES](https://gitee.com/dromara/easy-es)：傻瓜級 ElasticSearch 搜索引擎 ORM 框架。

## 測試

### 測試框架

- [JUnit](http://junit.org/) : Java 測試框架。
- [Mockito](https://github.com/mockito/mockito)：Mockito 是一個模擬測試框架，可以讓你用優雅，簡潔的接口寫出漂亮的單元測試。（對那些不容易構建的對象用一個虛擬對象來代替，使其在調試期間用來作爲真實對象的替代品）
- [PowerMock](https://github.com/powermock/powermock)：編寫單元測試僅靠 Mockito 是不夠。因爲 Mockito 無法 mock 私有方法、final 方法及靜態方法等。PowerMock 這個 framework，主要是爲了擴展其他 mock 框架，如 Mockito、EasyMock。它使用一個自定義的類加載器，纂改字節碼，突破 Mockito 無法 mock 靜態方法、構造方法、final 類、final 方法以及私有方法的限制。
- [WireMock](https://github.com/tomakehurst/wiremock)：模擬 HTTP 服務的工具（Mock your APIs）。
- [Testcontainers](https://github.com/testcontainers/testcontainers-java)：一個支持 JUnit 的測試工具庫，提供輕量級的且一次性的常見數據庫測試支持、Selenium Web 瀏覽器或者其他任何可以在 Docker 容器中運行的實例支持。

相關閱讀：

- [The Practical Test Pyramid- Martin Fowler](https://martinfowler.com/articles/practical-test-pyramid.html) (很讚的一篇文章，不過是英文的)
- [淺談測試之 PowerMock](https://juejin.im/post/6844903982058618894)

### 測試平臺

- [MeterSphere](https://github.com/metersphere/metersphere) : 一站式開源持續測試平臺，涵蓋測試跟蹤、接口測試、性能測試、團隊協作等功能，全面兼容 JMeter、Postman、Swagger 等開源、主流標準。
- [Apifox](https://www.apifox.cn/)：API 文檔、API 調試、API Mock、API 自動化測試。

### API 調試

- [Reqable](https://reqable.com/zh-CN/)：新一代開源 API 開發工具。Reqable = Fiddler + Charles + Postman, 讓 API 調試更快。
- [Insomnia](https://insomnia.rest/) :像人類而不是機器人一樣調試 API。我平時經常用的一款 API 開發工具，界面美觀且輕量，總之很喜歡。
- [RapidAPI](https://paw.cloud/)：一款功能齊全的 HTTP 客戶端，但僅支持 Mac。
- [Postcat](https://github.com/Postcatlab/postcat)：一個可擴展的開源 API 工具平臺。
- [Postman](https://www.getpostman.com/)：開發者最常用的 API 測試工具之一。
- [Hoppscotch](https://github.com/liyasthomas/postwoman "postwoman")（原 Postwoman）：開源 API 測試工具。官方定位是 Postman、Insomnia 等產品的開源替代品。
- [Restful Fast Request](https://gitee.com/dromara/fast-request)：IDEA 版 Postman，API 調試工具 + API 管理工具 + API 搜索工具。

## 任務調度

- [Quartz](https://github.com/quartz-scheduler/quartz)：一個很火的開源任務調度框架，Java 定時任務領域的老大哥或者說參考標準， 很多其他任務調度框架都是基於 `quartz` 開發的，比如噹噹網的`elastic-job`就是基於`quartz`二次開發之後的分佈式調度解決方案
- [XXL-JOB](https://github.com/xuxueli/xxl-job) :XXL-JOB 是一個分佈式任務調度平臺，其核心設計目標是開發迅速、學習簡單、輕量級、易擴展。現已開放源代碼並接入多家公司線上產品線，開箱即用。
- [Elastic-Job](http://elasticjob.io/index_zh.html)：Elastic-Job 是噹噹網開源的一個基於 Quartz 和 Zookeeper 的分佈式調度解決方案，由兩個相互獨立的子項目 Elastic-Job-Lite 和 Elastic-Job-Cloud 組成，一般我們只要使用 Elastic-Job-Lite 就好。
- [EasyScheduler](https://github.com/analysys/EasyScheduler "EasyScheduler") （已經更名爲 DolphinScheduler，已經成爲 Apache 孵化器項目）：分佈式易擴展的可視化工作流任務調度平臺，主要解決“複雜任務依賴但無法直接監控任務健康狀態”的問題。
- [PowerJob](https://gitee.com/KFCFans/PowerJob)：新一代分佈式任務調度與計算框架，支持 CRON、API、固定頻率、固定延遲等調度策略，提供工作流來編排任務解決依賴關係，使用簡單，功能強大，文檔齊全，歡迎各位接入使用！<http://www.powerjob.tech/> 。

## 工作流

1. [Flowable](https://github.com/flowable/flowable-engine) ：Activiti5 的一個分支發展而來，功能豐富，在 Activiti 的基礎上，引入了更多高級功能，如更強大的 CMMN（案例管理模型與符號）、DMN（決策模型與符號）支持，以及更靈活的集成選項。
2. [Activiti](https://github.com/Activiti/Activiti)：功能擴展相對保守，適合需要穩定 BPMN 2.0 工作流引擎的傳統企業應用。
3. [Warm-Flow](https://gitee.com/dromara/warm-flow)：國產開源工作流引擎，其特點簡潔輕量但又不簡單，五臟俱全，組件獨立，可擴展。
4. [FlowLong](https://gitee.com/aizuda/flowlong)：國產開源工作流引擎，專門中國特色流程審批打造。

## 分佈式

### API 網關

- [Kong](https://github.com/Kong/kong "kong")：Kong 是一個雲原生、快速的、可伸縮的分佈式微服務抽象層(也稱爲 API 網關、API 中間件或在某些情況下稱爲服務網格)。2015 年作爲開源項目發佈，其核心價值是高性能和可擴展性。
- [ShenYu](https://github.com/Dromara/soul "soul")：適用於所有微服務的可伸縮、高性能、響應性 API 網關解決方案。
- [Spring Cloud Gateway](https://github.com/spring-cloud/spring-cloud-gateway) : 基於 Spring Framework 5.x 和 Spring Boot 2.x 構建的高性能網關。
- [Zuul](https://github.com/Netflix/zuul) : Zuul 是一個 L7 應用程序網關，它提供了動態路由，監視，彈性，安全性等功能。

### 配置中心

- [Apollo](https://github.com/ctripcorp/apollo "apollo")（推薦）：Apollo（阿波羅）是攜程框架部門研發的分佈式配置中心，能夠集中化管理應用不同環境、不同集羣的配置，配置修改後能夠實時推送到應用端，並且具備規範的權限、流程治理等特性，適用於微服務配置管理場景。
- [Nacos](https://github.com/alibaba/nacos)（推薦）：Nacos 是 Spring Cloud Alibaba 提供的服務註冊發現組件，類似於 Consul、Eureka。並且，提供了分佈式配置管理功能。
- [Spring Cloud Config](https://github.com/spring-cloud/spring-cloud-config)：Spring Cloud Config 是 Spring Cloud 家族中最早的配置中心，雖然後來又發佈了 Consul 可以代替配置中心功能，但是 Config 依然適用於 Spring Cloud 項目，通過簡單的配置即可實現功能。
- [Consul](https://github.com/hashicorp/consul)：Consul 是 HashiCorp 公司推出的開源軟件，提供了微服務系統中的服務治理、配置中心、控制總線等功能。這些功能中的每一個都可以根據需要單獨使用，也可以一起使用以構建全方位的服務網格，總之 Consul 提供了一種完整的服務網格解決方案。

### 鏈路追蹤

- [Skywalking](https://github.com/apache/skywalking "skywalking") : 針對分佈式系統的應用性能監控，尤其是針對微服務、雲原生和麪向容器的分佈式系統架構。
- [Zipkin](https://github.com/openzipkin/zipkin "zipkin")：Zipkin 是一個分佈式跟蹤系統。它有助於收集解決服務體系結構中的延遲問題所需的時序數據。功能包括該數據的收集和查找。
- [CAT](https://github.com/dianping/cat "cat")：CAT 作爲服務端項目基礎組件，提供了 Java, C/C++, Node.js, Python, Go 等多語言客戶端，已經在美團點評的基礎架構中間件框架（MVC 框架，RPC 框架，數據庫框架，緩存框架等，消息隊列，配置系統等）深度集成，爲美團點評各業務線提供系統豐富的性能指標、健康狀況、實時告警等。

相關閱讀：[Skywalking 官網對於主流開源鏈路追蹤系統的對比](https://skywalking.apache.org/zh/blog/2019-03-29-introduction-of-skywalking-and-simple-practice.html)

### 分佈式鎖

- [Lock4j](https://gitee.com/baomidou/lock4j)：支持 Redisson、ZooKeeper 等不同方案的高性能分佈式鎖。
- [Redisson](https://github.com/redisson/redisson "redisson")：Redisson 在分佈式鎖方面提供全面且強大的支持，超越了簡單的 Redis 鎖實現。

## 高性能

### 多線程

- [Hippo4j](https://github.com/opengoofy/hippo4j)：異步線程池框架，支持線程池動態變更&監控&報警，無需修改代碼輕鬆引入。支持多種使用模式，輕鬆引入，致力於提高系統運行保障能力。
- [Dynamic Tp](https://github.com/dromara/dynamic-tp)：輕量級動態線程池，內置監控告警功能，集成三方中間件線程池管理，基於主流配置中心（已支持 Nacos、Apollo，Zookeeper、Consul、Etcd，可通過 SPI 自定義實現）。
- [asyncTool](https://gitee.com/jd-platform-opensource/asyncTool) : 京東的一位大佬開源的多線程工具庫，裏面大量使用到了 `CompletableFuture` ，可以解決任意的多線程並行、串行、阻塞、依賴、回調的並行框架，可以任意組合各線程的執行順序，帶全鏈路執行結果回調。

### 緩存

#### 本地緩存

- [Caffeine](https://github.com/ben-manes/caffeine) : 一款強大的本地緩存解決方案，性能非常強大。
- [Guava](https://github.com/google/guava)：Google Java 核心庫，內置了比較完善的本地緩存實現。
- [OHC](https://github.com/snazy/ohc) ：Java 堆外緩存解決方案（項目從 2021 年開始就不再進行維護了）。

#### 分佈式緩存

- [Redis](https://github.com/redis/redis)：一個使用 C 語言開發的內存數據庫，分佈式緩存首選。
- [Dragonfly](https://github.com/dragonflydb/dragonfly)：一種針對現代應用程序負荷需求而構建的內存數據庫，完全兼容 Redis 和 Memcached 的 API，遷移時無需修改任何代碼，號稱全世界最快的內存數據庫。
- [KeyDB](https://github.com/Snapchat/KeyDB)： Redis 的一個高性能分支，專注於多線程、內存效率和高吞吐量。

#### 多級緩存

- [J2Cache](https://gitee.com/ld/J2Cache)：基於本地內存和 Redis 的兩級 Java 緩存框架。
- [JetCache](https://github.com/alibaba/jetcache)：阿里開源的緩存框架，支持多級緩存、分佈式緩存自動刷新、 TTL 等功能。

### 消息隊列

**分佈式隊列**：

- [RocketMQ](https://github.com/apache/rocketmq "RocketMQ")：阿里巴巴開源的一款高性能、高吞吐量的分佈式消息中間件。
- [Kafka](https://github.com/apache/kafka "Kafka"): Kafka 是一種分佈式的，基於發佈 / 訂閱的消息系統。
- [RabbitMQ](https://github.com/rabbitmq "RabbitMQ") :由 erlang 開發的基於 AMQP（Advanced Message Queue 高級消息隊列協議）協議實現的消息隊列。

**內存隊列**：

- [Disruptor](https://github.com/LMAX-Exchange/disruptor)：Disruptor 是英國外匯交易公司 LMAX 開發的一個高性能隊列，研發的初衷是解決內存隊列的延遲問題（在性能測試中發現竟然與 I/O 操作處於同樣的數量級）。

### 讀寫分離和分庫分表

- [ShardingSphere](https://github.com/apache/shardingsphere)：ShardingSphere 是一套開源的分佈式數據庫中間件解決方案組成的生態圈，它由 Sharding-JDBC、Sharding-Proxy 和 Sharding-Sidecar（計劃中）這 3 款相互獨立的產品組成。
- [MyCat](https://github.com/MyCatApache/MyCat2) : MyCat 是數據庫分庫分表的中間件，MyCat 使用最多的兩個功能是：讀寫分離和分庫分表。MyCat 是一些社區愛好者在阿里 Cobar 的基礎上進行二次開發，解決了 Cobar 當時存 在的一些問題，並且加入了許多新的功能在其中。
- [dynamic-datasource-spring-boot-starter](https://github.com/baomidou/dynamic-datasource-spring-boot-starter)：一個基於 Spring Boot 的快速集成多數據源的啓動器，支持多數據源、動態數據源、主從分離、讀寫分離和分佈式事務。

## 高可用

### 限流

分佈式限流：

- [Sentinel](https://github.com/alibaba/Sentinel)（推薦）：面向分佈式服務架構的高可用防護組件，主要以流量爲切入點，從流量控制、熔斷降級、系統自適應保護等多個維度來幫助用戶保障微服務的穩定性。
- [Hystrix](https://github.com/Netflix/Hystrix)：類似於 Sentinel 。

相關閱讀：[Sentinel 與 Hystrix 的對比](https://sentinelguard.io/zh-cn/blog/sentinel-vs-hystrix.html)。

單機限流：

- [Bucket4j](https://github.com/vladimir-bukhtoyarov/bucket4j)：一個非常不錯的基於令牌/漏桶算法的限流庫。
- [Resilience4j](https://github.com/resilience4j/resilience4j)：一個輕量級的容錯組件，其靈感來自於 Hystrix。

### 監控

- [Spring Boot Admin](https://github.com/codecentric/spring-boot-admin)：管理和監控 Spring Boot 應用程序。
- [Metrics](https://github.com/dropwizard/metrics)：捕獲 JVM 和應用程序級別的指標。所以你知道發生了什麼事。

### 日誌

- EKL 老三件套 : 最原始的時候，ELK 是由 3 個開源項目的首字母構成，分別是 Elasticsearch、Logstash、Kibana。
- 新一代 ELK 架構 : Elasticsearch+Logstash+Kibana+Beats。
- EFK : EFK 中的 F 代表的是 [Fluentd](https://github.com/fluent/fluentd)。
- [TLog](https://gitee.com/dromara/TLog)：一個輕量級的分佈式日誌標記追蹤神器，10 分鐘即可接入，自動對日誌打標籤完成微服務的鏈路追蹤。

## 字節碼操作

- [ASM](https://asm.ow2.io/)：通用 Java 字節碼操作和分析框架。它可用於直接以二進制形式修改現有類或動態生成類。
- [Byte Buddy](https://github.com/raphw/byte-buddy)：Java 字節碼生成和操作庫，用於在 Java 應用程序運行時創建和修改 Java 類，無需使用編譯器
- [Javassist](https://github.com/jboss-javassist/javassist)：動態編輯 Java 字節碼的類庫。
- [Recaf](https://github.com/Col-E/Recaf)：現代 Java 字節碼編輯器，基於 ASM（Java 字節碼操作框架） 來修改字節碼，可簡化編輯已編譯 Java 應用程序的過程。
