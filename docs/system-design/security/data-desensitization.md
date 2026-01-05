---
title: 數據脫敏方案總結
category: 系統設計
tag:
  - 安全
---

<!-- @include: @article-header.snippet.md -->

> 本文轉載完善自[Hutool：一行代碼搞定數據脫敏 - 京東雲開發者](https://mp.weixin.qq.com/s/1qFWczesU50ndPPLtABHFg)。

## 什麼是數據脫敏

### 數據脫敏的定義

數據脫敏百度百科中是這樣定義的：

> 數據脫敏，指對某些敏感信息通過脫敏規則進行數據的變形，實現敏感隱私數據的可靠保護。這樣就可以在開發、測試和其它非生產環境以及外包環境中安全地使用脫敏後的真實數據集。在涉及客戶安全數據或者一些商業性敏感數據的情況下，在不違反系統規則條件下，對真實數據進行改造並提供測試使用，如身份證號、手機號、卡號、客戶號等個人信息都需要進行數據脫敏。是數據庫安全技術之一。

總的來說，數據脫敏是指對某些敏感信息通過脫敏規則進行數據的變形，實現敏感隱私數據的可靠保護。

在數據脫敏過程中，通常會採用不同的算法和技術，以根據不同的需求和場景對數據進行處理。例如，對於身份證號碼，可以使用掩碼算法（masking）將前幾位數字保留，其他位用 “X” 或 "\*" 代替；對於姓名，可以使用僞造（pseudonymization）算法，將真實姓名替換成隨機生成的假名。

### 常用脫敏規則

常用脫敏規則是爲了保護敏感數據的安全性，在處理和存儲敏感數據時對其進行變換或修改。

下面是幾種常見的脫敏規則：

- 替換(常用)：將敏感數據中的特定字符或字符序列替換爲其他字符。例如，將信用卡號中的中間幾位數字替換爲星號（\*）或其他字符。
- 刪除：將敏感數據中的部分內容隨機刪除。比如，將電話號碼的隨機 3 位數字進行刪除。
- 重排：將原始數據中的某些字符或字段的順序打亂。例如，將身份證號碼的隨機位交錯互換。
- 加噪：在數據中注入一些誤差或者噪音，達到對數據脫敏的效果。例如，在敏感數據中添加一些隨機生成的字符。
- 加密（常用）：使用加密算法將敏感數據轉換爲密文。例如，將銀行卡號用 MD5 或 SHA-256 等哈希函數進行散列。常見加密算法總結可以參考這篇文章：<https://javaguide.cn/system-design/security/encryption-algorithms.html> 。
- ……

## 常用脫敏工具

### Hutool

Hutool 一個 Java 基礎工具類，對文件、流、加密解密、轉碼、正則、線程、XML 等 JDK 方法進行封裝，組成各種 Util 工具類，同時提供以下組件：

|        模塊        |                                     介紹                                      |
| :----------------: | :---------------------------------------------------------------------------: |
|     hutool-aop     |                   JDK 動態代理封裝，提供非 IOC 下的切面支持                   |
| hutool-bloomFilter |                    布隆過濾，提供一些 Hash 算法的布隆過濾                     |
|    hutool-cache    |                                 簡單緩存實現                                  |
|    hutool-core     |                   核心，包括 Bean 操作、日期、各種 Util 等                    |
|    hutool-cron     |                 定時任務模塊，提供類 Crontab 表達式的定時任務                 |
|   hutool-crypto    |                 加密解密模塊，提供對稱、非對稱和摘要算法封裝                  |
|     hutool-db      |                 JDBC 封裝後的數據操作，基於 ActiveRecord 思想                 |
|     hutool-dfa     |                          基於 DFA 模型的多關鍵字查找                          |
|    hutool-extra    | 擴展模塊，對第三方封裝（模板引擎、郵件、Servlet、二維碼、Emoji、FTP、分詞等） |
|    hutool-http     |                   基於 HttpUrlConnection 的 Http 客戶端封裝                   |
|     hutool-log     |                          自動識別日誌實現的日誌門面                           |
|   hutool-script    |                         腳本執行封裝，例如 Javascript                         |
|   hutool-setting   |                功能更強大的 Setting 配置文件和 Properties 封裝                |
|   hutool-system    |                        系統參數調用封裝（JVM 信息等）                         |
|    hutool-json     |                                   JSON 實現                                   |
|   hutool-captcha   |                                圖片驗證碼實現                                 |
|     hutool-poi     |                       針對 POI 中 Excel 和 Word 的封裝                        |
|   hutool-socket    |                    基於 Java 的 NIO 和 AIO 的 Socket 封裝                     |
|     hutool-jwt     |                         JSON Web Token (JWT) 封裝實現                         |

可以根據需求對每個模塊單獨引入，也可以通過引入`hutool-all`方式引入所有模塊，本文所使用的數據脫敏工具就是在 `hutool.core` 模塊。

現階段最新版本的 Hutool 支持的脫敏數據類型如下，基本覆蓋了常見的敏感信息。

1. 用戶 id
2. 中文姓名
3. 身份證號
4. 座機號
5. 手機號
6. 地址
7. 電子郵件
8. 密碼
9. 中國大陸車牌，包含普通車輛、新能源車輛
10. 銀行卡

#### 一行代碼實現脫敏

Hutool 提供的脫敏方法如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/system-design/security/2023-08-01-10-2119fnVCIDozqHgRGx.png)

