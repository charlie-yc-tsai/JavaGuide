---
title: SpringBoot 自動裝配原理詳解
category: 框架
tag:
  - SpringBoot
---

> 作者：[Miki-byte-1024](https://github.com/Miki-byte-1024) & [Snailclimb](https://github.com/Snailclimb)

每次問到 Spring Boot， 面試官非常喜歡問這個問題：“講述一下 SpringBoot 自動裝配原理？”。

我覺得我們可以從以下幾個方面回答：

1. 什麼是 SpringBoot 自動裝配？
2. SpringBoot 是如何實現自動裝配的？如何實現按需加載？
3. 如何實現一個 Starter？

篇幅問題，這篇文章並沒有深入，小夥伴們也可以直接使用 debug 的方式去看看 SpringBoot 自動裝配部分的源代碼。

## 前言

使用過 Spring 的小夥伴，一定有被 XML 配置統治的恐懼。即使 Spring 後面引入了基於註解的配置，我們在開啓某些 Spring 特性或者引入第三方依賴的時候，還是需要用 XML 或 Java 進行顯式配置。

舉個例子。沒有 Spring Boot 的時候，我們寫一個 RestFul Web 服務，還首先需要進行如下配置。

```java
@Configuration
public class RESTConfiguration
{
    @Bean
    public View jsonTemplate() {
        MappingJackson2JsonView view = new MappingJackson2JsonView();
        view.setPrettyPrint(true);
        return view;
    }

    @Bean
    public ViewResolver viewResolver() {
        return new BeanNameViewResolver();
    }
}
```

`spring-servlet.xml`

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
    xmlns:mvc="http://www.springframework.org/schema/mvc"
    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    http://www.springframework.org/schema/context/ http://www.springframework.org/schema/context/spring-context.xsd
    http://www.springframework.org/schema/mvc/ http://www.springframework.org/schema/mvc/spring-mvc.xsd">

    <context:component-scan base-package="com.howtodoinjava.demo" />
    <mvc:annotation-driven />

    <!-- JSON Support -->
    <bean name="viewResolver" class="org.springframework.web.servlet.view.BeanNameViewResolver"/>
    <bean name="jsonTemplate" class="org.springframework.web.servlet.view.json.MappingJackson2JsonView"/>

</beans>
```

但是，Spring Boot 項目，我們只需要添加相關依賴，無需配置，通過啓動下面的 `main` 方法即可。

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

並且，我們通過 Spring Boot 的全局配置文件 `application.properties`或`application.yml`即可對項目進行設置比如更換端口號，配置 JPA 屬性等等。

**爲什麼 Spring Boot 使用起來這麼酸爽呢？** 這得益於其自動裝配。**自動裝配可以說是 Spring Boot 的核心，那究竟什麼是自動裝配呢？**

## 什麼是 SpringBoot 自動裝配？

我們現在提到自動裝配的時候，一般會和 Spring Boot 聯繫在一起。但是，實際上 Spring Framework 早就實現了這個功能。Spring Boot 只是在其基礎上，通過 SPI 的方式，做了進一步優化。

> SpringBoot 定義了一套接口規範，這套規範規定：SpringBoot 在啓動時會掃描外部引用 jar 包中的`META-INF/spring.factories`文件，將文件中配置的類型信息加載到 Spring 容器（此處涉及到 JVM 類加載機制與 Spring 的容器知識），並執行類中定義的各種操作。對於外部 jar 來說，只需要按照 SpringBoot 定義的標準，就能將自己的功能裝置進 SpringBoot。
> 自 Spring Boot 3.0 開始，自動配置包的路徑從`META-INF/spring.factories` 修改爲 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`。

沒有 Spring Boot 的情況下，如果我們需要引入第三方依賴，需要手動配置，非常麻煩。但是，Spring Boot 中，我們直接引入一個 starter 即可。比如你想要在項目中使用 redis 的話，直接在項目中引入對應的 starter 即可。

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

引入 starter 之後，我們通過少量註解和一些簡單的配置就能使用第三方組件提供的功能了。

在我看來，自動裝配可以簡單理解爲：**通過註解或者一些簡單的配置就能在 Spring Boot 的幫助下實現某塊功能。**

## SpringBoot 是如何實現自動裝配的？

我們先看一下 SpringBoot 的核心註解 `SpringBootApplication` 。

```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
<1.>@SpringBootConfiguration
<2.>@ComponentScan
<3.>@EnableAutoConfiguration
public @interface SpringBootApplication {

}

@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Configuration //實際上它也是一個配置類
public @interface SpringBootConfiguration {
}
```

大概可以把 `@SpringBootApplication`看作是 `@Configuration`、`@EnableAutoConfiguration`、`@ComponentScan` 註解的集合。根據 SpringBoot 官網，這三個註解的作用分別是：

- `@EnableAutoConfiguration`：啓用 SpringBoot 的自動配置機制
- `@Configuration`：允許在上下文中註冊額外的 bean 或導入其他配置類
- `@ComponentScan`：掃描被`@Component` (`@Service`,`@Controller`)註解的 bean，註解默認會掃描啓動類所在的包下所有的類 ，可以自定義不掃描某些 bean。如下圖所示，容器中將排除`TypeExcludeFilter`和`AutoConfigurationExcludeFilter`。

![](https://oss.javaguide.cn/p3-juejin/bcc73490afbe4c6ba62acde6a94ffdfd~tplv-k3u1fbpfcp-watermark.png)

`@EnableAutoConfiguration` 是實現自動裝配的重要註解，我們以這個註解入手。

### @EnableAutoConfiguration:實現自動裝配的核心註解

`EnableAutoConfiguration` 只是一個簡單地註解，自動裝配核心功能的實現實際是通過 `AutoConfigurationImportSelector`類。

```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@AutoConfigurationPackage //作用：將main包下的所有組件註冊到容器中
@Import({AutoConfigurationImportSelector.class}) //加載自動裝配類 xxxAutoconfiguration
public @interface EnableAutoConfiguration {
    String ENABLED_OVERRIDE_PROPERTY = "spring.boot.enableautoconfiguration";

    Class<?>[] exclude() default {};

    String[] excludeName() default {};
}
```

我們現在重點分析下`AutoConfigurationImportSelector` 類到底做了什麼？

### AutoConfigurationImportSelector:加載自動裝配類

`AutoConfigurationImportSelector`類的繼承體系如下：

```java
public class AutoConfigurationImportSelector implements DeferredImportSelector, BeanClassLoaderAware, ResourceLoaderAware, BeanFactoryAware, EnvironmentAware, Ordered {

}

public interface DeferredImportSelector extends ImportSelector {

}

public interface ImportSelector {
    String[] selectImports(AnnotationMetadata var1);
}
```

可以看出，`AutoConfigurationImportSelector` 類實現了 `ImportSelector`接口，也就實現了這個接口中的 `selectImports`方法，該方法主要用於**獲取所有符合條件的類的全限定類名，這些類需要被加載到 IoC 容器中**。

```java
private static final String[] NO_IMPORTS = new String[0];

public String[] selectImports(AnnotationMetadata annotationMetadata) {
        // <1>.判斷自動裝配開關是否打開
        if (!this.isEnabled(annotationMetadata)) {
            return NO_IMPORTS;
        } else {
          //<2>.獲取所有需要裝配的bean
            AutoConfigurationMetadata autoConfigurationMetadata = AutoConfigurationMetadataLoader.loadMetadata(this.beanClassLoader);
            AutoConfigurationImportSelector.AutoConfigurationEntry autoConfigurationEntry = this.getAutoConfigurationEntry(autoConfigurationMetadata, annotationMetadata);
            return StringUtils.toStringArray(autoConfigurationEntry.getConfigurations());
        }
    }
```

這裏我們需要重點關注一下`getAutoConfigurationEntry()`方法，這個方法主要負責加載自動配置類的。

該方法調用鏈如下：

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/3c1200712655443ca4b38500d615bb70~tplv-k3u1fbpfcp-watermark.png)

現在我們結合`getAutoConfigurationEntry()`的源碼來詳細分析一下：

```java
private static final AutoConfigurationEntry EMPTY_ENTRY = new AutoConfigurationEntry();

AutoConfigurationEntry getAutoConfigurationEntry(AutoConfigurationMetadata autoConfigurationMetadata, AnnotationMetadata annotationMetadata) {
        //<1>.
        if (!this.isEnabled(annotationMetadata)) {
            return EMPTY_ENTRY;
        } else {
            //<2>.
            AnnotationAttributes attributes = this.getAttributes(annotationMetadata);
            //<3>.
            List<String> configurations = this.getCandidateConfigurations(annotationMetadata, attributes);
            //<4>.
            configurations = this.removeDuplicates(configurations);
            Set<String> exclusions = this.getExclusions(annotationMetadata, attributes);
            this.checkExcludedClasses(configurations, exclusions);
            configurations.removeAll(exclusions);
            configurations = this.filter(configurations, autoConfigurationMetadata);
            this.fireAutoConfigurationImportEvents(configurations, exclusions);
            return new AutoConfigurationImportSelector.AutoConfigurationEntry(configurations, exclusions);
        }
    }
```

**第 1 步**:

判斷自動裝配開關是否打開。默認`spring.boot.enableautoconfiguration=true`，可在 `application.properties` 或 `application.yml` 中設置

![](https://oss.javaguide.cn/p3-juejin/77aa6a3727ea4392870f5cccd09844ab~tplv-k3u1fbpfcp-watermark.png)

**第 2 步**：

用於獲取`EnableAutoConfiguration`註解中的 `exclude` 和 `excludeName`。

![](https://oss.javaguide.cn/p3-juejin/3d6ec93bbda1453aa08c52b49516c05a~tplv-k3u1fbpfcp-zoom-1.png)

**第 3 步**

獲取需要自動裝配的所有配置類，讀取`META-INF/spring.factories`

```plain
spring-boot/spring-boot-project/spring-boot-autoconfigure/src/main/resources/META-INF/spring.factories
```

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/58c51920efea4757aa1ec29c6d5f9e36~tplv-k3u1fbpfcp-watermark.png)

從下圖可以看到這個文件的配置內容都被我們讀取到了。`XXXAutoConfiguration`的作用就是按需加載組件。

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/94d6e1a060ac41db97043e1758789026~tplv-k3u1fbpfcp-watermark.png)

不光是這個依賴下的`META-INF/spring.factories`被讀取到，所有 Spring Boot Starter 下的`META-INF/spring.factories`都會被讀取到。

所以，你可以清楚滴看到， druid 數據庫連接池的 Spring Boot Starter 就創建了`META-INF/spring.factories`文件。

如果，我們自己要創建一個 Spring Boot Starter，這一步是必不可少的。

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/68fa66aeee474b0385f94d23bcfe1745~tplv-k3u1fbpfcp-watermark.png)

