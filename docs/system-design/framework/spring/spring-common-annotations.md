---
title: Spring&SpringBoot常用註解總結
category: 框架
tag:
  - SpringBoot
  - Spring
---

可以毫不誇張地說，這篇文章介紹的 Spring/SpringBoot 常用註解基本已經涵蓋你工作中遇到的大部分常用的場景。對於每一個註解本文都提供了具體用法，掌握這些內容後，使用 Spring Boot 來開發項目基本沒啥大問題了！

**爲什麼要寫這篇文章？**

最近看到網上有一篇關於 Spring Boot 常用註解的文章被廣泛轉載，但文章內容存在一些誤導性，可能對沒有太多實際使用經驗的開發者不太友好。於是我花了幾天時間總結了這篇文章，希望能夠幫助大家更好地理解和使用 Spring 註解。

**因爲個人能力和精力有限，如果有任何錯誤或遺漏，歡迎指正！非常感激！**

## Spring Boot 基礎註解

`@SpringBootApplication` 是 Spring Boot 應用的核心註解，通常用於標註主啓動類。

示例：

```java
@SpringBootApplication
public class SpringSecurityJwtGuideApplication {
      public static void main(java.lang.String[] args) {
        SpringApplication.run(SpringSecurityJwtGuideApplication.class, args);
    }
}
```

我們可以把 `@SpringBootApplication`看作是下面三個註解的組合：

- **`@EnableAutoConfiguration`**：啓用 Spring Boot 的自動配置機制。
- **`@ComponentScan`**：掃描 `@Component`、`@Service`、`@Repository`、`@Controller` 等註解的類。
- **`@Configuration`**：允許註冊額外的 Spring Bean 或導入其他配置類。

源碼如下：

```java
package org.springframework.boot.autoconfigure;
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(excludeFilters = {
    @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class),
    @Filter(type = FilterType.CUSTOM, classes = AutoConfigurationExcludeFilter.class) })
public @interface SpringBootApplication {
   ......
}

package org.springframework.boot;
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Configuration
public @interface SpringBootConfiguration {

}
```

## Spring Bean

### 依賴注入（Dependency Injection, DI）

`@Autowired` 用於自動注入依賴項（即其他 Spring Bean）。它可以標註在構造器、字段、Setter 方法或配置方法上，Spring 容器會自動查找匹配類型的 Bean 並將其注入。

```java
@Service
public class UserServiceImpl implements UserService {
    // ...
}

@RestController
public class UserController {
    // 字段注入
    @Autowired
    private UserService userService;
    // ...
}
```

當存在多個相同類型的 Bean 時，`@Autowired` 默認按類型注入可能產生歧義。此時，可以與 `@Qualifier` 結合使用，通過指定 Bean 的名稱來精確選擇需要注入的實例。

```java
@Repository("userRepositoryA")
public class UserRepositoryA implements UserRepository { /* ... */ }

@Repository("userRepositoryB")
public class UserRepositoryB implements UserRepository { /* ... */ }

@Service
public class UserService {
    @Autowired
    @Qualifier("userRepositoryA") // 指定注入名爲 "userRepositoryA" 的 Bean
    private UserRepository userRepository;
    // ...
}
```

`@Primary`同樣是爲了解決同一類型存在多個 Bean 實例的注入問題。在 Bean 定義時（例如使用 `@Bean` 或類註解）添加 `@Primary` 註解，表示該 Bean 是**首選**的注入對象。當進行 `@Autowired` 注入時，如果沒有使用 `@Qualifier` 指定名稱，Spring 將優先選擇帶有 `@Primary` 的 Bean。

```java
@Primary // 將 UserRepositoryA 設爲首選注入對象
@Repository("userRepositoryA")
public class UserRepositoryA implements UserRepository { /* ... */ }

@Repository("userRepositoryB")
public class UserRepositoryB implements UserRepository { /* ... */ }

@Service
public class UserService {
    @Autowired // 會自動注入 UserRepositoryA，因爲它是 @Primary
    private UserRepository userRepository;
    // ...
}
```

`@Resource(name="beanName")`是 JSR-250 規範定義的註解，也用於依賴注入。它默認按**名稱 (by Name)** 查找 Bean 進行注入，而 `@Autowired`默認按**類型 (by Type)** 。如果未指定 `name` 屬性，它會嘗試根據字段名或方法名查找，如果找不到，則回退到按類型查找（類似 `@Autowired`）。

`@Resource`只能標註在字段 和 Setter 方法上，不支持構造器注入。

```java
@Service
public class UserService {
    @Resource(name = "userRepositoryA")
    private UserRepository userRepository;
    // ...
}
```

### Bean 作用域

`@Scope("scopeName")` 定義 Spring Bean 的作用域，即 Bean 實例的生命週期和可見範圍。常用的作用域包括：

