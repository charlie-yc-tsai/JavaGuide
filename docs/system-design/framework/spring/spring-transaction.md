---
title: Spring 事務詳解
category: 框架
tag:
  - Spring
---

前段時間答應讀者的 **Spring 事務** 分析總結終於來了。這部分內容比較重要，不論是對於工作還是面試，但是網上比較好的參考資料比較少。

## 什麼是事務？

**事務是邏輯上的一組操作，要麼都執行，要麼都不執行。**

相信大家應該都能背上面這句話了，下面我結合我們日常的真實開發來談一談。

我們系統的每個業務方法可能包括了多個原子性的數據庫操作，比如下面的 `savePerson()` 方法中就有兩個原子性的數據庫操作。這些原子性的數據庫操作是有依賴的，它們要麼都執行，要不就都不執行。

```java
  public void savePerson() {
    personDao.save(person);
    personDetailDao.save(personDetail);
  }
```

另外，需要格外注意的是：**事務能否生效數據庫引擎是否支持事務是關鍵。比如常用的 MySQL 數據庫默認使用支持事務的 `innodb`引擎。但是，如果把數據庫引擎變爲 `myisam`，那麼程序也就不再支持事務了！**

事務最經典也經常被拿出來說例子就是轉賬了。假如小明要給小紅轉賬 1000 元，這個轉賬會涉及到兩個關鍵操作就是：

> 1. 將小明的餘額減少 1000 元。
> 2. 將小紅的餘額增加 1000 元。

萬一在這兩個操作之間突然出現錯誤比如銀行系統崩潰或者網絡故障，導致小明餘額減少而小紅的餘額沒有增加，這樣就不對了。事務就是保證這兩個關鍵操作要麼都成功，要麼都要失敗。