**第 4 步**：

到這裏可能面試官會問你:“`spring.factories`中這麼多配置，每次啓動都要全部加載麼？”。

很明顯，這是不現實的。我們 debug 到後面你會發現，`configurations` 的值變小了。

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/267f8231ae2e48d982154140af6437b0~tplv-k3u1fbpfcp-watermark.png)

因爲，這一步有經歷了一遍篩選，`@ConditionalOnXXX` 中的所有條件都滿足，該類纔會生效。

```java
@Configuration
// 檢查相關的類：RabbitTemplate 和 Channel是否存在
// 存在纔會加載
@ConditionalOnClass({ RabbitTemplate.class, Channel.class })
@EnableConfigurationProperties(RabbitProperties.class)
@Import(RabbitAnnotationDrivenConfiguration.class)
public class RabbitAutoConfiguration {
}
```

有興趣的童鞋可以詳細瞭解下 Spring Boot 提供的條件註解

- `@ConditionalOnBean`：當容器裏有指定 Bean 的條件下
- `@ConditionalOnMissingBean`：當容器裏沒有指定 Bean 的情況下
- `@ConditionalOnSingleCandidate`：當指定 Bean 在容器中只有一個，或者雖然有多個但是指定首選 Bean
- `@ConditionalOnClass`：當類路徑下有指定類的條件下
- `@ConditionalOnMissingClass`：當類路徑下沒有指定類的條件下
- `@ConditionalOnProperty`：指定的屬性是否有指定的值
- `@ConditionalOnResource`：類路徑是否有指定的值
- `@ConditionalOnExpression`：基於 SpEL 表達式作爲判斷條件
- `@ConditionalOnJava`：基於 Java 版本作爲判斷條件
- `@ConditionalOnJndi`：在 JNDI 存在的條件下差在指定的位置
- `@ConditionalOnNotWebApplication`：當前項目不是 Web 項目的條件下
- `@ConditionalOnWebApplication`：當前項目是 Web 項 目的條件下