- **singleton** : IoC 容器中只有唯一的 bean 實例。Spring 中的 bean 默認都是單例的，是對單例設計模式的應用。
- **prototype** : 每次獲取都會創建一個新的 bean 實例。也就是說，連續 `getBean()` 兩次，得到的是不同的 Bean 實例。
- **request** （僅 Web 應用可用）: 每一次 HTTP 請求都會產生一個新的 bean（請求 bean），該 bean 僅在當前 HTTP request 內有效。
- **session** （僅 Web 應用可用） : 每一次來自新 session 的 HTTP 請求都會產生一個新的 bean（會話 bean），該 bean 僅在當前 HTTP session 內有效。
- **application/global-session** （僅 Web 應用可用）：每個 Web 應用在啓動時創建一個 Bean（應用 Bean），該 bean 僅在當前應用啓動時間內有效。
- **websocket** （僅 Web 應用可用）：每一次 WebSocket 會話產生一個新的 bean。

```java
@Component
// 每次獲取都會創建新的 PrototypeBean 實例
@Scope("prototype")
public class PrototypeBean {
    // ...
}
```

### Bean 註冊

Spring 容器需要知道哪些類需要被管理爲 Bean。除了使用 `@Bean` 方法顯式聲明（通常在 `@Configuration` 類中），更常見的方式是使用 Stereotype（構造型） 註解標記類，並配合組件掃描（Component Scanning）機制，讓 Spring 自動發現並註冊這些類作爲 Bean。這些 Bean 後續可以通過 `@Autowired` 等方式注入到其他組件中。

下面是常見的一些註冊 Bean 的註解：

- `@Component`：通用的註解，可標註任意類爲 `Spring` 組件。如果一個 Bean 不知道屬於哪個層，可以使用`@Component` 註解標註。
- `@Repository` : 對應持久層即 Dao 層，主要用於數據庫相關操作。
- `@Service` : 對應服務層，主要涉及一些複雜的邏輯，需要用到 Dao 層。
- `@Controller` : 對應 Spring MVC 控制層，主要用於接受用戶請求並調用 Service 層返回數據給前端頁面。
- `@RestController`：一個組合註解，等效於 `@Controller` + `@ResponseBody`。它專門用於構建 RESTful Web 服務的控制器。標註了 `@RestController` 的類，其所有處理器方法（handler methods）的返回值都會被自動序列化（通常爲 JSON）並寫入 HTTP 響應體，而不是被解析爲視圖名稱。

`@Controller` vs `@RestController`：

- `@Controller`：主要用於傳統的 Spring MVC 應用，方法返回值通常是邏輯視圖名，需要視圖解析器配合渲染頁面。如果需要返回數據（如 JSON），則需要在方法上額外添加 `@ResponseBody` 註解。
- `@RestController`：專爲構建返回數據的 RESTful API 設計。類上使用此註解後，所有方法的返回值都會默認被視爲響應體內容（相當於每個方法都隱式添加了 `@ResponseBody`），通常用於返回 JSON 或 XML 數據。在現代前後端分離的應用中，`@RestController` 是更常用的選擇。