![事務示意圖](https://oss.javaguide.cn/github/javaguide/mysql/%E4%BA%8B%E5%8A%A1%E7%A4%BA%E6%84%8F%E5%9B%BE.png)

```java
public class OrdersService {
  private AccountDao accountDao;

  public void setOrdersDao(AccountDao accountDao) {
    this.accountDao = accountDao;
  }

  @Transactional(propagation = Propagation.REQUIRED,
                isolation = Isolation.DEFAULT, readOnly = false, timeout = -1)
  public void accountMoney() {
    //小紅賬戶多1000
    accountDao.addMoney(1000,xiaohong);
    //模擬突然出現的異常，比如銀行中可能爲突然停電等等
    //如果沒有配置事務管理的話會造成，小紅賬戶多了1000而小明賬戶沒有少錢
    int i = 10 / 0;
    //小王賬戶少1000
    accountDao.reduceMoney(1000,xiaoming);
  }
}
```

另外，數據庫事務的 ACID 四大特性是事務的基礎，下面簡單來瞭解一下。

## 事務的特性（ACID）瞭解麼?

1. **原子性**（`Atomicity`）：事務是最小的執行單位，不允許分割。事務的原子性確保動作要麼全部完成，要麼完全不起作用；
2. **一致性**（`Consistency`）：執行事務前後，數據保持一致，例如轉賬業務中，無論事務是否成功，轉賬者和收款人的總額應該是不變的；
3. **隔離性**（`Isolation`）：併發訪問數據庫時，一個用戶的事務不被其他事務所幹擾，各併發事務之間數據庫是獨立的；
4. **持久性**（`Durability`）：一個事務被提交之後。它對數據庫中數據的改變是持久的，即使數據庫發生故障也不應該對其有任何影響。

🌈 這裏要額外補充一點：**只有保證了事務的持久性、原子性、隔離性之後，一致性才能得到保障。也就是說 A、I、D 是手段，C 是目的！** 想必大家也和我一樣，被 ACID 這個概念被誤導了很久! 我也是看周志明老師的公開課[《周志明的軟件架構課》](https://time.geekbang.org/opencourse/intro/100064201)才搞清楚的（多看好書！！！）。

![AID->C](https://oss.javaguide.cn/github/javaguide/mysql/AID->C.png)

另外，DDIA 也就是 [《Designing Data-Intensive Application（數據密集型應用系統設計）》](https://book.douban.com/subject/30329536/) 的作者在他的這本書中如是說：

> Atomicity, isolation, and durability are properties of the database, whereas consis‐ tency (in the ACID sense) is a property of the application. The application may rely on the database’s atomicity and isolation properties in order to achieve consistency, but it’s not up to the database alone.
>
> 翻譯過來的意思是：原子性，隔離性和持久性是數據庫的屬性，而一致性（在 ACID 意義上）是應用程序的屬性。應用可能依賴數據庫的原子性和隔離屬性來實現一致性，但這並不僅取決於數據庫。因此，字母 C 不屬於 ACID 。

《Designing Data-Intensive Application（數據密集型應用系統設計）》這本書強推一波，值得讀很多遍！豆瓣有接近 90% 的人看了這本書之後給了五星好評。另外，中文翻譯版本已經在 GitHub 開源，地址：[https://github.com/Vonng/ddia](https://github.com/Vonng/ddia) 。

## 詳談 Spring 對事務的支持

> ⚠️ 再提醒一次：你的程序是否支持事務首先取決於數據庫 ，比如使用 MySQL 的話，如果你選擇的是 innodb 引擎，那麼恭喜你，是可以支持事務的。但是，如果你的 MySQL 數據庫使用的是 myisam 引擎的話，那不好意思，從根上就是不支持事務的。

這裏再多提一下一個非常重要的知識點：**MySQL 怎麼保證原子性的？**

我們知道如果想要保證事務的原子性，就需要在異常發生時，對已經執行的操作進行**回滾**，在 MySQL 中，恢復機制是通過 **回滾日誌（undo log）** 實現的，所有事務進行的修改都會先記錄到這個回滾日誌中，然後再執行相關的操作。如果執行過程中遇到異常的話，我們直接利用 **回滾日誌** 中的信息將數據回滾到修改之前的樣子即可！並且，回滾日誌會先於數據持久化到磁盤上。這樣就保證了即使遇到數據庫突然宕機等情況，當用戶再次啓動數據庫的時候，數據庫還能夠通過查詢回滾日誌來回滾之前未完成的事務。

### Spring 支持兩種方式的事務管理

#### 編程式事務管理

通過 `TransactionTemplate`或者`TransactionManager`手動管理事務，實際應用中很少使用，但是對於你理解 Spring 事務管理原理有幫助。

使用`TransactionTemplate` 進行編程式事務管理的示例代碼如下：

```java
@Autowired
private TransactionTemplate transactionTemplate;
public void testTransaction() {

        transactionTemplate.execute(new TransactionCallbackWithoutResult() {
            @Override
            protected void doInTransactionWithoutResult(TransactionStatus transactionStatus) {

                try {

                    // ....  業務代碼
                } catch (Exception e){
                    //回滾
                    transactionStatus.setRollbackOnly();
                }

            }
        });
}
```

使用 `TransactionManager` 進行編程式事務管理的示例代碼如下：

```java
@Autowired
private PlatformTransactionManager transactionManager;

public void testTransaction() {

  TransactionStatus status = transactionManager.getTransaction(new DefaultTransactionDefinition());
          try {
               // ....  業務代碼
              transactionManager.commit(status);
          } catch (Exception e) {
              transactionManager.rollback(status);
          }
}
```

#### 聲明式事務管理

推薦使用（代碼侵入性最小），實際是通過 AOP 實現（基於`@Transactional` 的全註解方式使用最多）。

使用 `@Transactional`註解進行事務管理的示例代碼如下：

```java
@Transactional(propagation = Propagation.REQUIRED)
public void aMethod {
  //do something
  B b = new B();
  C c = new C();
  b.bMethod();
  c.cMethod();
}
```

### Spring 事務管理接口介紹

Spring 框架中，事務管理相關最重要的 3 個接口如下：

- **`PlatformTransactionManager`**：（平臺）事務管理器，Spring 事務策略的核心。
- **`TransactionDefinition`**：事務定義信息(事務隔離級別、傳播行爲、超時、只讀、回滾規則)。
- **`TransactionStatus`**：事務運行狀態。

我們可以把 **`PlatformTransactionManager`** 接口可以被看作是事務上層的管理者，而 **`TransactionDefinition`** 和 **`TransactionStatus`** 這兩個接口可以看作是事務的描述。

**`PlatformTransactionManager`** 會根據 **`TransactionDefinition`** 的定義比如事務超時時間、隔離級別、傳播行爲等來進行事務管理 ，而 **`TransactionStatus`** 接口則提供了一些方法來獲取事務相應的狀態比如是否新事務、是否可以回滾等等。

#### PlatformTransactionManager:事務管理接口

**Spring 並不直接管理事務，而是提供了多種事務管理器** 。Spring 事務管理器的接口是：**`PlatformTransactionManager`** 。

通過這個接口，Spring 爲各個平臺如：JDBC(`DataSourceTransactionManager`)、Hibernate(`HibernateTransactionManager`)、JPA(`JpaTransactionManager`)等都提供了對應的事務管理器，但是具體的實現就是各個平臺自己的事情了。

**`PlatformTransactionManager` 接口的具體實現如下:**

![](./images/spring-transaction/PlatformTransactionManager.png)

`PlatformTransactionManager`接口中定義了三個方法：

```java
package org.springframework.transaction;

import org.springframework.lang.Nullable;

public interface PlatformTransactionManager {
    //獲得事務
    TransactionStatus getTransaction(@Nullable TransactionDefinition var1) throws TransactionException;
    //提交事務
    void commit(TransactionStatus var1) throws TransactionException;
    //回滾事務
    void rollback(TransactionStatus var1) throws TransactionException;
}

```

**這裏多插一嘴。爲什麼要定義或者說抽象出來`PlatformTransactionManager`這個接口呢？**

主要是因爲要將事務管理行爲抽象出來，然後不同的平臺去實現它，這樣我們可以保證提供給外部的行爲不變，方便我們擴展。

我前段時間在我的[知識星球](https://javaguide.cn/about-the-author/zhishixingqiu-two-years.html)分享過：**“爲什麼我們要用接口？”** 。

> 《設計模式》（GOF 那本）這本書在很多年前都提到過說要基於接口而非實現編程，你真的知道爲什麼要基於接口編程麼？
>
> 縱觀開源框架和項目的源碼，接口是它們不可或缺的重要組成部分。要理解爲什麼要用接口，首先要搞懂接口提供了什麼功能。我們可以把接口理解爲提供了一系列功能列表的約定，接口本身不提供功能，它只定義行爲。但是誰要用，就要先實現我，遵守我的約定，然後再自己去實現我定義的要實現的功能。
>
> 舉個例子，我上個項目有發送短信的需求，爲此，我們定了一個接口，接口只有兩個方法:
>
> 1.發送短信 2.處理發送結果的方法。
>
> 剛開始我們用的是阿里雲短信服務，然後我們實現這個接口完成了一個阿里雲短信的服務。後來，我們突然又換到了別的短信服務平臺，我們這個時候只需要再實現這個接口即可。這樣保證了我們提供給外部的行爲不變。幾乎不需要改變什麼代碼，我們就輕鬆完成了需求的轉變，提高了代碼的靈活性和可擴展性。
>
> 什麼時候用接口？當你要實現的功能模塊設計抽象行爲的時候，比如發送短信的服務，圖牀的存儲服務等等。

#### TransactionDefinition:事務屬性

事務管理器接口 **`PlatformTransactionManager`** 通過 **`getTransaction(TransactionDefinition definition)`** 方法來得到一個事務，這個方法裏面的參數是 **`TransactionDefinition`** 類 ，這個類就定義了一些基本的事務屬性。

**什麼是事務屬性呢？** 事務屬性可以理解成事務的一些基本配置，描述了事務策略如何應用到方法上。

事務屬性包含了 5 個方面：

- 隔離級別
- 傳播行爲
- 回滾規則
- 是否只讀
- 事務超時

`TransactionDefinition` 接口中定義了 5 個方法以及一些表示事務屬性的常量比如隔離級別、傳播行爲等等。

```java
package org.springframework.transaction;

import org.springframework.lang.Nullable;

public interface TransactionDefinition {
    int PROPAGATION_REQUIRED = 0;
    int PROPAGATION_SUPPORTS = 1;
    int PROPAGATION_MANDATORY = 2;
    int PROPAGATION_REQUIRES_NEW = 3;
    int PROPAGATION_NOT_SUPPORTED = 4;
    int PROPAGATION_NEVER = 5;
    int PROPAGATION_NESTED = 6;
    int ISOLATION_DEFAULT = -1;
    int ISOLATION_READ_UNCOMMITTED = 1;
    int ISOLATION_READ_COMMITTED = 2;
    int ISOLATION_REPEATABLE_READ = 4;
    int ISOLATION_SERIALIZABLE = 8;
    int TIMEOUT_DEFAULT = -1;
    // 返回事務的傳播行爲，默認值爲 REQUIRED。
    int getPropagationBehavior();
    //返回事務的隔離級別，默認值是 DEFAULT
    int getIsolationLevel();
    // 返回事務的超時時間，默認值爲-1。如果超過該時間限制但事務還沒有完成，則自動回滾事務。
    int getTimeout();
    // 返回是否爲只讀事務，默認值爲 false
    boolean isReadOnly();

    @Nullable
    String getName();
}
```

#### TransactionStatus:事務狀態

`TransactionStatus`接口用來記錄事務的狀態 該接口定義了一組方法,用來獲取或判斷事務的相應狀態信息。

`PlatformTransactionManager.getTransaction(…)`方法返回一個 `TransactionStatus` 對象。

**TransactionStatus 接口內容如下：**

```java
public interface TransactionStatus{
    boolean isNewTransaction(); // 是否是新的事務
    boolean hasSavepoint(); // 是否有恢復點
    void setRollbackOnly();  // 設置爲只回滾
    boolean isRollbackOnly(); // 是否爲只回滾
    boolean isCompleted; // 是否已完成
}
```

### 事務屬性詳解

實際業務開發中，大家一般都是使用 `@Transactional` 註解來開啓事務，很多人並不清楚這個註解裏面的參數是什麼意思，有什麼用。爲了更好的在項目中使用事務管理，強烈推薦好好閱讀一下下面的內容。

#### 事務傳播行爲

**事務傳播行爲是爲了解決業務層方法之間互相調用的事務問題**。

當事務方法被另一個事務方法調用時，必須指定事務應該如何傳播。例如：方法可能繼續在現有事務中運行，也可能開啓一個新事務，並在自己的事務中運行。

舉個例子：我們在 A 類的`aMethod()`方法中調用了 B 類的 `bMethod()` 方法。這個時候就涉及到業務層方法之間互相調用的事務問題。如果我們的 `bMethod()`如果發生異常需要回滾，如何配置事務傳播行爲才能讓 `aMethod()`也跟着回滾呢？這個時候就需要事務傳播行爲的知識了，如果你不知道的話一定要好好看一下。

```java
@Service
Class A {
    @Autowired
    B b;
    @Transactional(propagation = Propagation.xxx)
    public void aMethod {
        //do something
        b.bMethod();
    }
}

@Service
Class B {
    @Transactional(propagation = Propagation.xxx)
    public void bMethod {
       //do something
    }
}
```

在`TransactionDefinition`定義中包括瞭如下幾個表示傳播行爲的常量：

```java
public interface TransactionDefinition {
    int PROPAGATION_REQUIRED = 0;
    int PROPAGATION_SUPPORTS = 1;
    int PROPAGATION_MANDATORY = 2;
    int PROPAGATION_REQUIRES_NEW = 3;
    int PROPAGATION_NOT_SUPPORTED = 4;
    int PROPAGATION_NEVER = 5;
    int PROPAGATION_NESTED = 6;
    ......
}
```

不過，爲了方便使用，Spring 相應地定義了一個枚舉類：`Propagation`

```java
package org.springframework.transaction.annotation;

import org.springframework.transaction.TransactionDefinition;

public enum Propagation {

    REQUIRED(TransactionDefinition.PROPAGATION_REQUIRED),

    SUPPORTS(TransactionDefinition.PROPAGATION_SUPPORTS),

    MANDATORY(TransactionDefinition.PROPAGATION_MANDATORY),

    REQUIRES_NEW(TransactionDefinition.PROPAGATION_REQUIRES_NEW),

    NOT_SUPPORTED(TransactionDefinition.PROPAGATION_NOT_SUPPORTED),

    NEVER(TransactionDefinition.PROPAGATION_NEVER),

    NESTED(TransactionDefinition.PROPAGATION_NESTED);

    private final int value;

    Propagation(int value) {
        this.value = value;
    }

    public int value() {
        return this.value;
    }

}

```

**正確的事務傳播行爲可能的值如下**：

**1.`TransactionDefinition.PROPAGATION_REQUIRED`**

使用的最多的一個事務傳播行爲，我們平時經常使用的`@Transactional`註解默認使用就是這個事務傳播行爲。如果當前存在事務，則加入該事務；如果當前沒有事務，則創建一個新的事務。也就是說：

- 如果外部方法沒有開啓事務的話，`Propagation.REQUIRED`修飾的內部方法會新開啓自己的事務，且開啓的事務相互獨立，互不幹擾。
- 如果外部方法開啓事務並且被`Propagation.REQUIRED`的話，所有`Propagation.REQUIRED`修飾的內部方法和外部方法均屬於同一事務 ，只要一個方法回滾，整個事務均回滾。

舉個例子：如果我們上面的`aMethod()`和`bMethod()`使用的都是`PROPAGATION_REQUIRED`傳播行爲的話，兩者使用的就是同一個事務，只要其中一個方法回滾，整個事務均回滾。

```java
@Service
Class A {
    @Autowired
    B b;
    @Transactional(propagation = Propagation.REQUIRED)
    public void aMethod {
        //do something
        b.bMethod();
    }
}
@Service
Class B {
    @Transactional(propagation = Propagation.REQUIRED)
    public void bMethod {
       //do something
    }
}
```

**`2.TransactionDefinition.PROPAGATION_REQUIRES_NEW`**

創建一個新的事務，如果當前存在事務，則把當前事務掛起。也就是說不管外部方法是否開啓事務，`Propagation.REQUIRES_NEW`修飾的內部方法會新開啓自己的事務，且開啓的事務相互獨立，互不幹擾。

舉個例子：如果我們上面的`bMethod()`使用`PROPAGATION_REQUIRES_NEW`事務傳播行爲修飾，`aMethod`還是用`PROPAGATION_REQUIRED`修飾的話。如果`aMethod()`發生異常回滾，`bMethod()`不會跟着回滾，因爲 `bMethod()`開啓了獨立的事務。但是，如果 `bMethod()`拋出了未被捕獲的異常並且這個異常滿足事務回滾規則的話,`aMethod()`同樣也會回滾，因爲這個異常被 `aMethod()`的事務管理機制檢測到了。

```java
@Service
Class A {
    @Autowired
    B b;
    @Transactional(propagation = Propagation.REQUIRED)
    public void aMethod {
        //do something
        b.bMethod();
    }
}

@Service
Class B {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void bMethod {
       //do something
    }
}
```

**3.`TransactionDefinition.PROPAGATION_NESTED`**:

如果當前存在事務，則創建一個事務作爲當前事務的嵌套事務執行； 如果當前沒有事務，就執行與`TransactionDefinition.PROPAGATION_REQUIRED`類似的操作。也就是說：

- 在外部方法開啓事務的情況下，在內部開啓一個新的事務，作爲嵌套事務存在。
- 如果外部方法無事務，則單獨開啓一個事務，與 `PROPAGATION_REQUIRED` 類似。

`TransactionDefinition.PROPAGATION_NESTED`代表的嵌套事務以父子關係呈現，其核心理念是子事務不會獨立提交，依賴於父事務，在父事務中運行；當父事務提交時，子事務也會隨着提交，理所當然的，當父事務回滾時，子事務也會回滾；
> 與`TransactionDefinition.PROPAGATION_REQUIRES_NEW`區別於：`PROPAGATION_REQUIRES_NEW`是獨立事務，不依賴於外部事務，以平級關係呈現，執行完就會立即提交，與外部事務無關；

子事務也有自己的特性，可以獨立進行回滾，不會引發父事務的回滾，但是前提是需要處理子事務的異常，避免異常被父事務感知導致外部事務回滾；

舉個例子： 
- 如果 `aMethod()` 回滾的話，作爲嵌套事務的`bMethod()`會回滾。
- 如果 `bMethod()` 回滾的話，`aMethod()`是否回滾，要看`bMethod()`的異常是否被處理：
  - `bMethod()`的異常沒有被處理，即`bMethod()`內部沒有處理異常，且`aMethod()`也沒有處理異常，那麼`aMethod()`將感知異常致使整體回滾。
    ```java
    @Service
    Class A {
        @Autowired
        B b;
        @Transactional(propagation = Propagation.REQUIRED)
        public void aMethod (){
            //do something
            b.bMethod();
        }
    }
    
    @Service
    Class B {
        @Transactional(propagation = Propagation.NESTED)
        public void bMethod (){
           //do something and throw an exception
        }
    }
    ```
  - `bMethod()`處理異常或`aMethod()`處理異常，`aMethod()`不會回滾。

    ```java
    @Service
    Class A {
        @Autowired
        B b;
        @Transactional(propagation = Propagation.REQUIRED)
        public void aMethod (){
            //do something
            try {
                b.bMethod();
            } catch (Exception e) {
                System.out.println("方法回滾");
            }
        }
    }
    
    @Service
    Class B {
        @Transactional(propagation = Propagation.NESTED)
        public void bMethod {
           //do something and throw an exception
        }
    }
    ```

**4.`TransactionDefinition.PROPAGATION_MANDATORY`**

如果當前存在事務，則加入該事務；如果當前沒有事務，則拋出異常。（mandatory：強制性）

這個使用的很少，就不舉例子來說了。

**若是錯誤的配置以下 3 種事務傳播行爲，事務將不會發生回滾，這裏不對照案例講解了，使用的很少。**

- **`TransactionDefinition.PROPAGATION_SUPPORTS`**: 如果當前存在事務，則加入該事務；如果當前沒有事務，則以非事務的方式繼續運行。
- **`TransactionDefinition.PROPAGATION_NOT_SUPPORTED`**: 以非事務方式運行，如果當前存在事務，則把當前事務掛起。
- **`TransactionDefinition.PROPAGATION_NEVER`**: 以非事務方式運行，如果當前存在事務，則拋出異常。

更多關於事務傳播行爲的內容請看這篇文章：[《太難了~面試官讓我結合案例講講自己對 Spring 事務傳播行爲的理解。》](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247486668&idx=2&sn=0381e8c836442f46bdc5367170234abb&chksm=cea24307f9d5ca11c96943b3ccfa1fc70dc97dd87d9c540388581f8fe6d805ff548dff5f6b5b&token=1776990505&lang=zh_CN#rd)

#### 事務隔離級別

`TransactionDefinition` 接口中定義了五個表示隔離級別的常量：

```java
public interface TransactionDefinition {
    ......
    int ISOLATION_DEFAULT = -1;
    int ISOLATION_READ_UNCOMMITTED = 1;
    int ISOLATION_READ_COMMITTED = 2;
    int ISOLATION_REPEATABLE_READ = 4;
    int ISOLATION_SERIALIZABLE = 8;
    ......
}
```

和事務傳播行爲那塊一樣，爲了方便使用，Spring 也相應地定義了一個枚舉類：`Isolation`

```java
public enum Isolation {

  DEFAULT(TransactionDefinition.ISOLATION_DEFAULT),

  READ_UNCOMMITTED(TransactionDefinition.ISOLATION_READ_UNCOMMITTED),

  READ_COMMITTED(TransactionDefinition.ISOLATION_READ_COMMITTED),

  REPEATABLE_READ(TransactionDefinition.ISOLATION_REPEATABLE_READ),

  SERIALIZABLE(TransactionDefinition.ISOLATION_SERIALIZABLE);

  private final int value;

  Isolation(int value) {
    this.value = value;
  }

  public int value() {
    return this.value;
  }

}
```

下面我依次對每一種事務隔離級別進行介紹：

- **`TransactionDefinition.ISOLATION_DEFAULT`** :使用後端數據庫默認的隔離級別，MySQL 默認採用的 `REPEATABLE_READ` 隔離級別 Oracle 默認採用的 `READ_COMMITTED` 隔離級別.
- **`TransactionDefinition.ISOLATION_READ_UNCOMMITTED`** :最低的隔離級別，使用這個隔離級別很少，因爲它允許讀取尚未提交的數據變更，**可能會導致髒讀、幻讀或不可重複讀**
- **`TransactionDefinition.ISOLATION_READ_COMMITTED`** : 允許讀取併發事務已經提交的數據，**可以阻止髒讀，但是幻讀或不可重複讀仍有可能發生**
- **`TransactionDefinition.ISOLATION_REPEATABLE_READ`** : 對同一字段的多次讀取結果都是一致的，除非數據是被本身事務自己所修改，**可以阻止髒讀和不可重複讀，但幻讀仍有可能發生。**
- **`TransactionDefinition.ISOLATION_SERIALIZABLE`** : 最高的隔離級別，完全服從 ACID 的隔離級別。所有的事務依次逐個執行，這樣事務之間就完全不可能產生幹擾，也就是說，**該級別可以防止髒讀、不可重複讀以及幻讀**。但是這將嚴重影響程序的性能。通常情況下也不會用到該級別。

相關閱讀：[MySQL 事務隔離級別詳解](https://javaguide.cn/database/mysql/transaction-isolation-level.html)。

#### 事務超時屬性

所謂事務超時，就是指一個事務所允許執行的最長時間，如果超過該時間限制但事務還沒有完成，則自動回滾事務。在 `TransactionDefinition` 中以 int 的值來表示超時時間，其單位是秒，默認值爲-1，這表示事務的超時時間取決於底層事務系統或者沒有超時時間。

#### 事務只讀屬性

```java
package org.springframework.transaction;

import org.springframework.lang.Nullable;

public interface TransactionDefinition {
    ......
    // 返回是否爲只讀事務，默認值爲 false
    boolean isReadOnly();

}
```

對於只有讀取數據查詢的事務，可以指定事務類型爲 readonly，即只讀事務。只讀事務不涉及數據的修改，數據庫會提供一些優化手段，適合用在有多條數據庫查詢操作的方法中。

很多人就會疑問了，爲什麼我一個數據查詢操作還要啓用事務支持呢？

拿 MySQL 的 innodb 舉例子，根據官網 [https://dev.mysql.com/doc/refman/5.7/en/innodb-autocommit-commit-rollback.html](https://dev.mysql.com/doc/refman/5.7/en/innodb-autocommit-commit-rollback.html) 描述：

> MySQL 默認對每一個新建立的連接都啓用了`autocommit`模式。在該模式下，每一個發送到 MySQL 服務器的`sql`語句都會在一個單獨的事務中進行處理，執行結束後會自動提交事務，並開啓一個新的事務。

但是，如果你給方法加上了`Transactional`註解的話，這個方法執行的所有`sql`會被放在一個事務中。如果聲明瞭只讀事務的話，數據庫就會去優化它的執行，並不會帶來其他的什麼收益。

如果不加`Transactional`，每條`sql`會開啓一個單獨的事務，中間被其它事務改了數據，都會實時讀取到最新值。

分享一下關於事務只讀屬性，其他人的解答：

- 如果你一次執行單條查詢語句，則沒有必要啓用事務支持，數據庫默認支持 SQL 執行期間的讀一致性；
- 如果你一次執行多條查詢語句，例如統計查詢，報表查詢，在這種場景下，多條查詢 SQL 必須保證整體的讀一致性，否則，在前條 SQL 查詢之後，後條 SQL 查詢之前，數據被其他用戶改變，則該次整體的統計查詢將會出現讀數據不一致的狀態，此時，應該啓用事務支持

#### 事務回滾規則

這些規則定義了哪些異常會導致事務回滾而哪些不會。默認情況下，事務只有遇到運行期異常（`RuntimeException` 的子類）時纔會回滾，`Error` 也會導致事務回滾，但是，在遇到檢查型（Checked）異常時不會回滾。

![](./images/spring-transaction/roollbackFor.png)

如果你想要回滾你定義的特定的異常類型的話，可以這樣：

```java
@Transactional(rollbackFor= MyException.class)
```

### @Transactional 註解使用詳解

#### `@Transactional` 的作用範圍

1. **方法**：推薦將註解使用於方法上，不過需要注意的是：**該註解只能應用到 public 方法上，否則不生效。**
2. **類**：如果這個註解使用在類上的話，表明該註解對該類中所有的 public 方法都生效。
3. **接口**：不推薦在接口上使用。

#### `@Transactional` 的常用配置參數

`@Transactional`註解源碼如下，裏麪包含了基本事務屬性的配置：

```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Inherited
@Documented
public @interface Transactional {

  @AliasFor("transactionManager")
  String value() default "";

  @AliasFor("value")
  String transactionManager() default "";

  Propagation propagation() default Propagation.REQUIRED;

  Isolation isolation() default Isolation.DEFAULT;

  int timeout() default TransactionDefinition.TIMEOUT_DEFAULT;

  boolean readOnly() default false;

  Class<? extends Throwable>[] rollbackFor() default {};

  String[] rollbackForClassName() default {};

  Class<? extends Throwable>[] noRollbackFor() default {};

  String[] noRollbackForClassName() default {};

}
```

**`@Transactional` 的常用配置參數總結（只列出了 5 個我平時比較常用的）：**

| 屬性名      | 說明                                                                                         |
| :---------- | :------------------------------------------------------------------------------------------- |
| propagation | 事務的傳播行爲，默認值爲 REQUIRED，可選的值在上面介紹過                                      |
| isolation   | 事務的隔離級別，默認值採用 DEFAULT，可選的值在上面介紹過                                     |
| timeout     | 事務的超時時間，默認值爲-1（不會超時）。如果超過該時間限制但事務還沒有完成，則自動回滾事務。 |
| readOnly    | 指定事務是否爲只讀事務，默認值爲 false。                                                     |
| rollbackFor | 用於指定能夠觸發事務回滾的異常類型，並且可以指定多個異常類型。                               |

#### `@Transactional` 事務註解原理

面試中在問 AOP 的時候可能會被問到的一個問題。簡單說下吧！

我們知道，**`@Transactional` 的工作機制是基於 AOP 實現的，AOP 又是使用動態代理實現的。如果目標對象實現了接口，默認情況下會採用 JDK 的動態代理，如果目標對象沒有實現了接口,會使用 CGLIB 動態代理。**

🤐 多提一嘴：`createAopProxy()` 方法 決定了是使用 JDK 還是 Cglib 來做動態代理，源碼如下：

```java
public class DefaultAopProxyFactory implements AopProxyFactory, Serializable {

  @Override
  public AopProxy createAopProxy(AdvisedSupport config) throws AopConfigException {
    if (config.isOptimize() || config.isProxyTargetClass() || hasNoUserSuppliedProxyInterfaces(config)) {
      Class<?> targetClass = config.getTargetClass();
      if (targetClass == null) {
        throw new AopConfigException("TargetSource cannot determine target class: " +
            "Either an interface or a target is required for proxy creation.");
      }
      if (targetClass.isInterface() || Proxy.isProxyClass(targetClass)) {
        return new JdkDynamicAopProxy(config);
      }
      return new ObjenesisCglibAopProxy(config);
    }
    else {
      return new JdkDynamicAopProxy(config);
    }
  }
  .......
}
```

如果一個類或者一個類中的 public 方法上被標註`@Transactional` 註解的話，Spring 容器就會在啓動的時候爲其創建一個代理類，在調用被`@Transactional` 註解的 public 方法的時候，實際調用的是，`TransactionInterceptor` 類中的 `invoke()`方法。這個方法的作用就是在目標方法之前開啓事務，方法執行過程中如果遇到異常的時候回滾事務，方法調用完成之後提交事務。

> `TransactionInterceptor` 類中的 `invoke()`方法內部實際調用的是 `TransactionAspectSupport` 類的 `invokeWithinTransaction()`方法。由於新版本的 Spring 對這部分重寫很大，而且用到了很多響應式編程的知識，這裏就不列源碼了。

#### Spring AOP 自調用問題

當一個方法被標記了`@Transactional` 註解的時候，Spring 事務管理器只會在被其他類方法調用的時候生效，而不會在一個類中方法調用生效。

這是因爲 Spring AOP 工作原理決定的。因爲 Spring AOP 使用動態代理來實現事務的管理，它會在運行的時候爲帶有 `@Transactional` 註解的方法生成代理對象，並在方法調用的前後應用事物邏輯。如果該方法被其他類調用我們的代理對象就會攔截方法調用並處理事務。但是在一個類中的其他方法內部調用的時候，我們代理對象就無法攔截到這個內部調用，因此事務也就失效了。

`MyService` 類中的`method1()`調用`method2()`就會導致`method2()`的事務失效。

```java
@Service
public class MyService {

private void method1() {
     method2();
     //......
}
@Transactional
 public void method2() {
     //......
  }
}
```

解決辦法就是避免同一類中自調用或者使用 AspectJ 取代 Spring AOP 代理。

[issue #2091](https://github.com/Snailclimb/JavaGuide/issues/2091)補充了一個例子：

```java
@Service
public class MyService {

private void method1() {
     ((MyService)AopContext.currentProxy()).method2(); // 先獲取該類的代理對象，然後通過代理對象調用method2。
     //......
}
@Transactional
 public void method2() {
     //......
  }
}
```

上面的代碼確實可以在自調用的時候開啓事務，但是這是因爲使用了 `AopContext.currentProxy()` 方法來獲取當前類的代理對象，然後通過代理對象調用 `method2()`。這樣就相當於從外部調用了 `method2()`，所以事務註解纔會生效。我們一般也不會在代碼中這麼寫，所以可以忽略這個特殊的例子。

#### `@Transactional` 的使用注意事項總結

- `@Transactional` 註解只有作用到 public 方法上事務才生效，不推薦在接口上使用；
- 避免同一個類中調用 `@Transactional` 註解的方法，這樣會導致事務失效；
- 正確的設置 `@Transactional` 的 `rollbackFor` 和 `propagation` 屬性，否則事務可能會回滾失敗;
- 被 `@Transactional` 註解的方法所在的類必須被 Spring 管理，否則不生效；
- 底層使用的數據庫必須支持事務機制，否則不生效；
- ……

## 參考

- [總結]Spring 事務管理中@Transactional 的參數:[http://www.mobabel.net/spring 事務管理中 transactional 的參數/](http://www.mobabel.net/spring事務管理中transactional的參數/)
- Spring 官方文檔：[https://docs.spring.io/spring/docs/4.2.x/spring-framework-reference/html/transaction.html](https://docs.spring.io/spring/docs/4.2.x/spring-framework-reference/html/transaction.html)
- 《Spring5 高級編程》
- 透徹的掌握 Spring 中@transactional 的使用: [https://www.ibm.com/developerworks/cn/java/j-master-spring-transactional-use/index.html](https://www.ibm.com/developerworks/cn/java/j-master-spring-transactional-use/index.html)
- Spring 事務的傳播特性：[https://github.com/love-somnus/Spring/wiki/Spring 事務的傳播特性](https://github.com/love-somnus/Spring/wiki/Spring事務的傳播特性)
- [Spring 事務傳播行爲詳解](https://segmentfault.com/a/1190000013341344)：[https://segmentfault.com/a/1190000013341344](https://segmentfault.com/a/1190000013341344)
- 全面分析 Spring 的編程式事務管理及聲明式事務管理：[https://www.ibm.com/developerworks/cn/education/opensource/os-cn-spring-trans/index.html](https://www.ibm.com/developerworks/cn/education/opensource/os-cn-spring-trans/index.html)

<!-- @include: @article-footer.snippet.md -->