注意：Hutool 脫敏是通過 \* 來代替敏感信息的，具體實現是在 StrUtil.hide 方法中，如果我們想要自定義隱藏符號，則可以把 Hutool 的源碼拷出來，重新實現即可。

這裏以手機號、銀行卡號、身份證號、密碼信息的脫敏爲例，下面是對應的測試代碼。

```java
import cn.hutool.core.util.DesensitizedUtil;
import org.junit.Test;
import org.springframework.boot.test.context.Spring BootTest;

/**
 *
 * @description: Hutool實現數據脫敏
 */
@Spring BootTest
public class HuToolDesensitizationTest {

    @Test
    public void testPhoneDesensitization(){
        String phone="13723231234";
        System.out.println(DesensitizedUtil.mobilePhone(phone)); //輸出：137****1234
    }
    @Test
    public void testBankCardDesensitization(){
        String bankCard="6217000130008255666";
        System.out.println(DesensitizedUtil.bankCard(bankCard)); //輸出：6217 **** **** *** 5666
    }

    @Test
    public void testIdCardNumDesensitization(){
        String idCardNum="411021199901102321";
        //只顯示前4位和後2位
        System.out.println(DesensitizedUtil.idCardNum(idCardNum,4,2)); //輸出：4110************21
    }
    @Test
    public void testPasswordDesensitization(){
        String password="www.jd.com_35711";
        System.out.println(DesensitizedUtil.password(password)); //輸出：****************
    }
}
```

以上就是使用 Hutool 封裝好的工具類實現數據脫敏。

#### 配合 JackSon 通過註解方式實現脫敏

現在有了數據脫敏工具類，如果前端需要顯示數據數據的地方比較多，我們不可能在每個地方都調用一個工具類，這樣就顯得代碼太冗餘了，那我們如何通過註解的方式優雅的完成數據脫敏呢？

如果項目是基於 Spring Boot 的 web 項目，則可以利用 Spring Boot 自帶的 jackson 自定義序列化實現。它的實現原理其實就是在 json 進行序列化渲染給前端時，進行脫敏。

**第一步：脫敏策略的枚舉。**

```java
/**
 * @author
 * @description:脫敏策略枚舉
 */
public enum DesensitizationTypeEnum {
    //自定義
    MY_RULE,
    //用戶id
    USER_ID,
    //中文名
    CHINESE_NAME,
    //身份證號
    ID_CARD,
    //座機號
    FIXED_PHONE,
    //手機號
    MOBILE_PHONE,
    //地址
    ADDRESS,
    //電子郵件
    EMAIL,
    //密碼
    PASSWORD,
    //中國大陸車牌，包含普通車輛、新能源車輛
    CAR_LICENSE,
    //銀行卡
    BANK_CARD
}
```

上面表示支持的脫敏類型。

**第二步：定義一個用於脫敏的 Desensitization 註解。**