關於`@RestController` 和 `@Controller`的對比，請看這篇文章：[@RestController vs @Controller](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247485544&idx=1&sn=3cc95b88979e28fe3bfe539eb421c6d8&chksm=cea247a3f9d5ceb5e324ff4b8697adc3e828ecf71a3468445e70221cce768d1e722085359907&token=1725092312&lang=zh_CN#rd)。

## 配置

### 聲明配置類

`@Configuration` 主要用於聲明一個類是 Spring 的配置類。雖然也可以用 `@Component` 註解替代，但 `@Configuration` 能夠更明確地表達該類的用途（定義 Bean），語義更清晰，也便於 Spring 進行特定的處理（例如，通過 CGLIB 代理確保 `@Bean` 方法的單例行爲）。

```java
@Configuration
public class AppConfig {

    // @Bean 註解用於在配置類中聲明一個 Bean
    @Bean
    public TransferService transferService() {
        return new TransferServiceImpl();
    }

    // 配置類中可以包含一個或多個 @Bean 方法。
}
```

### 讀取配置信息

在應用程序開發中，我們經常需要管理一些配置信息，例如數據庫連接細節、第三方服務（如阿里雲 OSS、短信服務、微信認證）的密鑰或地址等。通常，這些信息會**集中存放在配置文件**（如 `application.yml` 或 `application.properties`）中，方便管理和修改。

Spring 提供了多種便捷的方式來讀取這些配置信息。假設我們有如下 `application.yml` 文件：

```yaml
wuhan2020: 2020年初武漢爆發了新型冠狀病毒，疫情嚴重，但是，我相信一切都會過去！武漢加油！中國加油！

my-profile:
  name: Guide哥
  email: koushuangbwcx@163.com

library:
  location: 湖北武漢加油中國加油
  books:
    - name: 天才基本法
      description: 二十二歲的林朝夕在父親確診阿爾茨海默病這天，得知自己暗戀多年的校園男神裴之即將出國深造的消息——對方考取的學校，恰是父親當年爲她放棄的那所。
    - name: 時間的秩序
      description: 爲什麼我們記得過去，而非未來？時間“流逝”意味着什麼？是我們存在於時間之內，還是時間存在於我們之中？卡洛·羅韋利用詩意的文字，邀請我們思考這一亙古難題——時間的本質。
    - name: 了不起的我
      description: 如何養成一個新習慣？如何讓心智變得更成熟？如何擁有高質量的關係？ 如何走出人生的艱難時刻？
```

下面介紹幾種常用的讀取配置的方式：

1、`@Value("${property.key}")` 注入配置文件（如 `application.properties` 或 `application.yml`）中的單個屬性值。它還支持 Spring 表達式語言 (SpEL)，可以實現更復雜的注入邏輯。

```java
@Value("${wuhan2020}")
String wuhan2020;
```

2、`@ConfigurationProperties`可以讀取配置信息並與 Bean 綁定，用的更多一些。

```java
@Component
@ConfigurationProperties(prefix = "library")
class LibraryProperties {
    @NotEmpty
    private String location;
    private List<Book> books;

    @Setter
    @Getter
    @ToString
    static class Book {
        String name;
        String description;
    }
  省略getter/setter
  ......
}
```

你可以像使用普通的 Spring Bean 一樣，將其注入到類中使用。

```java
@Service
public class LibraryService {

    private final LibraryProperties libraryProperties;

    @Autowired
    public LibraryService(LibraryProperties libraryProperties) {
        this.libraryProperties = libraryProperties;
    }

    public void printLibraryInfo() {
        System.out.println(libraryProperties);
    }
}
```

### 加載指定的配置文件

`@PropertySource` 註解允許加載自定義的配置文件。適用於需要將部分配置信息獨立存儲的場景。

```java
@Component
@PropertySource("classpath:website.properties")

class WebSite {
    @Value("${url}")
    private String url;

  省略getter/setter
  ......
}
```

**注意**：當使用 `@PropertySource` 時，確保外部文件路徑正確，且文件在類路徑（classpath）中。

更多內容請查看我的這篇文章：[10 分鐘搞定 SpringBoot 如何優雅讀取配置文件？](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247486181&idx=2&sn=10db0ae64ef501f96a5b0dbc4bd78786&chksm=cea2452ef9d5cc384678e456427328600971180a77e40c13936b19369672ca3e342c26e92b50&token=816772476&lang=zh_CN#rd) 。

## MVC

### HTTP 請求

**5 種常見的請求類型:**

- **GET**：請求從服務器獲取特定資源。舉個例子：`GET /users`（獲取所有學生）
- **POST**：在服務器上創建一個新的資源。舉個例子：`POST /users`（創建學生）
- **PUT**：更新服務器上的資源（客戶端提供更新後的整個資源）。舉個例子：`PUT /users/12`（更新編號爲 12 的學生）
- **DELETE**：從服務器刪除特定的資源。舉個例子：`DELETE /users/12`（刪除編號爲 12 的學生）
- **PATCH**：更新服務器上的資源（客戶端提供更改的屬性，可以看做作是部分更新），使用的比較少，這裏就不舉例子了。

#### GET 請求

`@GetMapping("users")` 等價於`@RequestMapping(value="/users",method=RequestMethod.GET)`。

```java
@GetMapping("/users")
public ResponseEntity<List<User>> getAllUsers() {
 return userRepository.findAll();
}
```

#### POST 請求

`@PostMapping("users")` 等價於`@RequestMapping(value="/users",method=RequestMethod.POST)`。

`@PostMapping` 通常與 `@RequestBody` 配合，用於接收 JSON 數據並映射爲 Java 對象。

```java
@PostMapping("/users")
public ResponseEntity<User> createUser(@Valid @RequestBody UserCreateRequest userCreateRequest) {
 return userRepository.save(userCreateRequest);
}
```

#### PUT 請求

`@PutMapping("/users/{userId}")` 等價於`@RequestMapping(value="/users/{userId}",method=RequestMethod.PUT)`。

```java
@PutMapping("/users/{userId}")
public ResponseEntity<User> updateUser(@PathVariable(value = "userId") Long userId,
  @Valid @RequestBody UserUpdateRequest userUpdateRequest) {
  ......
}
```

#### DELETE 請求

`@DeleteMapping("/users/{userId}")`等價於`@RequestMapping(value="/users/{userId}",method=RequestMethod.DELETE)`

```java
@DeleteMapping("/users/{userId}")
public ResponseEntity deleteUser(@PathVariable(value = "userId") Long userId){
  ......
}
```

#### PATCH 請求

一般實際項目中，我們都是 PUT 不夠用了之後才用 PATCH 請求去更新數據。

```java
  @PatchMapping("/profile")
  public ResponseEntity updateStudent(@RequestBody StudentUpdateRequest studentUpdateRequest) {
        studentRepository.updateDetail(studentUpdateRequest);
        return ResponseEntity.ok().build();
    }
```

### 參數綁定

在處理 HTTP 請求時，Spring MVC 提供了多種註解用於綁定請求參數到方法參數中。以下是常見的參數綁定方式：

#### 從 URL 路徑中提取參數

`@PathVariable` 用於從 URL 路徑中提取參數。例如：

```java
@GetMapping("/klasses/{klassId}/teachers")
public List<Teacher> getTeachersByClass(@PathVariable("klassId") Long klassId) {
    return teacherService.findTeachersByClass(klassId);
}
```

若請求 URL 爲 `/klasses/123/teachers`，則 `klassId = 123`。

#### 綁定查詢參數

`@RequestParam` 用於綁定查詢參數。例如：

```java
@GetMapping("/klasses/{klassId}/teachers")
public List<Teacher> getTeachersByClass(@PathVariable Long klassId,
                                        @RequestParam(value = "type", required = false) String type) {
    return teacherService.findTeachersByClassAndType(klassId, type);
}
```

若請求 URL 爲 `/klasses/123/teachers?type=web`，則 `klassId = 123`，`type = web`。

#### 綁定請求體中的 JSON 數據

`@RequestBody` 用於讀取 Request 請求（可能是 POST,PUT,DELETE,GET 請求）的 body 部分並且**Content-Type 爲 application/json** 格式的數據，接收到數據之後會自動將數據綁定到 Java 對象上去。系統會使用`HttpMessageConverter`或者自定義的`HttpMessageConverter`將請求的 body 中的 json 字符串轉換爲 java 對象。

我用一個簡單的例子來給演示一下基本使用！

我們有一個註冊的接口：

```java
@PostMapping("/sign-up")
public ResponseEntity signUp(@RequestBody @Valid UserRegisterRequest userRegisterRequest) {
  userService.save(userRegisterRequest);
  return ResponseEntity.ok().build();
}
```

`UserRegisterRequest`對象：

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class UserRegisterRequest {
    @NotBlank
    private String userName;
    @NotBlank
    private String password;
    @NotBlank
    private String fullName;
}
```

我們發送 post 請求到這個接口，並且 body 攜帶 JSON 數據：

```json
{ "userName": "coder", "fullName": "shuangkou", "password": "123456" }
```

這樣我們的後端就可以直接把 json 格式的數據映射到我們的 `UserRegisterRequest` 類上。

![](./images/spring-annotations/@RequestBody.png)

**注意**：

- 一個方法只能有一個 `@RequestBody` 參數，但可以有多個 `@PathVariable` 和 `@RequestParam`。
- 如果需要接收多個複雜對象，建議合併成一個單一對象。

## 數據校驗

數據校驗是保障系統穩定性和安全性的關鍵環節。即使在用戶界面（前端）已經實施了數據校驗，**後端服務仍必須對接收到的數據進行再次校驗**。這是因爲前端校驗可以被輕易繞過（例如，通過開發者工具修改請求或使用 Postman、curl 等 HTTP 工具直接調用 API），惡意或錯誤的數據可能直接發送到後端。因此，後端校驗是防止非法數據、維護數據一致性、確保業務邏輯正確執行的最後一道，也是最重要的一道防線。

Bean Validation 是一套定義 JavaBean 參數校驗標準的規範 (JSR 303, 349, 380)，它提供了一系列註解，可以直接用於 JavaBean 的屬性上，從而實現便捷的參數校驗。

- **JSR 303 (Bean Validation 1.0):** 奠定了基礎，引入了核心校驗註解（如 `@NotNull`、`@Size`、`@Min`、`@Max` 等），定義瞭如何通過註解的方式對 JavaBean 的屬性進行校驗，並支持嵌套對象校驗和自定義校驗器。
- **JSR 349 (Bean Validation 1.1):** 在 1.0 基礎上進行擴展，例如引入了對方法參數和返回值校驗的支持、增強了對分組校驗（Group Validation）的處理。
- **JSR 380 (Bean Validation 2.0):** 擁抱 Java 8 的新特性，並進行了一些改進，例如支持 `java.time` 包中的日期和時間類型、引入了一些新的校驗註解（如 `@NotEmpty`, `@NotBlank`等）。

Bean Validation 本身只是一套**規範（接口和註解）**，我們需要一個實現了這套規範的**具體框架**來執行校驗邏輯。目前，**Hibernate Validator** 是 Bean Validation 規範最權威、使用最廣泛的參考實現。

- Hibernate Validator 4.x 實現了 Bean Validation 1.0 (JSR 303)。
- Hibernate Validator 5.x 實現了 Bean Validation 1.1 (JSR 349)。
- Hibernate Validator 6.x 及更高版本實現了 Bean Validation 2.0 (JSR 380)。

在 Spring Boot 項目中使用 Bean Validation 非常方便，這得益於 Spring Boot 的自動配置能力。關於依賴引入，需要注意：

- 在較早版本的 Spring Boot（通常指 2.3.x 之前）中，`spring-boot-starter-web` 依賴默認包含了 hibernate-validator。因此，只要引入了 Web Starter，就無需額外添加校驗相關的依賴。
- 從 Spring Boot 2.3.x 版本開始，爲了更精細化的依賴管理，校驗相關的依賴被移出了 spring-boot-starter-web。如果你的項目使用了這些或更新的版本，並且需要 Bean Validation 功能，那麼你需要顯式地添加 `spring-boot-starter-validation` 依賴：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

![](https://oss.javaguide.cn/2021/03/c7bacd12-1c1a-4e41-aaaf-4cad840fc073.png)

非 SpringBoot 項目需要自行引入相關依賴包，這裏不多做講解，具體可以查看我的這篇文章：[如何在 Spring/Spring Boot 中做參數校驗？你需要了解的都在這裏！](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247485783&idx=1&sn=a407f3b75efa17c643407daa7fb2acd6&chksm=cea2469cf9d5cf8afbcd0a8a1c9cc4294d6805b8e01bee6f76bb2884c5bc15478e91459def49&token=292197051&lang=zh_CN#rd)。

👉 需要注意的是：所有的註解，推薦使用 JSR 註解，即`javax.validation.constraints`，而不是`org.hibernate.validator.constraints`

### 一些常用的字段驗證的註解

Bean Validation 規範及其實現（如 Hibernate Validator）提供了豐富的註解，用於聲明式地定義校驗規則。以下是一些常用的註解及其說明：

- `@NotNull`: 檢查被註解的元素（任意類型）不能爲 `null`。
- `@NotEmpty`: 檢查被註解的元素（如 `CharSequence`、`Collection`、`Map`、`Array`）不能爲 `null` 且其大小/長度不能爲 0。注意：對於字符串，`@NotEmpty` 允許包含空白字符的字符串，如 `" "`。
- `@NotBlank`: 檢查被註解的 `CharSequence`（如 `String`）不能爲 `null`，並且去除首尾空格後的長度必須大於 0。（即，不能爲空白字符串）。
- `@Null`: 檢查被註解的元素必須爲 `null`。
- `@AssertTrue` / `@AssertFalse`: 檢查被註解的 `boolean` 或 `Boolean` 類型元素必須爲 `true` / `false`。
- `@Min(value)` / `@Max(value)`: 檢查被註解的數字類型（或其字符串表示）的值必須大於等於 / 小於等於指定的 `value`。適用於整數類型（`byte`、`short`、`int`、`long`、`BigInteger` 等）。
- `@DecimalMin(value)` / `@DecimalMax(value)`: 功能類似 `@Min` / `@Max`，但適用於包含小數的數字類型（`BigDecimal`、`BigInteger`、`CharSequence`、`byte`、`short`、`int`、`long`及其包裝類）。 `value` 必須是數字的字符串表示。
- `@Size(min=, max=)`: 檢查被註解的元素（如 `CharSequence`、`Collection`、`Map`、`Array`）的大小/長度必須在指定的 `min` 和 `max` 範圍之內（包含邊界）。
- `@Digits(integer=, fraction=)`: 檢查被註解的數字類型（或其字符串表示）的值，其整數部分的位數必須 ≤ `integer`，小數部分的位數必須 ≤ `fraction`。
- `@Pattern(regexp=, flags=)`: 檢查被註解的 `CharSequence`（如 `String`）是否匹配指定的正則表達式 (`regexp`)。`flags` 可以指定匹配模式（如不區分大小寫）。
- `@Email`: 檢查被註解的 `CharSequence`（如 `String`）是否符合 Email 格式（內置了一個相對寬鬆的正則表達式）。
- `@Past` / `@Future`: 檢查被註解的日期或時間類型（`java.util.Date`、`java.util.Calendar`、JSR 310 `java.time` 包下的類型）是否在當前時間之前 / 之後。
- `@PastOrPresent` / `@FutureOrPresent`: 類似 `@Past` / `@Future`，但允許等於當前時間。
- ……

### 驗證請求體(RequestBody)

當 Controller 方法使用 `@RequestBody` 註解來接收請求體並將其綁定到一個對象時，可以在該參數前添加 `@Valid` 註解來觸發對該對象的校驗。如果驗證失敗，它將拋出`MethodArgumentNotValidException`。

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class Person {
    @NotNull(message = "classId 不能爲空")
    private String classId;

    @Size(max = 33)
    @NotNull(message = "name 不能爲空")
    private String name;

    @Pattern(regexp = "((^Man$|^Woman$|^UGM$))", message = "sex 值不在可選範圍")
    @NotNull(message = "sex 不能爲空")
    private String sex;

    @Email(message = "email 格式不正確")
    @NotNull(message = "email 不能爲空")
    private String email;
}


@RestController
@RequestMapping("/api")
public class PersonController {
    @PostMapping("/person")
    public ResponseEntity<Person> getPerson(@RequestBody @Valid Person person) {
        return ResponseEntity.ok().body(person);
    }
}
```

### 驗證請求參數(Path Variables 和 Request Parameters)

對於直接映射到方法參數的簡單類型數據（如路徑變量 `@PathVariable` 或請求參數 `@RequestParam`），校驗方式略有不同：

1. **在 Controller 類上添加 `@Validated` 註解**：這個註解是 Spring 提供的（非 JSR 標準），它使得 Spring 能夠處理方法級別的參數校驗註解。**這是必需步驟。**
2. **將校驗註解直接放在方法參數上**：將 `@Min`, `@Max`, `@Size`, `@Pattern` 等校驗註解直接應用於對應的 `@PathVariable` 或 `@RequestParam` 參數。

一定一定不要忘記在類上加上 `@Validated` 註解了，這個參數可以告訴 Spring 去校驗方法參數。

```java
@RestController
@RequestMapping("/api")
@Validated // 關鍵步驟 1: 必須在類上添加 @Validated
public class PersonController {

    @GetMapping("/person/{id}")
    public ResponseEntity<Integer> getPersonByID(
            @PathVariable("id")
            @Max(value = 5, message = "ID 不能超過 5") // 關鍵步驟 2: 校驗註解直接放在參數上
            Integer id
    ) {
        // 如果傳入的 id > 5，Spring 會在進入方法體前拋出 ConstraintViolationException 異常。
        // 全局異常處理器同樣需要處理此異常。
        return ResponseEntity.ok().body(id);
    }

    @GetMapping("/person")
    public ResponseEntity<String> findPersonByName(
            @RequestParam("name")
            @NotBlank(message = "姓名不能爲空") // 同樣適用於 @RequestParam
            @Size(max = 10, message = "姓名長度不能超過 10")
            String name
    ) {
        return ResponseEntity.ok().body("Found person: " + name);
    }
}
```

## 全局異常處理

介紹一下我們 Spring 項目必備的全局處理 Controller 層異常。

**相關注解：**

1. `@ControllerAdvice` :註解定義全局異常處理類
2. `@ExceptionHandler` :註解聲明異常處理方法

如何使用呢？拿我們在第 5 節參數校驗這塊來舉例子。如果方法參數不對的話就會拋出`MethodArgumentNotValidException`，我們來處理這個異常。

```java
@ControllerAdvice
@ResponseBody
public class GlobalExceptionHandler {

    /**
     * 請求參數異常處理
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<?> handleMethodArgumentNotValidException(MethodArgumentNotValidException ex, HttpServletRequest request) {
       ......
    }
}
```

更多關於 Spring Boot 異常處理的內容，請看我的這兩篇文章：

1. [SpringBoot 處理異常的幾種常見姿勢](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247485568&idx=2&sn=c5ba880fd0c5d82e39531fa42cb036ac&chksm=cea2474bf9d5ce5dcbc6a5f6580198fdce4bc92ef577579183a729cb5d1430e4994720d59b34&token=2133161636&lang=zh_CN#rd)
2. [使用枚舉簡單封裝一個優雅的 Spring Boot 全局異常處理！](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247486379&idx=2&sn=48c29ae65b3ed874749f0803f0e4d90e&chksm=cea24460f9d5cd769ed53ad7e17c97a7963a89f5350e370be633db0ae8d783c3a3dbd58c70f8&token=1054498516&lang=zh_CN#rd)

## 事務

在要開啓事務的方法上使用`@Transactional`註解即可!

```java
@Transactional(rollbackFor = Exception.class)
public void save() {
  ......
}

```

我們知道 Exception 分爲運行時異常 RuntimeException 和非運行時異常。在`@Transactional`註解中如果不配置`rollbackFor`屬性,那麼事務只會在遇到`RuntimeException`的時候纔會回滾,加上`rollbackFor=Exception.class`,可以讓事務在遇到非運行時異常時也回滾。

`@Transactional` 註解一般可以作用在`類`或者`方法`上。

- **作用於類**：當把`@Transactional` 註解放在類上時，表示所有該類的 public 方法都配置相同的事務屬性信息。
- **作用於方法**：當類配置了`@Transactional`，方法也配置了`@Transactional`，方法的事務會覆蓋類的事務配置信息。

更多關於 Spring 事務的內容請查看我的這篇文章：[可能是最漂亮的 Spring 事務管理詳解](./spring-transaction.md) 。

## JPA

Spring Data JPA 提供了一系列註解和功能，幫助開發者輕鬆實現 ORM（對象關係映射）。

### 創建表

`@Entity` 用於聲明一個類爲 JPA 實體類，與數據庫中的表映射。`@Table` 指定實體對應的表名。

```java
@Entity
@Table(name = "role")
public class Role {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String description;

    // 省略 getter/setter
}
```

### 主鍵生成策略

`@Id`聲明字段爲主鍵。`@GeneratedValue` 指定主鍵的生成策略。

JPA 提供了 4 種主鍵生成策略：

- **`GenerationType.TABLE`**：通過數據庫表生成主鍵。
- **`GenerationType.SEQUENCE`**：通過數據庫序列生成主鍵（適用於 Oracle 等數據庫）。
- **`GenerationType.IDENTITY`**：主鍵自增長（適用於 MySQL 等數據庫）。
- **`GenerationType.AUTO`**：由 JPA 自動選擇合適的生成策略（默認策略）。

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

通過 `@GenericGenerator` 聲明自定義主鍵生成策略：

```java
@Id
@GeneratedValue(generator = "IdentityIdGenerator")
@GenericGenerator(name = "IdentityIdGenerator", strategy = "identity")
private Long id;
```

等價於：

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

JPA 提供的主鍵生成策略有如下幾種：

```java
public class DefaultIdentifierGeneratorFactory
    implements MutableIdentifierGeneratorFactory, Serializable, ServiceRegistryAwareService {

  @SuppressWarnings("deprecation")
  public DefaultIdentifierGeneratorFactory() {
    register( "uuid2", UUIDGenerator.class );
    register( "guid", GUIDGenerator.class );      // can be done with UUIDGenerator + strategy
    register( "uuid", UUIDHexGenerator.class );      // "deprecated" for new use
    register( "uuid.hex", UUIDHexGenerator.class );   // uuid.hex is deprecated
    register( "assigned", Assigned.class );
    register( "identity", IdentityGenerator.class );
    register( "select", SelectGenerator.class );
    register( "sequence", SequenceStyleGenerator.class );
    register( "seqhilo", SequenceHiLoGenerator.class );
    register( "increment", IncrementGenerator.class );
    register( "foreign", ForeignGenerator.class );
    register( "sequence-identity", SequenceIdentityGenerator.class );
    register( "enhanced-sequence", SequenceStyleGenerator.class );
    register( "enhanced-table", TableGenerator.class );
  }

  public void register(String strategy, Class generatorClass) {
    LOG.debugf( "Registering IdentifierGenerator strategy [%s] -> [%s]", strategy, generatorClass.getName() );
    final Class previous = generatorStrategyToClassNameMap.put( strategy, generatorClass );
    if ( previous != null ) {
      LOG.debugf( "    - overriding [%s]", previous.getName() );
    }
  }

}
```

### 字段映射

`@Column` 用於指定實體字段與數據庫列的映射關係。

- **`name`**：指定數據庫列名。
- **`nullable`**：指定是否允許爲 `null`。
- **`length`**：設置字段的長度（僅適用於 `String` 類型）。
- **`columnDefinition`**：指定字段的數據庫類型和默認值。

```java
@Column(name = "user_name", nullable = false, length = 32)
private String userName;

@Column(columnDefinition = "tinyint(1) default 1")
private Boolean enabled;
```

### 忽略字段

`@Transient` 用於聲明不需要持久化的字段。

```java
@Entity
public class User {

    @Transient
    private String temporaryField; // 不會映射到數據庫表中
}
```

其他不被持久化的字段方式：

- **`static`**：靜態字段不會被持久化。
- **`final`**：最終字段不會被持久化。
- **`transient`**：使用 Java 的 `transient` 關鍵字聲明的字段不會被序列化或持久化。

### 大字段存儲

`@Lob` 用於聲明大字段（如 `CLOB` 或 `BLOB`）。

```java
@Lob
@Column(name = "content", columnDefinition = "LONGTEXT NOT NULL")
private String content;
```

### 枚舉類型映射

`@Enumerated` 用於將枚舉類型映射爲數據庫字段。

- **`EnumType.ORDINAL`**：存儲枚舉的序號（默認）。
- **`EnumType.STRING`**：存儲枚舉的名稱（推薦）。

```java
public enum Gender {
    MALE,
    FEMALE
}

@Entity
public class User {

    @Enumerated(EnumType.STRING)
    private Gender gender;
}
```

數據庫中存儲的值爲 `MALE` 或 `FEMALE`。

### 審計功能

通過 JPA 的審計功能，可以在實體中自動記錄創建時間、更新時間、創建人和更新人等信息。

審計基類:

```java
@Data
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class AbstractAuditBase {

    @CreatedDate
    @Column(updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    private Instant updatedAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedBy
    private String updatedBy;
}
```

配置審計功能:

```java
@Configuration
@EnableJpaAuditing
public class AuditConfig {

    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> Optional.ofNullable(SecurityContextHolder.getContext())
                .map(SecurityContext::getAuthentication)
                .filter(Authentication::isAuthenticated)
                .map(Authentication::getName);
    }
}
```

簡單介紹一下上面涉及到的一些註解：

1. `@CreatedDate`: 表示該字段爲創建時間字段，在這個實體被 insert 的時候，會設置值
2. `@CreatedBy` :表示該字段爲創建人，在這個實體被 insert 的時候，會設置值 `@LastModifiedDate`、`@LastModifiedBy`同理。
3. `@EnableJpaAuditing`：開啓 JPA 審計功能。

### 修改和刪除操作

`@Modifying` 註解用於標識修改或刪除操作，必須與 `@Transactional` 一起使用。

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {

    @Modifying
    @Transactional
    void deleteByUserName(String userName);
}
```

### 關聯關係

JPA 提供了 4 種關聯關係的註解：

- **`@OneToOne`**：一對一關係。
- **`@OneToMany`**：一對多關係。
- **`@ManyToOne`**：多對一關係。
- **`@ManyToMany`**：多對多關係。

```java
@Entity
public class User {

    @OneToOne
    private Profile profile;

    @OneToMany(mappedBy = "user")
    private List<Order> orders;
}
```

## JSON 數據處理

在 Web 開發中，經常需要處理 Java 對象與 JSON 格式之間的轉換。Spring 通常集成 Jackson 庫來完成此任務，以下是一些常用的 Jackson 註解，可以幫助我們定製化 JSON 的序列化（Java 對象轉 JSON）和反序列化（JSON 轉 Java 對象）過程。

### 過濾 JSON 字段

有時我們不希望 Java 對象的某些字段被包含在最終生成的 JSON 中，或者在將 JSON 轉換爲 Java 對象時不處理某些 JSON 屬性。

`@JsonIgnoreProperties` 作用在類上用於過濾掉特定字段不返回或者不解析。

```java
// 在生成 JSON 時忽略 userRoles 屬性
// 如果允許未知屬性（即 JSON 中有而類中沒有的屬性），可以添加 ignoreUnknown = true
@JsonIgnoreProperties({"userRoles"})
public class User {
    private String userName;
    private String fullName;
    private String password;
    private List<UserRole> userRoles = new ArrayList<>();
    // getters and setters...
}
```

`@JsonIgnore`作用於字段或`getter/setter` 方法級別，用於指定在序列化或反序列化時忽略該特定屬性。

```java
public class User {
    private String userName;
    private String fullName;
    private String password;

    // 在生成 JSON 時忽略 userRoles 屬性
    @JsonIgnore
    private List<UserRole> userRoles = new ArrayList<>();
    // getters and setters...
}
```

`@JsonIgnoreProperties` 更適用於在類定義時明確排除多個字段，或繼承場景下的字段排除；`@JsonIgnore` 則更直接地用於標記單個具體字段。

### 格式化 JSON 數據

`@JsonFormat` 用於指定屬性在序列化和反序列化時的格式。常用於日期時間類型的格式化。

比如：

```java
// 指定 Date 類型序列化爲 ISO 8601 格式字符串，並設置時區爲 GMT
@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd'T'HH:mm:ss.SSS'Z'", timezone = "GMT")
private Date date;
```

### 扁平化 JSON 對象

`@JsonUnwrapped` 註解作用於字段上，用於在序列化時將其嵌套對象的屬性“提升”到當前對象的層級，反序列化時執行相反操作。這可以使 JSON 結構更扁平。

假設有 `Account` 類，包含 `Location` 和 `PersonInfo` 兩個嵌套對象。

```java
@Getter
@Setter
@ToString
public class Account {
    private Location location;
    private PersonInfo personInfo;

  @Getter
  @Setter
  @ToString
  public static class Location {
     private String provinceName;
     private String countyName;
  }
  @Getter
  @Setter
  @ToString
  public static class PersonInfo {
    private String userName;
    private String fullName;
  }
}

```

未扁平化之前的 JSON 結構：

```json
{
  "location": {
    "provinceName": "湖北",
    "countyName": "武漢"
  },
  "personInfo": {
    "userName": "coder1234",
    "fullName": "shaungkou"
  }
}
```

使用`@JsonUnwrapped` 扁平對象：

```java
@Getter
@Setter
@ToString
public class Account {
    @JsonUnwrapped
    private Location location;
    @JsonUnwrapped
    private PersonInfo personInfo;
    ......
}
```

扁平化後的 JSON 結構：

```json
{
  "provinceName": "湖北",
  "countyName": "武漢",
  "userName": "coder1234",
  "fullName": "shaungkou"
}
```

## 測試

`@ActiveProfiles`一般作用於測試類上， 用於聲明生效的 Spring 配置文件。

```java
// 指定在 RANDOM_PORT 上啓動應用上下文，並激活 "test" profile
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
@Slf4j
public abstract class TestBase {
    // Common test setup or abstract methods...
}
```

`@Test` 是 JUnit 框架（通常是 JUnit 5 Jupiter）提供的註解，用於標記一個方法爲測試方法。雖然不是 Spring 自身的註解，但它是執行單元測試和集成測試的基礎。

`@Transactional`被聲明的測試方法的數據會回滾，避免污染測試數據。

`@WithMockUser` 是 Spring Security Test 模塊提供的註解，用於在測試期間模擬一個已認證的用戶。可以方便地指定用戶名、密碼、角色（authorities）等信息，從而測試受安全保護的端點或方法。

```java
public class MyServiceTest extends TestBase { // Assuming TestBase provides Spring context

    @Test
    @Transactional // 測試數據將回滾
    @WithMockUser(username = "test-user", authorities = { "ROLE_TEACHER", "read" }) // 模擬一個名爲 "test-user"，擁有 TEACHER 角色和 read 權限的用戶
    void should_perform_action_requiring_teacher_role() throws Exception {
        // ... 測試邏輯 ...
        // 這裏可以調用需要 "ROLE_TEACHER" 權限的服務方法
    }
}
```

<!-- @include: @article-footer.snippet.md -->