## 如何實現一個 Starter

光說不練假把式，現在就來擼一個 starter，實現自定義線程池

第一步，創建`threadpool-spring-boot-starter`工程

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/1ff0ebe7844f40289eb60213af72c5a6~tplv-k3u1fbpfcp-watermark.png)

第二步，引入 Spring Boot 相關依賴

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/5e14254276604f87b261e5a80a354cc0~tplv-k3u1fbpfcp-watermark.png)

第三步，創建`ThreadPoolAutoConfiguration`

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/1843f1d12c5649fba85fd7b4e4a59e39~tplv-k3u1fbpfcp-watermark.png)

第四步，在`threadpool-spring-boot-starter`工程的 resources 包下創建`META-INF/spring.factories`文件

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/97b738321f1542ea8140484d6aaf0728~tplv-k3u1fbpfcp-watermark.png)

最後新建工程引入`threadpool-spring-boot-starter`

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/edcdd8595a024aba85b6bb20d0e3fed4~tplv-k3u1fbpfcp-watermark.png)

測試通過！！！

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/9a265eea4de742a6bbdbbaa75f437307~tplv-k3u1fbpfcp-watermark.png)

## 總結

Spring Boot 通過`@EnableAutoConfiguration`開啓自動裝配，通過 SpringFactoriesLoader 最終加載`META-INF/spring.factories`中的自動配置類實現自動裝配，自動配置類其實就是通過`@Conditional`按需加載的配置類，想要其生效必須引入`spring-boot-starter-xxx`包實現起步依賴

<!-- @include: @article-footer.snippet.md -->
