---
title: Maven最佳實踐
category: 開發工具
head:
  - - meta
    - name: keywords
      content: Maven座標,Maven倉庫,Maven生命週期,Maven多模塊管理
  - - meta
    - name: description
      content: Maven 是一種廣泛使用的 Java 項目構建自動化工具。它簡化了構建過程並幫助管理依賴關係，使開發人員的工作更輕鬆。在這篇博文中，我們將討論一些最佳實踐、提示和技巧，以優化我們在項目中對 Maven 的使用並改善我們的開發體驗。
---

> 本文由 JavaGuide 翻譯並完善，原文地址：<https://medium.com/@AlexanderObregon/maven-best-practices-tips-and-tricks-for-java-developers-438eca03f72b> 。

Maven 是一種廣泛使用的 Java 項目構建自動化工具。它簡化了構建過程並幫助管理依賴關係，使開發人員的工作更輕鬆。Maven 詳細介紹可以參考我寫的這篇 [Maven 核心概念總結](./maven-core-concepts.md) 。

這篇文章不會涉及到 Maven 概念的介紹，主要討論一些最佳實踐、建議和技巧，以優化我們在項目中對 Maven 的使用並改善我們的開發體驗。

## Maven 標準目錄結構

Maven 遵循標準目錄結構來保持項目之間的一致性。遵循這種結構可以讓其他開發人員更輕鬆地理解我們的項目。

Maven 項目的標準目錄結構如下：

```groovy
src/
  main/
    java/
    resources/
  test/
    java/
    resources/
pom.xml
```

- `src/main/java`：源代碼目錄
- `src/main/resources`：資源文件目錄
- `src/test/java`：測試代碼目錄
- `src/test/resources`：測試資源文件目錄

這只是一個最簡單的 Maven 項目目錄示例。實際項目中，我們還會根據項目規範去做進一步的細分。

## 指定 Maven 編譯器插件

默認情況下，Maven 使用 Java5 編譯我們的項目。要使用不同的 JDK 版本，請在 `pom.xml` 文件中配置 Maven 編譯器插件。

例如，如果你想要使用 Java8 來編譯你的項目，你可以在`<build>`標籤下添加以下的代碼片段：

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-compiler-plugin</artifactId>
      <version>3.8.1</version>
      <configuration>
        <source>1.8</source>
        <target>1.8</target>
      </configuration>
    </plugin>
  </plugins>
</build>
```

這樣，Maven 就會使用 Java8 的編譯器來編譯你的項目。如果你想要使用其他版本的 JDK，你只需要修改`<source>`和`<target>`標籤的值即可。例如，如果你想要使用 Java11，你可以將它們的值改爲 11。

## 有效管理依賴關係

Maven 的依賴管理系統是其最強大的功能之一。在頂層 pom 文件中，通過標籤 `dependencyManagement` 定義公共的依賴關係，這有助於避免衝突並確保所有模塊使用相同版本的依賴項。

例如，假設我們有一個父模塊和兩個子模塊 A 和 B，我們想要在所有模塊中使用 JUnit 5.7.2 作爲測試框架。我們可以在父模塊的`pom.xml`文件中使用`<dependencyManagement>`標籤來定義 JUnit 的版本：

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.7.2</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

在子模塊 A 和 B 的 `pom.xml` 文件中，我們只需要引用 JUnit 的 `groupId` 和 `artifactId` 即可:

```xml
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
  </dependency>
</dependencies>
```

## 針對不同環境使用配置文件

Maven 配置文件允許我們配置不同環境的構建設置，例如開發、測試和生產。在 `pom.xml` 文件中定義配置文件並使用命令行參數激活它們：

```xml
<profiles>
  <profile>
    <id>development</id>
    <activation>
      <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
      <environment>dev</environment>
    </properties>
  </profile>
  <profile>
    <id>production</id>
    <properties>
      <environment>prod</environment>
    </properties>
  </profile>
</profiles>
```

使用命令行激活配置文件：

```bash
mvn clean install -P production
```

## 保持 pom.xml 乾淨且井然有序

組織良好的 `pom.xml` 文件更易於維護和理解。以下是維護乾淨的 `pom.xml` 的一些技巧：

- 將相似的依賴項和插件組合在一起。
- 使用註釋來描述特定依賴項或插件的用途。
- 將插件和依賴項的版本號保留在 `<properties>` 標籤內以便於管理。

```xml
<properties>
  <junit.version>5.7.0</junit.version>
  <mockito.version>3.9.0</mockito.version>
</properties>
```

## 使用 Maven Wrapper

Maven Wrapper 是一個用於管理和使用 Maven 的工具，它允許在沒有預先安裝 Maven 的情況下運行和構建 Maven 項目。

Maven 官方文檔是這樣介紹 Maven Wrapper 的：

> The Maven Wrapper is an easy way to ensure a user of your Maven build has everything necessary to run your Maven build.
>
> Maven Wrapper 是一種簡單的方法，可以確保 Maven 構建的用戶擁有運行 Maven 構建所需的一切。

Maven Wrapper 可以確保構建過程使用正確的 Maven 版本，非常方便。要使用 Maven Wrapper，請在項目目錄中運行以下命令：

```bash
mvn wrapper:wrapper
```

此命令會在我們的項目中生成 Maven Wrapper 文件。現在我們可以使用 `./mvnw` （或 Windows 上的 `./mvnw.cmd`）而不是 `mvn` 來執行 Maven 命令。

## 通過持續集成實現構建自動化

將 Maven 項目與持續集成 (CI) 系統（例如 Jenkins 或 GitHub Actions）集成，可確保自動構建、測試和部署我們的代碼。CI 有助於及早發現問題並在整個團隊中提供一致的構建流程。以下是 Maven 項目的簡單 GitHub Actions 工作流程示例：

```groovy
name: Java CI with Maven

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up JDK 11
      uses: actions/setup-java@v2
      with:
        java-version: '11'
        distribution: 'adopt'

    - name: Build with Maven
      run: ./mvnw clean install
```

## 利用 Maven 插件獲得附加功能

有許多 Maven 插件可用於擴展 Maven 的功能。一些流行的插件包括（前三個是 Maven 自帶的插件，後三個是第三方提供的插件）：

- maven-surefire-plugin：配置並執行單元測試。
- maven-failsafe-plugin：配置並執行集成測試。
- maven-javadoc-plugin：生成 Javadoc 格式的項目文檔。
- maven-checkstyle-plugin：強制執行編碼標準和最佳實踐。
- jacoco-maven-plugin: 單測覆蓋率。
- sonar-maven-plugin：分析代碼質量。
- ……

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

如果這些已有的插件無法滿足我們的需求，我們還可以自定義插件。

探索可用的插件並在 `pom.xml` 文件中配置它們以增強我們的開發過程。

## 總結

Maven 是一個強大的工具，可以簡化 Java 項目的構建過程和依賴關係管理。通過遵循這些最佳實踐和技巧，我們可以優化 Maven 的使用並改善我們的 Java 開發體驗。請記住使用標準目錄結構，有效管理依賴關係，利用不同環境的配置文件，並將項目與持續集成系統集成，以確保構建一致。