- `@Retention (RetentionPolicy.RUNTIME)`：運行時生效。
- `@Target (ElementType.FIELD)`：可用在字段上。
- `@JacksonAnnotationsInside`：此註解可以點進去看一下是一個元註解，主要是用戶打包其他註解一起使用。
- `@JsonSerialize`：上面說到過，該註解的作用就是可自定義序列化，可以用在註解上，方法上，字段上，類上，運行時生效等等，根據提供的序列化類裏面的重寫方法實現自定義序列化。

```java
/**
 * @author
 */
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@JacksonAnnotationsInside
@JsonSerialize(using = DesensitizationSerialize.class)
public @interface Desensitization {
    /**
     * 脫敏數據類型，在MY_RULE的時候，startInclude和endExclude生效
     */
    DesensitizationTypeEnum type() default DesensitizationTypeEnum.MY_RULE;

    /**
     * 脫敏開始位置（包含）
     */
    int startInclude() default 0;

    /**
     * 脫敏結束位置（不包含）
     */
    int endExclude() default 0;
}
```

注：只有使用了自定義的脫敏枚舉 `MY_RULE` 的時候，開始位置和結束位置才生效。

**第三步：創建自定的序列化類**

這一步是我們實現數據脫敏的關鍵。自定義序列化類繼承 `JsonSerializer`，實現 `ContextualSerializer` 接口，並重寫兩個方法。

```java
/**
 * @author
 * @description: 自定義序列化類
 */
@AllArgsConstructor
@NoArgsConstructor
public class DesensitizationSerialize extends JsonSerializer<String> implements ContextualSerializer {
    private DesensitizationTypeEnum type;

    private Integer startInclude;

    private Integer endExclude;

    @Override
    public void serialize(String str, JsonGenerator jsonGenerator, SerializerProvider serializerProvider) throws IOException {
        switch (type) {
            // 自定義類型脫敏
            case MY_RULE:
                jsonGenerator.writeString(CharSequenceUtil.hide(str, startInclude, endExclude));
                break;
            // userId脫敏
            case USER_ID:
                jsonGenerator.writeString(String.valueOf(DesensitizedUtil.userId()));
                break;
            // 中文姓名脫敏
            case CHINESE_NAME:
                jsonGenerator.writeString(DesensitizedUtil.chineseName(String.valueOf(str)));
                break;
            // 身份證脫敏
            case ID_CARD:
                jsonGenerator.writeString(DesensitizedUtil.idCardNum(String.valueOf(str), 1, 2));
                break;
            // 固定電話脫敏
            case FIXED_PHONE:
                jsonGenerator.writeString(DesensitizedUtil.fixedPhone(String.valueOf(str)));
                break;
            // 手機號脫敏
            case MOBILE_PHONE:
                jsonGenerator.writeString(DesensitizedUtil.mobilePhone(String.valueOf(str)));
                break;
            // 地址脫敏
            case ADDRESS:
                jsonGenerator.writeString(DesensitizedUtil.address(String.valueOf(str), 8));
                break;
            // 郵箱脫敏
            case EMAIL:
                jsonGenerator.writeString(DesensitizedUtil.email(String.valueOf(str)));
                break;
            // 密碼脫敏
            case PASSWORD:
                jsonGenerator.writeString(DesensitizedUtil.password(String.valueOf(str)));
                break;
            // 中國車牌脫敏
            case CAR_LICENSE:
                jsonGenerator.writeString(DesensitizedUtil.carLicense(String.valueOf(str)));
                break;
            // 銀行卡脫敏
            case BANK_CARD:
                jsonGenerator.writeString(DesensitizedUtil.bankCard(String.valueOf(str)));
                break;
            default:
        }

    }

    @Override
    public JsonSerializer<?> createContextual(SerializerProvider serializerProvider, BeanProperty beanProperty) throws JsonMappingException {
        if (beanProperty != null) {
            // 判斷數據類型是否爲String類型
            if (Objects.equals(beanProperty.getType().getRawClass(), String.class)) {
                // 獲取定義的註解
                Desensitization desensitization = beanProperty.getAnnotation(Desensitization.class);
                // 爲null
                if (desensitization == null) {
                    desensitization = beanProperty.getContextAnnotation(Desensitization.class);
                }
                // 不爲null
                if (desensitization != null) {
                    // 創建定義的序列化類的實例並且返回，入參爲註解定義的type,開始位置，結束位置。
                    return new DesensitizationSerialize(desensitization.type(), desensitization.startInclude(),
                            desensitization.endExclude());
                }
            }

            return serializerProvider.findValueSerializer(beanProperty.getType(), beanProperty);
        }
        return serializerProvider.findNullValueSerializer(null);
    }
}
```

