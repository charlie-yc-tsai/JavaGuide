---
title: Java 反射機制詳解
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: 反射,Class,Method,Field,動態代理,運行時分析,框架原理
  - - meta
    - name: description
      content: 系統講解 Java 反射的核心概念與常見用法，結合動態代理與框架底層機制理解運行時能力。
---

## 何爲反射？

如果說大家研究過框架的底層原理或者咱們自己寫過框架的話，一定對反射這個概念不陌生。

反射之所以被稱爲框架的靈魂，主要是因爲它賦予了我們在運行時分析類以及執行類中方法的能力。

通過反射你可以獲取任意一個類的所有屬性和方法，你還可以調用這些方法和屬性。

## 反射的應用場景瞭解麼？

像咱們平時大部分時候都是在寫業務代碼，很少會接觸到直接使用反射機制的場景。

但是，這並不代表反射沒有用。相反，正是因爲反射，你才能這麼輕鬆地使用各種框架。像 Spring/Spring Boot、MyBatis 等等框架中都大量使用了反射機制。

**這些框架中也大量使用了動態代理，而動態代理的實現也依賴反射。**

比如下面是通過 JDK 實現動態代理的示例代碼，其中就使用了反射類 `Method` 來調用指定的方法。

```java
public class DebugInvocationHandler implements InvocationHandler {
    /**
     * 代理類中的真實對象
     */
    private final Object target;

    public DebugInvocationHandler(Object target) {
        this.target = target;
    }


    public Object invoke(Object proxy, Method method, Object[] args) throws InvocationTargetException, IllegalAccessException {
        System.out.println("before method " + method.getName());
        Object result = method.invoke(target, args);
        System.out.println("after method " + method.getName());
        return result;
    }
}

```

另外，像 Java 中的一大利器 **註解** 的實現也用到了反射。

爲什麼你使用 Spring 的時候 ，一個`@Component`註解就聲明瞭一個類爲 Spring Bean 呢？爲什麼你通過一個 `@Value`註解就讀取到配置文件中的值呢？究竟是怎麼起作用的呢？

這些都是因爲你可以基於反射分析類，然後獲取到類/屬性/方法/方法的參數上的註解。你獲取到註解之後，就可以做進一步的處理。

## 談談反射機制的優缺點

**優點**：可以讓咱們的代碼更加靈活、爲各種框架提供開箱即用的功能提供了便利

**缺點**：讓我們在運行時有了分析操作類的能力，這同樣也增加了安全問題。比如可以無視泛型參數的安全檢查（泛型參數的安全檢查發生在編譯時）。另外，反射的性能也要稍差點，不過，對於框架來說實際是影響不大的。相關閱讀：[Java Reflection: Why is it so slow?](https://stackoverflow.com/questions/1392351/java-reflection-why-is-it-so-slow)

## 反射實戰

### 獲取 Class 對象的四種方式

如果我們動態獲取到這些信息，我們需要依靠 Class 對象。Class 類對象將一個類的方法、變量等信息告訴運行的程序。Java 提供了四種方式獲取 Class 對象:

**1. 知道具體類的情況下可以使用：**

```java
Class alunbarClass = TargetObject.class;
```

但是我們一般是不知道具體類的，基本都是通過遍歷包下面的類來獲取 Class 對象，通過此方式獲取 Class 對象不會進行初始化

**2. 通過 `Class.forName()`傳入類的全路徑獲取：**

```java
Class alunbarClass1 = Class.forName("cn.javaguide.TargetObject");
```

**3. 通過對象實例`instance.getClass()`獲取：**

```java
TargetObject o = new TargetObject();
Class alunbarClass2 = o.getClass();
```

**4. 通過類加載器`xxxClassLoader.loadClass()`傳入類路徑獲取:**

```java
ClassLoader.getSystemClassLoader().loadClass("cn.javaguide.TargetObject");
```

通過類加載器獲取 Class 對象不會進行初始化，意味着不進行包括初始化等一系列步驟，靜態代碼塊和靜態對象不會得到執行

### 反射的一些基本操作

1. 創建一個我們要使用反射操作的類 `TargetObject`。

```java
package cn.javaguide;

public class TargetObject {
    private String value;

    public TargetObject() {
        value = "JavaGuide";
    }

    public void publicMethod(String s) {
        System.out.println("I love " + s);
    }

    private void privateMethod() {
        System.out.println("value is " + value);
    }
}
```

2. 使用反射操作這個類的方法以及屬性

```java
package cn.javaguide;

import java.lang.reflect.Field;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;

public class Main {
    public static void main(String[] args) throws ClassNotFoundException, NoSuchMethodException, IllegalAccessException, InstantiationException, InvocationTargetException, NoSuchFieldException {
        /**
         * 獲取 TargetObject 類的 Class 對象並且創建 TargetObject 類實例
         */
        Class<?> targetClass = Class.forName("cn.javaguide.TargetObject");
        TargetObject targetObject = (TargetObject) targetClass.newInstance();
        /**
         * 獲取 TargetObject 類中定義的所有方法
         */
        Method[] methods = targetClass.getDeclaredMethods();
        for (Method method : methods) {
            System.out.println(method.getName());
        }

        /**
         * 獲取指定方法並調用
         */
        Method publicMethod = targetClass.getDeclaredMethod("publicMethod",
                String.class);

        publicMethod.invoke(targetObject, "JavaGuide");

        /**
         * 獲取指定參數並對參數進行修改
         */
        Field field = targetClass.getDeclaredField("value");
        //爲了對類中的參數進行修改我們取消安全檢查
        field.setAccessible(true);
        field.set(targetObject, "JavaGuide");

        /**
         * 調用 private 方法
         */
        Method privateMethod = targetClass.getDeclaredMethod("privateMethod");
        //爲了調用private方法我們取消安全檢查
        privateMethod.setAccessible(true);
        privateMethod.invoke(targetObject);
    }
}

```

輸出內容：

```plain
publicMethod
privateMethod
I love JavaGuide
value is JavaGuide
```

**注意** : 有讀者提到上面代碼運行會拋出 `ClassNotFoundException` 異常，具體原因是你沒有下面把這段代碼的包名替換成自己創建的 `TargetObject` 所在的包 。
可以參考：<https://www.cnblogs.com/chanshuyi/p/head_first_of_reflection.html> 這篇文章。

```java
Class<?> targetClass = Class.forName("cn.javaguide.TargetObject");
```

<!-- @include: @article-footer.snippet.md -->
