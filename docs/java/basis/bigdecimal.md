---
title: BigDecimal 詳解
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: BigDecimal,浮點數精度,小數運算,compareTo,舍入規則,RoundingMode,divide,阿里巴巴規範
  - - meta
    - name: description
      content: 講解 BigDecimal 的使用場景與核心 API，解決浮點數精度問題並總結常見舍入規則與最佳實踐。
---

《阿里巴巴 Java 開發手冊》中提到：“爲了避免精度丟失，可以使用 `BigDecimal` 來進行浮點數的運算”。

浮點數的運算竟然還會有精度丟失的風險嗎？確實會！

示例代碼：

```java
float a = 2.0f - 1.9f;
float b = 1.8f - 1.7f;
System.out.println(a);// 0.100000024
System.out.println(b);// 0.099999905
System.out.println(a == b);// false
```

**爲什麼浮點數 `float` 或 `double` 運算的時候會有精度丟失的風險呢？**

這個和計算機保存小數的機制有很大關係。我們知道計算機是二進制的，而且計算機在表示一個數字時，寬度是有限的，無限循環的小數存儲在計算機時，只能被截斷，所以就會導致小數精度發生損失的情況。這也就是解釋了爲什麼十進制小數沒有辦法用二進制精確表示。

就比如說十進制下的 0.2 就沒辦法精確轉換成二進制小數：

```java
// 0.2 轉換爲二進制數的過程爲，不斷乘以 2，直到不存在小數爲止，
// 在這個計算過程中，得到的整數部分從上到下排列就是二進制的結果。
0.2 * 2 = 0.4 -> 0
0.4 * 2 = 0.8 -> 0
0.8 * 2 = 1.6 -> 1
0.6 * 2 = 1.2 -> 1
0.2 * 2 = 0.4 -> 0（發生循環）
...
```