經過上述三步，已經完成了通過註解實現數據脫敏了，下面我們來測試一下。

首先定義一個要測試的 pojo，對應的字段加入要脫敏的策略。

```java
/**
 *
 * @description:
 */
@Data
@NoArgsConstructor
@AllArgsConstructor
public class TestPojo {

    private String userName;

    @Desensitization(type = DesensitizationTypeEnum.MOBILE_PHONE)
    private String phone;

    @Desensitization(type = DesensitizationTypeEnum.PASSWORD)
    private String password;

    @Desensitization(type = DesensitizationTypeEnum.MY_RULE, startInclude = 0, endExclude = 2)
    private String address;
}
```

接下來寫一個測試的 controller

```java
@RestController
public class TestController {

    @RequestMapping("/test")
    public TestPojo testDesensitization(){
        TestPojo testPojo = new TestPojo();
        testPojo.setUserName("我是用戶名");
        testPojo.setAddress("地球中國-北京市通州區京東總部2號樓");
        testPojo.setPhone("13782946666");
        testPojo.setPassword("sunyangwei123123123.");
        System.out.println(testPojo);
        return testPojo;
    }

}
```

![](https://oss.javaguide.cn/github/javaguide/system-design/security/2023-08-02-16-497DdCBy8vbf2D69g.png)

可以看到我們成功實現了數據脫敏。

### Apache ShardingSphere

ShardingSphere 是一套開源的分佈式數據庫中間件解決方案組成的生態圈，它由 Sharding-JDBC、Sharding-Proxy 和 Sharding-Sidecar（計劃中）這 3 款相互獨立的產品組成。 他們均提供標準化的數據分片、分佈式事務和數據庫治理功能 。

Apache ShardingSphere 下面存在一個數據脫敏模塊，此模塊集成的常用的數據脫敏的功能。其基本原理是對用戶輸入的 SQL 進行解析攔截，並依靠用戶的脫敏配置進行 SQL 的改寫，從而實現對原文字段的加密及加密字段的解密。最終實現對用戶無感的加解密存儲、查詢。

通過 Apache ShardingSphere 可以自動化&透明化數據脫敏過程，用戶無需關注脫敏中間實現細節。並且，提供了多種內置、第三方(AKS)的脫敏策略，用戶僅需簡單配置即可使用。

官方文檔地址：<https://shardingsphere.apache.org/document/4.1.1/cn/features/orchestration/encrypt/> 。

### FastJSON

平時開發 Web 項目的時候，除了默認的 Spring 自帶的序列化工具，FastJson 也是一個很常用的 Spring Web Restful 接口序列化的工具。

FastJSON 實現數據脫敏的方式主要有兩種：

- 基於註解 `@JSONField` 實現：需要自定義一個用於脫敏的序列化的類，然後在需要脫敏的字段上通過 `@JSONField` 中的 `serializeUsing` 指定爲我們自定義的序列化類型即可。
- 基於序列化過濾器：需要實現 `ValueFilter` 接口，重寫 `process` 方法完成自定義脫敏，然後在 JSON 轉換時使用自定義的轉換策略。具體實現可參考這篇文章： <https://juejin.cn/post/7067916686141161479>。

### Mybatis-Mate

先介紹一下 MyBatis、MyBatis-Plus 和 Mybatis-Mate 這三者的關係：

- MyBatis 是一款優秀的持久層框架，它支持定製化 SQL、存儲過程以及高級映射。
- MyBatis-Plus 是一個 MyBatis 的增強工具，能夠極大地簡化持久層的開發工作。
- Mybatis-Mate 是爲 MyBatis-Plus 提供的企業級模塊，旨在更敏捷優雅處理數據。不過，使用之前需要配置授權碼（付費）。

Mybatis-Mate 支持敏感詞脫敏，內置手機號、郵箱、銀行卡號等 9 種常用脫敏規則。

```java
@FieldSensitive("testStrategy")
private String username;

@Configuration
public class SensitiveStrategyConfig {

    /**
     * 注入脫敏策略
     */
    @Bean
    public ISensitiveStrategy sensitiveStrategy() {
        // 自定義 testStrategy 類型脫敏處理
        return new SensitiveStrategy().addStrategy("testStrategy", t -> t + "***test***");
    }
}

// 跳過脫密處理，用於編輯場景
RequestDataTransfer.skipSensitive();
```

### MyBatis-Flex

類似於 MybatisPlus，MyBatis-Flex 也是一個 MyBatis 增強框架。MyBatis-Flex 同樣提供了數據脫敏功能，並且是可以免費使用的。

MyBatis-Flex 提供了 `@ColumnMask()` 註解，以及內置的 9 種脫敏規則，開箱即用：

```java
/**
 * 內置的數據脫敏方式
 */
public class Masks {
    /**
     * 手機號脫敏
     */
    public static final String MOBILE = "mobile";
    /**
     * 固定電話脫敏
     */
    public static final String FIXED_PHONE = "fixed_phone";
    /**
     * 身份證號脫敏
     */
    public static final String ID_CARD_NUMBER = "id_card_number";
    /**
     * 中文名脫敏
     */
    public static final String CHINESE_NAME = "chinese_name";
    /**
     * 地址脫敏
     */
    public static final String ADDRESS = "address";
    /**
     * 郵件脫敏
     */
    public static final String EMAIL = "email";
    /**
     * 密碼脫敏
     */
    public static final String PASSWORD = "password";
    /**
     * 車牌號脫敏
     */
    public static final String CAR_LICENSE = "car_license";
    /**
     * 銀行卡號脫敏
     */
    public static final String BANK_CARD_NUMBER = "bank_card_number";
    //...
}
```

使用示例：

```java
@Table("tb_account")
public class Account {

    @Id(keyType = KeyType.Auto)
    private Long id;

    @ColumnMask(Masks.CHINESE_NAME)
    private String userName;

    @ColumnMask(Masks.EMAIL)
    private String email;

}
```

如果這些內置的脫敏規則不滿足你的要求的話，你還可以自定義脫敏規則。

1、通過 `MaskManager` 註冊新的脫敏規則：

```java
MaskManager.registerMaskProcessor("自定義規則名稱"
        , data -> {
            return data;
        })
```

2、使用自定義的脫敏規則

```java
@Table("tb_account")
public class Account {

    @Id(keyType = KeyType.Auto)
    private Long id;

    @ColumnMask("自定義規則名稱")
    private String userName;
}
```

並且，對於需要跳過脫密處理的場景，例如進入編輯頁面編輯用戶數據，MyBatis-Flex 也提供了對應的支持：

1. **`MaskManager#execWithoutMask`**（推薦）：該方法使用了模版方法設計模式，保障跳過脫敏處理並執行相關邏輯後自動恢復脫敏處理。
2. **`MaskManager#skipMask`**：跳過脫敏處理。
3. **`MaskManager#restoreMask`**：恢復脫敏處理，確保後續的操作繼續使用脫敏邏輯。

`MaskManager#execWithoutMask`方法實現如下：

```java
public static <T> T execWithoutMask(Supplier<T> supplier) {
    try {
        skipMask();
        return supplier.get();
    } finally {
        restoreMask();
    }
}
```

`MaskManager` 的`skipMask`和`restoreMask`方法一般配套使用，推薦`try{...}finally{...}`模式。

## 總結

這篇文章主要介紹了：

- 數據脫敏的定義：數據脫敏是指對某些敏感信息通過脫敏規則進行數據的變形，實現敏感隱私數據的可靠保護。
- 常用的脫敏規則：替換、刪除、重排、加噪和加密。
- 常用的脫敏工具：Hutool、Apache ShardingSphere、FastJSON、Mybatis-Mate 和 MyBatis-Flex。

## 參考

- Hutool 工具官網： <https://hutool.cn/docs/#/>
- 聊聊如何自定義數據脫敏：<https://juejin.cn/post/7046567603971719204>
- FastJSON 實現數據脫敏：<https://juejin.cn/post/7067916686141161479>

<!-- @include: @article-footer.snippet.md -->
