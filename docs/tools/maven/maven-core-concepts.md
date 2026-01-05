---
title: Maven核心概念總結
category: 開發工具
head:
  - - meta
    - name: keywords
      content: Maven座標,Maven倉庫,Maven生命週期,Maven多模塊管理
  - - meta
    - name: description
      content: Apache Maven 的本質是一個軟件項目管理和理解工具。基於項目對象模型 (Project Object Model，POM) 的概念，Maven 可以從一條中心信息管理項目的構建、報告和文檔。
---

> 這部分內容主要根據 Maven 官方文檔整理，做了對應的刪減，主要保留比較重要的部分，不涉及實戰，主要是一些重要概念的介紹。

## Maven 介紹

[Maven](https://github.com/apache/maven) 官方文檔是這樣介紹的 Maven 的：

> Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
>
> Apache Maven 的本質是一個軟件項目管理和理解工具。基於項目對象模型 (Project Object Model，POM) 的概念，Maven 可以從一條中心信息管理項目的構建、報告和文檔。

**什麼是 POM？** 每一個 Maven 工程都有一個 `pom.xml` 文件，位於根目錄中，包含項目構建生命週期的詳細信息。通過 `pom.xml` 文件，我們可以定義項目的座標、項目依賴、項目信息、插件信息等等配置。

對於開發者來說，Maven 的主要作用主要有 3 個：

1. **項目構建**：提供標準的、跨平臺的自動化項目構建方式。
2. **依賴管理**：方便快捷的管理項目依賴的資源（jar 包），避免資源間的版本衝突問題。
3. **統一開發結構**：提供標準的、統一的項目結構。

關於 Maven 的基本使用這裏就不介紹了，建議看看官網的 5 分鐘上手 Maven 的教程：[Maven in 5 Minutes](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) 。

## Maven 座標

項目中依賴的第三方庫以及插件可統稱爲構件。每一個構件都可以使用 Maven 座標唯一標識，座標元素包括：

- **groupId**(必須): 定義了當前 Maven 項目隸屬的組織或公司。groupId 一般分爲多段，通常情況下，第一段爲域，第二段爲公司名稱。域又分爲 org、com、cn 等，其中 org 爲非營利組織，com 爲商業組織，cn 表示中國。以 apache 開源社區的 tomcat 項目爲例，這個項目的 groupId 是 org.apache，它的域是 org（因爲 tomcat 是非營利項目），公司名稱是 apache，artifactId 是 tomcat。
- **artifactId**(必須)：定義了當前 Maven 項目的名稱，項目的唯一的標識符，對應項目根目錄的名稱。
- **version**(必須)：定義了 Maven 項目當前所處版本。
- **packaging**（可選）：定義了 Maven 項目的打包方式（比如 jar，war...），默認使用 jar。
- **classifier**(可選)：常用於區分從同一 POM 構建的具有不同內容的構件，可以是任意的字符串，附加在版本號之後。

只要你提供正確的座標，就能從 Maven 倉庫中找到相應的構件供我們使用。

舉個例子（引入阿里巴巴開源的 EasyExcel）：

```xml
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>easyexcel</artifactId>
    <version>3.1.1</version>
</dependency>
```

你可以在 <https://mvnrepository.com/> 這個網站上找到幾乎所有可用的構件，如果你的項目使用的是 Maven 作爲構建工具，那這個網站你一定會經常接觸。

![Maven 倉庫](https://oss.javaguide.cn/github/javaguide/tools/maven/mvnrepository.com.png)

## Maven 依賴

如果使用 Maven 構建產生的構件（例如 Jar 文件）被其他的項目引用，那麼該構件就是其他項目的依賴。

### 依賴配置

**配置信息示例**：

```xml
<project>
    <dependencies>
        <dependency>
            <groupId></groupId>
            <artifactId></artifactId>
            <version></version>
            <type>...</type>
            <scope>...</scope>
            <optional>...</optional>
            <exclusions>
                <exclusion>
                  <groupId>...</groupId>
                  <artifactId>...</artifactId>
                </exclusion>
          </exclusions>
        </dependency>
      </dependencies>
</project>
```

**配置說明**：

- dependencies：一個 pom.xml 文件中只能存在一個這樣的標籤，是用來管理依賴的總標籤。
- dependency：包含在 dependencies 標籤中，可以有多個，每一個表示項目的一個依賴。
- groupId,artifactId,version(必要)：依賴的基本座標，對於任何一個依賴來說，基本座標是最重要的，Maven 根據座標才能找到需要的依賴。我們在上面解釋過這些元素的具體意思，這裏就不重複提了。
- type(可選)：依賴的類型，對應於項目座標定義的 packaging。大部分情況下，該元素不必聲明，其默認值是 jar。
- scope(可選)：依賴的範圍，默認值是 compile。
- optional(可選)：標記依賴是否可選
- exclusions(可選)：用來排除傳遞性依賴,例如 jar 包衝突

### 依賴範圍

**classpath** 用於指定 `.class` 文件存放的位置，類加載器會從該路徑中加載所需的 `.class` 文件到內存中。

Maven 在編譯、執行測試、實際運行有着三套不同的 classpath：

- **編譯 classpath**：編譯主代碼有效
- **測試 classpath**：編譯、運行測試代碼有效
- **運行 classpath**：項目運行時有效

Maven 的依賴範圍如下：

- **compile**：編譯依賴範圍（默認），使用此依賴範圍對於編譯、測試、運行三種都有效，即在編譯、測試和運行的時候都要使用該依賴 Jar 包。
- **test**：測試依賴範圍，從字面意思就可以知道此依賴範圍只能用於測試，而在編譯和運行項目時無法使用此類依賴，典型的是 JUnit，它只用於編譯測試代碼和運行測試代碼的時候才需要。
- **provided**：此依賴範圍，對於編譯和測試有效，而對運行時無效。比如 `servlet-api.jar` 在 Tomcat 中已經提供了，我們只需要的是編譯期提供而已。
- **runtime**：運行時依賴範圍，對於測試和運行有效，但是在編譯主代碼時無效，典型的就是 JDBC 驅動實現。
- **system**：系統依賴範圍，使用 system 範圍的依賴時必須通過 systemPath 元素顯示地指定依賴文件的路徑，不依賴 Maven 倉庫解析，所以可能會造成建構的不可移植。

### 傳遞依賴性

### 依賴衝突

**1、對於 Maven 而言，同一個 groupId 同一個 artifactId 下，只能使用一個 version。**

```xml
<dependency>
    <groupId>in.hocg.boot</groupId>
    <artifactId>mybatis-plus-spring-boot-starter</artifactId>
    <version>1.0.48</version>
</dependency>
<!-- 只會使用 1.0.49 這個版本的依賴 -->
<dependency>
    <groupId>in.hocg.boot</groupId>
    <artifactId>mybatis-plus-spring-boot-starter</artifactId>
    <version>1.0.49</version>
</dependency>
```

若相同類型但版本不同的依賴存在於同一個 pom 文件，只會引入後一個聲明的依賴。

**2、項目的兩個依賴同時引入了某個依賴。**

舉個例子，項目存在下面這樣的依賴關係：

```plain
依賴鏈路一：A -> B -> C -> X(1.0)
依賴鏈路二：A -> D -> X(2.0)
```

這兩條依賴路徑上有兩個版本的 X，爲了避免依賴重複，Maven 只會選擇其中的一個進行解析。

**哪個版本的 X 會被 Maven 解析使用呢?**

Maven 在遇到這種問題的時候，會遵循 **路徑最短優先** 和 **聲明順序優先** 兩大原則。解決這個問題的過程也被稱爲 **Maven 依賴調解** 。

**路徑最短優先**

```plain
依賴鏈路一：A -> B -> C -> X(1.0) // dist = 3
依賴鏈路二：A -> D -> X(2.0) // dist = 2
```

依賴鏈路二的路徑最短，因此，X(2.0)會被解析使用。

不過，你也可以發現。路徑最短優先原則並不是通用的，像下面這種路徑長度相等的情況就不能單單通過其解決了：

```plain
依賴鏈路一：A -> B -> X(1.0) // dist = 2
依賴鏈路二：A -> D -> X(2.0) // dist = 2
```

因此，Maven 又定義了聲明順序優先原則。

依賴調解第一原則不能解決所有問題，比如這樣的依賴關係：A->B->Y(1.0)、A-> C->Y(2.0)，Y(1.0)和 Y(2.0)的依賴路徑長度是一樣的，都爲 2。Maven 定義了依賴調解的第二原則：

**聲明順序優先**

在依賴路徑長度相等的前提下，在 `pom.xml` 中依賴聲明的順序決定了誰會被解析使用，順序最前的那個依賴優勝。該例中，如果 B 的依賴聲明在 D 之前，那麼 X (1.0)就會被解析使用。

```xml
<!-- A pom.xml -->
<dependencies>
    ...
    dependency B
    ...
    dependency D
</dependencies>
```

### 排除依賴

單純依賴 Maven 來進行依賴調解，在很多情況下是不適用的，需要我們手動排除依賴。

舉個例子，當前項目存在下面這樣的依賴關係：

```plain
依賴鏈路一：A -> B -> C -> X(1.5) // dist = 3
依賴鏈路二：A -> D -> X(1.0) // dist = 2
```

根據路徑最短優先原則，X(1.0) 會被解析使用，也就是說實際用的是 1.0 版本的 X。

但是！！！這會一些問題：如果 C 依賴用到了 1.5 版本的 X 中才有的一個類，運行項目就會報`NoClassDefFoundError`錯誤。如果 C 依賴用到了 1.5 版本的 X 中才有的一個方法，運行項目就會報`NoSuchMethodError`錯誤。

現在知道爲什麼你的 Maven 項目總是會報`NoClassDefFoundError`和`NoSuchMethodError`錯誤了吧？

**如何解決呢？** 我們可以通過`exclusion`標籤手動將 X(1.0) 給排除。

```xml
<dependency>
    ......
    <exclusions>
      <exclusion>
        <artifactId>x</artifactId>
        <groupId>org.apache.x</groupId>
      </exclusion>
    </exclusions>
</dependency>
```

一般我們在解決依賴衝突的時候，都會優先保留版本較高的。這是因爲大部分 jar 在升級的時候都會做到向下兼容。

如果高版本修改了低版本的一些類或者方法的話，這個時候就不能直接保留高版本了，而是應該考慮優化上層依賴，比如升級上層依賴的版本。

還是上面的例子：

```plain
依賴鏈路一：A -> B -> C -> X(1.5) // dist = 3
依賴鏈路二：A -> D -> X(1.0) // dist = 2
```

我們保留了 1.5 版本的 X，但是這個版本的 X 刪除了 1.0 版本中的某些類。這個時候，我們可以考慮升級 D 的版本到一個 X 兼容的版本。

## Maven 倉庫

在 Maven 世界中，任何一個依賴、插件或者項目構建的輸出，都可以稱爲 **構件** 。

座標和依賴是構件在 Maven 世界中的邏輯表示方式，構件的物理表示方式是文件，Maven 通過倉庫來統一管理這些文件。 任何一個構件都有一組座標唯一標識。有了倉庫之後，無需手動引入構件，我們直接給定構件的座標即可在 Maven 倉庫中找到該構件。

Maven 倉庫分爲：

- **本地倉庫**：運行 Maven 的計算機上的一個目錄，它緩存遠程下載的構件幷包含尚未發佈的臨時構件。`settings.xml` 文件中可以看到 Maven 的本地倉庫路徑配置，默認本地倉庫路徑是在 `${user.home}/.m2/repository`。
- **遠程倉庫**：官方或者其他組織維護的 Maven 倉庫。

Maven 遠程倉庫可以分爲：

- **中央倉庫**：這個倉庫是由 Maven 社區來維護的，裏面存放了絕大多數開源軟件的包，並且是作爲 Maven 的默認配置，不需要開發者額外配置。另外爲了方便查詢，還提供了一個[查詢地址](https://search.maven.org/)，開發者可以通過這個地址更快的搜索需要構件的座標。
- **私服**：私服是一種特殊的遠程 Maven 倉庫，它是架設在局域網內的倉庫服務，私服一般被配置爲互聯網遠程倉庫的鏡像，供局域網內的 Maven 用戶使用。
- **其他的公共倉庫**：有一些公共倉庫是爲了加速訪問（比如阿里雲 Maven 鏡像倉庫）或者部分構件不存在於中央倉庫中。

Maven 依賴包尋找順序：

1. 先去本地倉庫找尋，有的話，直接使用。
2. 本地倉庫沒有找到的話，會去遠程倉庫找尋，下載包到本地倉庫。
3. 遠程倉庫沒有找到的話，會報錯。

## Maven 生命週期

Maven 的生命週期就是爲了對所有的構建過程進行抽象和統一，包含了項目的清理、初始化、編譯、測試、打包、集成測試、驗證、部署和站點生成等幾乎所有構建步驟。

Maven 定義了 3 個生命週期`META-INF/plexus/components.xml`：

- `default` 生命週期
- `clean`生命週期
- `site`生命週期

這些生命週期是相互獨立的，每個生命週期包含多個階段(phase)。並且，這些階段是有序的，也就是說，後面的階段依賴於前面的階段。當執行某個階段的時候，會先執行它前面的階段。

執行 Maven 生命週期的命令格式如下：

```bash
mvn 階段 [階段2] ...[階段n]
```

### default 生命週期

`default`生命週期是在沒有任何關聯插件的情況下定義的，是 Maven 的主要生命週期，用於構建應用程序，共包含 23 個階段。

```xml
<phases>
  <!-- 驗證項目是否正確，並且所有必要的信息可用於完成構建過程 -->
  <phase>validate</phase>
  <!-- 建立初始化狀態，例如設置屬性 -->
  <phase>initialize</phase>
  <!-- 生成要包含在編譯階段的源代碼 -->
  <phase>generate-sources</phase>
  <!-- 處理源代碼 -->
  <phase>process-sources</phase>
  <!-- 生成要包含在包中的資源 -->
  <phase>generate-resources</phase>
  <!-- 將資源複製並處理到目標目錄中，爲打包階段做好準備。 -->
  <phase>process-resources</phase>
  <!-- 編譯項目的源代碼  -->
  <phase>compile</phase>
  <!-- 對編譯生成的文件進行後處理，例如對 Java 類進行字節碼增強/優化 -->
  <phase>process-classes</phase>
  <!-- 生成要包含在編譯階段的任何測試源代碼 -->
  <phase>generate-test-sources</phase>
  <!-- 處理測試源代碼 -->
  <phase>process-test-sources</phase>
  <!-- 生成要包含在編譯階段的測試源代碼 -->
  <phase>generate-test-resources</phase>
  <!-- 處理從測試代碼文件編譯生成的文件 -->
  <phase>process-test-resources</phase>
  <!-- 編譯測試源代碼 -->
  <phase>test-compile</phase>
  <!-- 處理從測試代碼文件編譯生成的文件 -->
  <phase>process-test-classes</phase>
  <!-- 使用合適的單元測試框架（Junit 就是其中之一）運行測試 -->
  <phase>test</phase>
  <!-- 在實際打包之前，執行任何的必要的操作爲打包做準備 -->
  <phase>prepare-package</phase>
  <!-- 獲取已編譯的代碼並將其打包成可分發的格式，例如 JAR、WAR 或 EAR 文件 -->
  <phase>package</phase>
  <!-- 在執行集成測試之前執行所需的操作。 例如，設置所需的環境 -->
  <phase>pre-integration-test</phase>
  <!-- 處理並在必要時部署軟件包到集成測試可以運行的環境 -->
  <phase>integration-test</phase>
  <!-- 執行集成測試後執行所需的操作。 例如，清理環境  -->
  <phase>post-integration-test</phase>
  <!-- 運行任何檢查以驗證打的包是否有效並符合質量標準。 -->
  <phase>verify</phase>
  <!-- 	將包安裝到本地倉庫中，可以作爲本地其他項目的依賴 -->
  <phase>install</phase>
  <!-- 將最終的項目包複製到遠程倉庫中與其他開發者和項目共享 -->
  <phase>deploy</phase>
</phases>
```

根據前面提到的階段間依賴關係理論，當我們執行 `mvn test`命令的時候，會執行從 validate 到 test 的所有階段，這也就解釋了爲什麼執行測試的時候，項目的代碼能夠自動編譯。

### clean 生命週期

clean 生命週期的目的是清理項目，共包含 3 個階段：

1. pre-clean
2. clean
3. post-clean

```xml
<phases>
  <!--  執行一些需要在clean之前完成的工作 -->
  <phase>pre-clean</phase>
  <!--  移除所有上一次構建生成的文件 -->
  <phase>clean</phase>
  <!--  執行一些需要在clean之後立刻完成的工作 -->
  <phase>post-clean</phase>
</phases>
<default-phases>
  <clean>
    org.apache.maven.plugins:maven-clean-plugin:2.5:clean
  </clean>
</default-phases>
```

根據前面提到的階段間依賴關係理論，當我們執行 `mvn clean` 的時候，會執行 clean 生命週期中的 pre-clean 和 clean 階段。

### site 生命週期

site 生命週期的目的是建立和發佈項目站點，共包含 4 個階段：

1. pre-site
2. site
3. post-site
4. site-deploy

```xml
<phases>
  <!--  執行一些需要在生成站點文檔之前完成的工作 -->
  <phase>pre-site</phase>
  <!--  生成項目的站點文檔作 -->
  <phase>site</phase>
  <!--  執行一些需要在生成站點文檔之後完成的工作，並且爲部署做準備 -->
  <phase>post-site</phase>
  <!--  將生成的站點文檔部署到特定的服務器上 -->
  <phase>site-deploy</phase>
</phases>
<default-phases>
  <site>
    org.apache.maven.plugins:maven-site-plugin:3.3:site
  </site>
  <site-deploy>
    org.apache.maven.plugins:maven-site-plugin:3.3:deploy
  </site-deploy>
</default-phases>
```

Maven 能夠基於 `pom.xml` 所包含的信息，自動生成一個友好的站點，方便團隊交流和發佈項目信息。

## Maven 插件

Maven 本質上是一個插件執行框架，所有的執行過程，都是由一個一個插件獨立完成的。像咱們日常使用到的 install、clean、deploy 等命令，其實底層都是一個一個的 Maven 插件。關於 Maven 的核心插件可以參考官方的這篇文檔：<https://maven.apache.org/plugins/index.html> 。

本地默認插件路徑: `${user.home}/.m2/repository/org/apache/maven/plugins`

![](https://oss.javaguide.cn/github/javaguide/tools/maven/maven-plugins.png)

除了 Maven 自帶的插件之外，還有一些三方提供的插件比如單測覆蓋率插件 jacoco-maven-plugin、幫助開發檢測代碼中不合規範的地方的插件 maven-checkstyle-plugin、分析代碼質量的 sonar-maven-plugin。並且，我們還可以自定義插件來滿足自己的需求。

jacoco-maven-plugin 使用示例：

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.jacoco</groupId>
      <artifactId>jacoco-maven-plugin</artifactId>
      <version>0.8.8</version>
      <executions>
        <execution>
          <goals>
            <goal>prepare-agent</goal>
          </goals>
        </execution>
        <execution>
          <id>generate-code-coverage-report</id>
          <phase>test</phase>
          <goals>
            <goal>report</goal>
          </goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

你可以將 Maven 插件理解爲一組任務的集合，用戶可以通過命令行直接運行指定插件的任務，也可以將插件任務掛載到構建生命週期，隨着生命週期運行。

Maven 插件被分爲下面兩種類型：

- **Build plugins**：在構建時執行。
- **Reporting plugins**：在網站生成過程中執行。

## Maven 多模塊管理

多模塊管理簡單地來說就是將一個項目分爲多個模塊，每個模塊只負責單一的功能實現。直觀的表現就是一個 Maven 項目中不止有一個 `pom.xml` 文件，會在不同的目錄中有多個 `pom.xml` 文件，進而實現多模塊管理。

多模塊管理除了可以更加便於項目開發和管理，還有如下好處：

1. 降低代碼之間的耦合性（從類級別的耦合提升到 jar 包級別的耦合）；
2. 減少重複，提升複用性；
3. 每個模塊都可以是自解釋的（通過模塊名或者模塊文檔）；
4. 模塊還規範了代碼邊界的劃分，開發者很容易通過模塊確定自己所負責的內容。

多模塊管理下，會有一個父模塊，其他的都是子模塊。父模塊通常只有一個 `pom.xml`，沒有其他內容。父模塊的 `pom.xml` 一般只定義了各個依賴的版本號、包含哪些子模塊以及插件有哪些。不過，要注意的是，如果依賴只在某個子項目中使用，則可以在子項目的 pom.xml 中直接引入，防止父 pom 的過於臃腫。

如下圖所示，Dubbo 項目就被分成了多個子模塊比如 dubbo-common（公共邏輯模塊）、dubbo-remoting（遠程通訊模塊）、dubbo-rpc（遠程調用模塊）。

![](https://oss.javaguide.cn/github/javaguide/tools/maven/dubbo-maven-multi-module.png)

## 文章推薦

- [安全同學講 Maven 間接依賴場景的仲裁機制 - 阿里開發者 - 2022](https://mp.weixin.qq.com/s/flniMiP-eu3JSBnswfd_Ew)
- [高效使用 Java 構建工具｜ Maven 篇 - 阿里開發者 - 2022](https://mp.weixin.qq.com/s/Wvq7t2FC58jaCh4UFJ6GGQ)
- [安全同學講 Maven 重打包的故事 - 阿里開發者 - 2022](https://mp.weixin.qq.com/s/xsJkB0onUkakrVH0wejcIg)

## 參考

- 《Maven 實戰》
- Introduction to Repositories - Maven 官方文檔：<https://maven.apache.org/guides/introduction/introduction-to-repositories.html>
- Introduction to the Build Lifecycle - Maven 官方文檔：<https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#Lifecycle_Reference>
- Maven 依賴範圍：<http://www.mvnbook.com/maven-dependency.html>
- 解決 maven 依賴衝突，這篇就夠了！：<https://www.cnblogs.com/qdhxhz/p/16363532.html>
- Multi-Module Project with Maven：<https://www.baeldung.com/maven-multi-module>

<!-- @include: @article-footer.snippet.md -->