關於浮點數的更多內容，建議看一下[計算機系統基礎（四）浮點數](http://kaito-kidd.com/2018/08/08/computer-system-float-point/)這篇文章。

## BigDecimal 介紹

`BigDecimal` 可以實現對小數的運算，不會造成精度丟失。

通常情況下，大部分需要小數精確運算結果的業務場景（比如涉及到錢的場景）都是通過 `BigDecimal` 來做的。

《阿里巴巴 Java 開發手冊》中提到：**浮點數之間的等值判斷，基本數據類型不能用 == 來比較，包裝數據類型不能用 equals 來判斷。**

![](https://oss.javaguide.cn/javaguide/image-20211213101646884.png)

具體原因我們在上面已經詳細介紹了，這裏就不多提了。

想要解決浮點數運算精度丟失這個問題，可以直接使用 `BigDecimal` 來定義小數的值，然後再進行小數的運算操作即可。

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("0.9");
BigDecimal c = new BigDecimal("0.8");

BigDecimal x = a.subtract(b);
BigDecimal y = b.subtract(c);

System.out.println(x.compareTo(y));// 0
```

## BigDecimal 常見方法

### 創建

我們在使用 `BigDecimal` 時，爲了防止精度丟失，推薦使用它的`BigDecimal(String val)`構造方法或者 `BigDecimal.valueOf(double val)` 靜態方法來創建對象。

《阿里巴巴 Java 開發手冊》對這部分內容也有提到，如下圖所示。

![](https://oss.javaguide.cn/javaguide/image-20211213102222601.png)

### 加減乘除

`add` 方法用於將兩個 `BigDecimal` 對象相加，`subtract` 方法用於將兩個 `BigDecimal` 對象相減。`multiply` 方法用於將兩個 `BigDecimal` 對象相乘，`divide` 方法用於將兩個 `BigDecimal` 對象相除。

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("0.9");
System.out.println(a.add(b));// 1.9
System.out.println(a.subtract(b));// 0.1
System.out.println(a.multiply(b));// 0.90
System.out.println(a.divide(b));// 無法除盡，拋出 ArithmeticException 異常
System.out.println(a.divide(b, 2, RoundingMode.HALF_UP));// 1.11
```

這裏需要注意的是，在我們使用 `divide` 方法的時候儘量使用 3 個參數版本，並且`RoundingMode` 不要選擇 `UNNECESSARY`，否則很可能會遇到 `ArithmeticException`（無法除盡出現無限循環小數的時候），其中 `scale` 表示要保留幾位小數，`roundingMode` 代表保留規則。

```java
public BigDecimal divide(BigDecimal divisor, int scale, RoundingMode roundingMode) {
    return divide(divisor, scale, roundingMode.oldMode);
}
```

保留規則非常多，這裏列舉幾種:

```java
public enum RoundingMode {
   // 2.4 -> 3 , 1.6 -> 2
   // -1.6 -> -2 , -2.4 -> -3
   UP(BigDecimal.ROUND_UP),
   // 2.4 -> 2 , 1.6 -> 1
   // -1.6 -> -1 , -2.4 -> -2
   DOWN(BigDecimal.ROUND_DOWN),
   // 2.4 -> 3 , 1.6 -> 2
   // -1.6 -> -1 , -2.4 -> -2
   CEILING(BigDecimal.ROUND_CEILING),
   // 2.5 -> 2 , 1.6 -> 1
   // -1.6 -> -2 , -2.5 -> -3
   FLOOR(BigDecimal.ROUND_FLOOR),
   // 2.4 -> 2 , 1.6 -> 2
   // -1.6 -> -2 , -2.4 -> -2
   HALF_UP(BigDecimal.ROUND_HALF_UP),
   //......
}
```

### 大小比較

`a.compareTo(b)` : 返回 -1 表示 `a` 小於 `b`，0 表示 `a` 等於 `b` ， 1 表示 `a` 大於 `b`。

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("0.9");
System.out.println(a.compareTo(b));// 1
```

### 保留幾位小數

通過 `setScale`方法設置保留幾位小數以及保留規則。保留規則有挺多種，不需要記，IDEA 會提示。

```java
BigDecimal m = new BigDecimal("1.255433");
BigDecimal n = m.setScale(3,RoundingMode.HALF_DOWN);
System.out.println(n);// 1.255
```

## BigDecimal 等值比較問題

《阿里巴巴 Java 開發手冊》中提到：

![](https://oss.javaguide.cn/github/javaguide/java/basis/image-20220714161315993.png)

`BigDecimal` 使用 `equals()` 方法進行等值比較出現問題的代碼示例：

```java
BigDecimal a = new BigDecimal("1");
BigDecimal b = new BigDecimal("1.0");
System.out.println(a.equals(b));//false
```

這是因爲 `equals()` 方法不僅僅會比較值的大小（value）還會比較精度（scale），而 `compareTo()` 方法比較的時候會忽略精度。

1.0 的 scale 是 1，1 的 scale 是 0，因此 `a.equals(b)` 的結果是 false。

![](https://oss.javaguide.cn/github/javaguide/java/basis/image-20220714164706390.png)

`compareTo()` 方法可以比較兩個 `BigDecimal` 的值，如果相等就返回 0，如果第 1 個數比第 2 個數大則返回 1，反之返回-1。

```java
BigDecimal a = new BigDecimal("1");
BigDecimal b = new BigDecimal("1.0");
System.out.println(a.compareTo(b));//0
```

## BigDecimal 工具類分享

網上有一個使用人數比較多的 `BigDecimal` 工具類，提供了多個靜態方法來簡化 `BigDecimal` 的操作。

我對其進行了簡單改進，分享一下源碼：

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

/**
 * 簡化BigDecimal計算的小工具類
 */
public class BigDecimalUtil {

    /**
     * 默認除法運算精度
     */
    private static final int DEF_DIV_SCALE = 10;

    private BigDecimalUtil() {
    }

    /**
     * 提供精確的加法運算。
     *
     * @param v1 被加數
     * @param v2 加數
     * @return 兩個參數的和
     */
    public static double add(double v1, double v2) {
        BigDecimal b1 = BigDecimal.valueOf(v1);
        BigDecimal b2 = BigDecimal.valueOf(v2);
        return b1.add(b2).doubleValue();
    }

    /**
     * 提供精確的減法運算。
     *
     * @param v1 被減數
     * @param v2 減數
     * @return 兩個參數的差
     */
    public static double subtract(double v1, double v2) {
        BigDecimal b1 = BigDecimal.valueOf(v1);
        BigDecimal b2 = BigDecimal.valueOf(v2);
        return b1.subtract(b2).doubleValue();
    }

    /**
     * 提供精確的乘法運算。
     *
     * @param v1 被乘數
     * @param v2 乘數
     * @return 兩個參數的積
     */
    public static double multiply(double v1, double v2) {
        BigDecimal b1 = BigDecimal.valueOf(v1);
        BigDecimal b2 = BigDecimal.valueOf(v2);
        return b1.multiply(b2).doubleValue();
    }

    /**
     * 提供（相對）精確的除法運算，當發生除不盡的情況時，精確到
     * 小數點以後10位，以後的數字四捨六入五成雙。
     *
     * @param v1 被除數
     * @param v2 除數
     * @return 兩個參數的商
     */
    public static double divide(double v1, double v2) {
        return divide(v1, v2, DEF_DIV_SCALE);
    }

    /**
     * 提供（相對）精確的除法運算。當發生除不盡的情況時，由scale參數指
     * 定精度，以後的數字四捨六入五成雙。
     *
     * @param v1    被除數
     * @param v2    除數
     * @param scale 表示表示需要精確到小數點以後幾位。
     * @return 兩個參數的商
     */
    public static double divide(double v1, double v2, int scale) {
        if (scale < 0) {
            throw new IllegalArgumentException(
                    "The scale must be a positive integer or zero");
        }
        BigDecimal b1 = BigDecimal.valueOf(v1);
        BigDecimal b2 = BigDecimal.valueOf(v2);
        return b1.divide(b2, scale, RoundingMode.HALF_EVEN).doubleValue();
    }

    /**
     * 提供精確的小數位四捨六入五成雙處理。
     *
     * @param v     需要四捨六入五成雙的數字
     * @param scale 小數點後保留幾位
     * @return 四捨六入五成雙後的結果
     */
    public static double round(double v, int scale) {
        if (scale < 0) {
            throw new IllegalArgumentException(
                    "The scale must be a positive integer or zero");
        }
        BigDecimal b = BigDecimal.valueOf(v);
        BigDecimal one = new BigDecimal("1");
        return b.divide(one, scale, RoundingMode.HALF_UP).doubleValue();
    }

    /**
     * 提供精確的類型轉換(Float)
     *
     * @param v 需要被轉換的數字
     * @return 返回轉換結果
     */
    public static float convertToFloat(double v) {
        BigDecimal b = BigDecimal.valueOf(v);
        return b.floatValue();
    }

    /**
     * 提供精確的類型轉換(Int)不進行四捨六入五成雙
     *
     * @param v 需要被轉換的數字
     * @return 返回轉換結果
     */
    public static int convertsToInt(double v) {
        BigDecimal b = BigDecimal.valueOf(v);
        return b.intValue();
    }

    /**
     * 提供精確的類型轉換(Long)
     *
     * @param v 需要被轉換的數字
     * @return 返回轉換結果
     */
    public static long convertsToLong(double v) {
        BigDecimal b = BigDecimal.valueOf(v);
        return b.longValue();
    }

    /**
     * 返回兩個數中大的一個值
     *
     * @param v1 需要被對比的第一個數
     * @param v2 需要被對比的第二個數
     * @return 返回兩個數中大的一個值
     */
    public static double returnMax(double v1, double v2) {
        BigDecimal b1 = BigDecimal.valueOf(v1);
        BigDecimal b2 = BigDecimal.valueOf(v2);
        return b1.max(b2).doubleValue();
    }

    /**
     * 返回兩個數中小的一個值
     *
     * @param v1 需要被對比的第一個數
     * @param v2 需要被對比的第二個數
     * @return 返回兩個數中小的一個值
     */
    public static double returnMin(double v1, double v2) {
        BigDecimal b1 = BigDecimal.valueOf(v1);
        BigDecimal b2 = BigDecimal.valueOf(v2);
        return b1.min(b2).doubleValue();
    }

    /**
     * 精確對比兩個數字
     *
     * @param v1 需要被對比的第一個數
     * @param v2 需要被對比的第二個數
     * @return 如果兩個數一樣則返回0，如果第一個數比第二個數大則返回1，反之返回-1
     */
    public static int compareTo(double v1, double v2) {
        BigDecimal b1 = BigDecimal.valueOf(v1);
        BigDecimal b2 = BigDecimal.valueOf(v2);
        return b1.compareTo(b2);
    }

}
```

相關 issue：[建議對保留規則設置爲 RoundingMode.HALF_EVEN,即四捨六入五成雙,#2129](https://github.com/Snailclimb/JavaGuide/issues/2129) 。

![RoundingMode.HALF_EVEN](https://oss.javaguide.cn/github/javaguide/java/basis/RoundingMode.HALF_EVEN.png)

## 總結

浮點數沒有辦法用二進制精確表示，因此存在精度丟失的風險。

不過，Java 提供了`BigDecimal` 來操作浮點數。`BigDecimal` 的實現利用到了 `BigInteger` （用來操作大整數）, 所不同的是 `BigDecimal` 加入了小數位的概念。

<!-- @include: @article-footer.snippet.md -->
