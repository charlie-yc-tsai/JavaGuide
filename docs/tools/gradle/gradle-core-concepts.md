---
title: Gradle核心概念總結
category: 開發工具
head:
  - - meta
    - name: keywords
      content: Gradle,Groovy,Gradle Wrapper,Gradle 包裝器,Gradle 插件
  - - meta
    - name: description
      content: Gradle 就是一個運行在 JVM 上的自動化的項目構建工具，用來幫助我們自動構建項目。
---

> 這部分內容主要根據 Gradle 官方文檔整理，做了對應的刪減，主要保留比較重要的部分，不涉及實戰，主要是一些重要概念的介紹。

Gradle 這部分內容屬於可選內容，可以根據自身需求決定是否學習，目前國內還是使用 Maven 普遍一些。

## Gradle 介紹

Gradle 官方文檔是這樣介紹的 Gradle 的：

> Gradle is an open-source [build automation](https://en.wikipedia.org/wiki/Build_automation) tool flexible enough to build almost any type of software. Gradle makes few assumptions about what you’re trying to build or how to build it. This makes Gradle particularly flexible.
>
> Gradle 是一個開源的構建自動化工具，它足夠靈活，可以構建幾乎任何類型的軟件。Gradle 對你要構建什麼或者如何構建它做了很少的假設。這使得 Gradle 特別靈活。

簡單來說，Gradle 就是一個運行在 JVM 上的自動化的項目構建工具，用來幫助我們自動構建項目。

對於開發者來說，Gradle 的主要作用主要有 3 個：

1. **項目構建**：提供標準的、跨平臺的自動化項目構建方式。
2. **依賴管理**：方便快捷的管理項目依賴的資源（jar 包），避免資源間的版本衝突問題。
3. **統一開發結構**：提供標準的、統一的項目結構。

Gradle 構建腳本是使用 Groovy 或 Kotlin 語言編寫的，表達能力非常強，也足夠靈活。

## Groovy 介紹

Gradle 是運行在 JVM 上的一個程序，它可以使用 Groovy 來編寫構建腳本。

Groovy 是運行在 JVM 上的腳本語言，是基於 Java 擴展的動態語言，它的語法和 Java 非常的相似，可以使用 Java 的類庫。Groovy 可以用於面向對象編程，也可以用作純粹的腳本語言。在語言的設計上它吸納了 Java、Python、Ruby 和 Smalltalk 語言的優秀特性，比如動態類型轉換、閉包和元編程支持。

我們可以用學習 Java 的方式去學習 Groovy ，學習成本相對來說還是比較低的，即使開發過程中忘記 Groovy 語法，也可以用 Java 語法繼續編碼。

基於 JVM 的語言有很多種比如 Groovy，Kotlin，Java，Scala，他們最終都會編譯生成 Java 字節碼文件並在 JVM 上運行。

## Gradle 優勢

Gradle 是新一代的構建系統，具有高效和靈活等諸多優勢，廣泛用於 Java 開發。不僅 Android 將其作爲官方構建系統, 越來越多的 Java 項目比如 Spring Boot 也慢慢遷移到 Gradle。

- 在靈活性上，Gradle 支持基於 Groovy 語言編寫腳本，側重於構建過程的靈活性，適合於構建複雜度較高的項目，可以完成非常複雜的構建。
- 在粒度性上，Gradle 構建的粒度細化到了每一個 task 之中。並且它所有的 Task 源碼都是開源的，在我們掌握了這一整套打包流程後，我們就可以通過去修改它的 Task 去動態改變其執行流程。
- 在擴展性上，Gradle 支持插件機制，所以我們可以複用這些插件，就如同複用庫一樣簡單方便。

## Gradle Wrapper 介紹

Gradle 官方文檔是這樣介紹的 Gradle Wrapper 的：

> The recommended way to execute any Gradle build is with the help of the Gradle Wrapper (in short just “Wrapper”). The Wrapper is a script that invokes a declared version of Gradle, downloading it beforehand if necessary. As a result, developers can get up and running with a Gradle project quickly without having to follow manual installation processes saving your company time and money.
>
> 執行 Gradle 構建的推薦方法是藉助 Gradle Wrapper(簡而言之就是“Wrapper”)。Wrapper 它是一個腳本，調用了已經聲明的 Gradle 版本，如果需要的話，可以預先下載它。因此，開發人員可以快速啓動並運行 Gradle 項目，而不必遵循手動安裝過程，從而爲公司節省時間和金錢。

我們可以稱 Gradle Wrapper 爲 Gradle 包裝器，它將 Gradle 再次包裝，讓所有的 Gradle 構建方法在 Gradle 包裝器的幫助下運行。

Gradle Wrapper 的工作流程圖如下（圖源[Gradle Wrapper 官方文檔介紹](https://docs.gradle.org/current/userguide/gradle_wrapper.html)）：

![包裝器工作流程](https://oss.javaguide.cn/github/javaguide/csdn/efa7a0006b04051e2b84cd116c6ccdfc.png)

整個流程主要分爲下面 3 步：

1. 首先當我們剛創建的時候，如果指定的版本沒有被下載，就先會去 Gradle 的服務器中下載對應版本的壓縮包；
2. 下載完成後需要先進行解壓縮並且執行批處理文件；
3. 後續項目每次構建都會重用這個解壓過的 Gradle 版本。

Gradle Wrapper 會給我們帶來下面這些好處：

1. 在給定的 Gradle 版本上標準化項目，從而實現更可靠和健壯的構建。
2. 可以讓我們的電腦中不安裝 Gradle 環境也可以運行 Gradle 項目。
3. 爲不同的用戶和執行環境（例如 IDE 或持續集成服務器）提供新的 Gradle 版本就像更改 Wrapper 定義一樣簡單。

### 生成 Gradle Wrapper

如果想要生成 Gradle Wrapper 的話，需要本地配置好 Gradle 環境變量。Gradle 中已經內置了 Wrapper Task，在項目根目錄執行執行`gradle wrapper`命令即可幫助我們生成 Gradle Wrapper。

執行命令 `gradle wrapper` 命令時可以指定一些參數來控制 wrapper 的生成。具體有如下兩個配置參數：

- `--gradle-version` 用於指定使用的 Gradle 的版本
- `--gradle-distribution-url` 用於指定下載 Gradle 版本的 URL，該值的規則是 `http://services.gradle.org/distributions/gradle-${gradleVersion}-bin.zip`

執行`gradle wrapper`命令之後，Gradle Wrapper 就生成完成了，項目根目錄中生成如下文件：

```plain
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew
└── gradlew.bat
```

每個文件的含義如下：

- `gradle-wrapper.jar`：包含了 Gradle 運行時的邏輯代碼。
- `gradle-wrapper.properties`：定義了 Gradle 的版本號和 Gradle 運行時的行爲屬性。
- `gradlew`：Linux 平臺下，用於執行 Gralde 命令的包裝器腳本。
- `gradlew.bat`：Windows 平臺下，用於執行 Gralde 命令的包裝器腳本。

`gradle-wrapper.properties` 文件的內容如下：

```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-6.0.1-bin.zip
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

- `distributionBase`：Gradle 解包後存儲的父目錄。
- `distributionPath`：`distributionBase`指定目錄的子目錄。`distributionBase+distributionPath`就是 Gradle 解包後的存放的具體目錄。
- `distributionUrl`：Gradle 指定版本的壓縮包下載地址。
- `zipStoreBase`：Gradle 壓縮包下載後存儲父目錄。
- `zipStorePath`：`zipStoreBase`指定目錄的子目錄。`zipStoreBase+zipStorePath`就是 Gradle 壓縮包的存放位置。

### 更新 Gradle Wrapper

更新 Gradle Wrapper 有 2 種方式：

1. 接修改`distributionUrl`字段，然後執行 Gradle 命令。
2. 執行 gradlew 命令`gradlew wrapper –-gradle-version [version]`。

下面的命令會將 Gradle 版本升級爲 7.6。

```shell
gradlew wrapper --gradle-version 7.6
```

`gradle-wrapper.properties` 文件中的 `distributionUrl` 屬性也發生了改變。

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-7.6-all.zip
```

### 自定義 Gradle Wrapper

Gradle 已經內置了 Wrapper Task，因此構建 Gradle Wrapper 會生成 Gradle Wrapper 的屬性文件，這個屬性文件可以通過自定義 Wrapper Task 來設置。比如我們想要修改要下載的 Gralde 版本爲 7.6，可以這麼設置：

```javascript
task wrapper(type: Wrapper) {
    gradleVersion = '7.6'
}
```

也可以設置 Gradle 發行版壓縮包的下載地址和 Gradle 解包後的本地存儲路徑等配置。

```groovy
task wrapper(type: Wrapper) {
    gradleVersion = '7.6'
    distributionUrl = '../../gradle-7.6-bin.zip'
    distributionPath=wrapper/dists
}
```

`distributionUrl` 屬性可以設置爲本地的項目目錄，你也可以設置爲網絡地址。

## Gradle 任務

在 Gradle 中，任務(Task)是構建執行的單個工作單元。

Gradle 的構建是基於 Task 進行的，當你運行項目的時候，實際就是在執行了一系列的 Task 比如編譯 Java 源碼的 Task、生成 jar 文件的 Task。

Task 的聲明方式如下（還有其他幾種聲明方式）：

```groovy
// 聲明一個名字爲 helloTask 的 Task
task helloTask{
     doLast{
       println "Hello"
     }
}
```

創建一個 Task 後，可以根據需要給 Task 添加不同的 Action，上面的“doLast”就是給隊列尾增加一個 Action。

```groovy
 //在Action 隊列頭部添加Action
 Task doFirst(Action<? super Task> action);
 Task doFirst(Closure action);

 //在Action 隊列尾部添加Action
 Task doLast(Action<? super Task> action);
 Task doLast(Closure action);

 //刪除所有的Action
 Task deleteAllActions();
```

一個 Task 中可以有多個 Acton，從隊列頭部開始向隊列尾部執行 Acton。

Action 代表的是一個個函數、方法，每個 Task 都是一堆 Action 按序組成的執行圖。

Task 聲明依賴的關鍵字是`dependsOn`，支持聲明一個或多個依賴：

```groovy
task first {
 doLast {
        println "+++++first+++++"
    }
}
task second {
 doLast {
        println "+++++second+++++"
    }
}

// 指定多個 task 依賴
task print(dependsOn :[second,first]) {
 doLast {
      logger.quiet "指定多個task依賴"
    }
}

// 指定一個 task 依賴
task third(dependsOn : print) {
 doLast {
      println '+++++third+++++'
    }
}
```

執行 Task 之前，會先執行它的依賴 Task。

我們還可以設置默認 Task，腳本中我們不調用默認 Task ，也會執行。

```groovy
defaultTasks 'clean', 'run'

task clean {
    doLast {
        println 'Default Cleaning!'
    }
}

task run {
    doLast {
        println 'Default Running!'
    }
}
```

Gradle 本身也內置了很多 Task 比如 copy（複製文件）、delete（刪除文件）。

```groovy
task deleteFile(type: Delete) {
    delete "C:\\Users\\guide\\Desktop\\test"
}
```

## Gradle 插件

Gradle 提供的是一套核心的構建機制，而 Gradle 插件則是運行在這套機制上的一些具體構建邏輯，其本質上和 `.gradle` 文件是相同。你可以將 Gradle 插件看作是封裝了一系列 Task 並執行的工具。

Gradle 插件主要分爲兩類：

- 腳本插件：腳本插件就是一個普通的腳本文件，它可以被導入都其他構建腳本中。
- 二進制插件 / 對象插件：在一個單獨的插件模塊中定義，其他模塊通過 Plugin ID 應用插件。因爲這種方式發佈和複用更加友好，我們一般接觸到的 Gradle 插件都是指二進制插件的形式。

雖然 Gradle 插件與 .gradle 文件本質上沒有區別，`.gradle` 文件也能實現 Gradle 插件類似的功能。但是，Gradle 插件使用了獨立模塊封裝構建邏輯，無論是從開發開始使用來看，Gradle 插件的整體體驗都更友好。

- **邏輯複用：** 將相同的邏輯提供給多個相似項目複用，減少重複維護類似邏輯開銷。當然 .gradle 文件也能做到邏輯複用，但 Gradle 插件的封裝性更好；
- **組件發佈：** 可以將插件發佈到 Maven 倉庫進行管理，其他項目可以使用插件 ID 依賴。當然 .gradle 文件也可以放到一個遠程路徑被其他項目引用；
- **構建配置：** Gradle 插件可以聲明插件擴展來暴露可配置的屬性，提供定製化能力。當然 .gradle 文件也可以做到，但實現會麻煩些。

## Gradle 構建生命週期

Gradle 構建的生命週期有三個階段：**初始化階段，配置階段**和**運行階段**。

![](https://oss.javaguide.cn/github/javaguide/csdn/dadbdf59fccd9a2ebf60a2d018541e52.png)

在初始化階段與配置階段之間、配置階段結束之後、執行階段結束之後，我們都可以加一些定製化的 Hook。

![](https://oss.javaguide.cn/github/javaguide/csdn/5c297ccc4dac83229ff3e19caee9d1d2.png)

### 初始化階段

Gradle 支持單項目和多項目構建。在初始化階段，Gradle 確定哪些項目將參與構建，併爲每個項目創建一個 [Project 實例](https://docs.gradle.org/current/dsl/org.gradle.api.Project.html) 。本質上也就是執行 `settings.gradle` 腳本，從而讀取整個項目中有多少個 Project 實例。

### 配置階段

在配置階段，Gradle 會解析每個工程的 `build.gradle` 文件，創建要執行的任務子集和確定各種任務之間的關係，以供執行階段按照順序執行，並對任務的做一些初始化配置。

每個 `build.gradle` 對應一個 Project 對象，配置階段執行的代碼包括 `build.gradle` 中的各種語句、閉包以及 Task 中的配置語句。

在配置階段結束後，Gradle 會根據 Task 的依賴關係會創建一個 **有向無環圖** 。

### 運行階段

在運行階段，Gradle 根據配置階段創建和配置的要執行的任務子集，執行任務。

## 參考

- Gradle 官方文檔：<https://docs.gradle.org/current/userguide/userguide.html>
- Gradle 入門教程：<https://www.imooc.com/wiki/gradlebase>
- Groovy 快速入門看這篇就夠了：<https://cloud.tencent.com/developer/article/1358357>
- 【Gradle】Gradle 的生命週期詳解：<https://juejin.cn/post/7067719629874921508>
- 手把手帶你自定義 Gradle 插件 —— Gradle 系列(2)：<https://www.cnblogs.com/pengxurui/p/16281537.html>
- Gradle 爬坑指南 -- 理解 Plugin、Task、構建流程：<https://juejin.cn/post/6889090530593112077>

<!-- @include: @article-footer.snippet.md -->
