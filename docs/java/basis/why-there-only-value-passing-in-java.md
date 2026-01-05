---
title: Java 值傳遞詳解
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: 值傳遞,引用傳遞,參數傳遞,對象引用,示例解析,方法調用
  - - meta
    - name: description
      content: 通過示例解釋 Java 參數傳遞模型，澄清值傳遞與引用傳遞的常見誤區。
---

開始之前，我們先來搞懂下面這兩個概念：

- 形參&實參
- 值傳遞&引用傳遞

## 形參&實參

方法的定義可能會用到 **參數**（有參的方法），參數在程序語言中分爲：

- **實參（實際參數，Arguments）**：用於傳遞給函數/方法的參數，必須有確定的值。
- **形參（形式參數，Parameters）**：用於定義函數/方法，接收實參，不需要有確定的值。

```java
String hello = "Hello!";
// hello 爲實參
sayHello(hello);
// str 爲形參
void sayHello(String str) {
    System.out.println(str);
}
```

## 值傳遞&引用傳遞

程序設計語言將實參傳遞給方法（或函數）的方式分爲兩種：

- **值傳遞**：方法接收的是實參值的拷貝，會創建副本。
- **引用傳遞**：方法接收的直接是實參的地址，而不是實參內的值，這就是指針，此時形參就是實參，對形參的任何修改都會反應到實參，包括重新賦值。

很多程序設計語言（比如 C++、 Pascal）提供了兩種參數傳遞的方式，不過，在 Java 中只有值傳遞。

## 爲什麼 Java 只有值傳遞？

**爲什麼說 Java 只有值傳遞呢？** 不需要太多廢話，我通過 3 個例子來給大家證明。

### 案例 1：傳遞基本類型參數

代碼：

```java
public static void main(String[] args) {
    int num1 = 10;
    int num2 = 20;
    swap(num1, num2);
    System.out.println("num1 = " + num1);
    System.out.println("num2 = " + num2);
}

public static void swap(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
    System.out.println("a = " + a);
    System.out.println("b = " + b);
}
```

輸出：

```plain
a = 20
b = 10
num1 = 10
num2 = 20
```

解析：

在 `swap()` 方法中，`a`、`b` 的值進行交換，並不會影響到 `num1`、`num2`。因爲，`a`、`b` 的值，只是從 `num1`、`num2` 的複製過來的。也就是說，a、b 相當於 `num1`、`num2` 的副本，副本的內容無論怎麼修改，都不會影響到原件本身。

![](https://oss.javaguide.cn/github/javaguide/java/basis/java-value-passing-01.png)

通過上面例子，我們已經知道了一個方法不能修改一個基本數據類型的參數，而對象引用作爲參數就不一樣，請看案例 2。

### 案例 2：傳遞引用類型參數 1

代碼：

```java
  public static void main(String[] args) {
      int[] arr = { 1, 2, 3, 4, 5 };
      System.out.println(arr[0]);
      change(arr);
      System.out.println(arr[0]);
  }

  public static void change(int[] array) {
      // 將數組的第一個元素變爲0
      array[0] = 0;
  }
```

輸出：

```plain
1
0
```

解析：

![](https://oss.javaguide.cn/github/javaguide/java/basis/java-value-passing-02.png)

看了這個案例很多人肯定覺得 Java 對引用類型的參數採用的是引用傳遞。

實際上，並不是的，這裏傳遞的還是值，不過，這個值是實參的地址罷了！

也就是說 `change` 方法的參數拷貝的是 `arr` （實參）的地址，因此，它和 `arr` 指向的是同一個數組對象。這也就說明了爲什麼方法內部對形參的修改會影響到實參。

爲了更強有力地反駁 Java 對引用類型的參數採用的不是引用傳遞，我們再來看下面這個案例！

### 案例 3：傳遞引用類型參數 2

```java
public class Person {
    private String name;
   // 省略構造函數、Getter&Setter方法
}

public static void main(String[] args) {
    Person xiaoZhang = new Person("小張");
    Person xiaoLi = new Person("小李");
    swap(xiaoZhang, xiaoLi);
    System.out.println("xiaoZhang:" + xiaoZhang.getName());
    System.out.println("xiaoLi:" + xiaoLi.getName());
}

public static void swap(Person person1, Person person2) {
    Person temp = person1;
    person1 = person2;
    person2 = temp;
    System.out.println("person1:" + person1.getName());
    System.out.println("person2:" + person2.getName());
}
```

輸出:

```plain
person1:小李
person2:小張
xiaoZhang:小張
xiaoLi:小李
```

解析：

怎麼回事？？？兩個引用類型的形參互換並沒有影響實參啊！

`swap` 方法的參數 `person1` 和 `person2` 只是拷貝的實參 `xiaoZhang` 和 `xiaoLi` 的地址。因此， `person1` 和 `person2` 的互換隻是拷貝的兩個地址的互換罷了，並不會影響到實參 `xiaoZhang` 和 `xiaoLi` 。

![](https://oss.javaguide.cn/github/javaguide/java/basis/java-value-passing-03.png)

## 引用傳遞是怎麼樣的？

看到這裏，相信你已經知道了 Java 中只有值傳遞，是沒有引用傳遞的。
但是，引用傳遞到底長什麼樣呢？下面以 `C++` 的代碼爲例，讓你看一下引用傳遞的廬山真面目。

```C++
#include <iostream>

void incr(int& num)
{
    std::cout << "incr before: " << num << "\n";
    num++;
    std::cout << "incr after: " << num << "\n";
}

int main()
{
    int age = 10;
    std::cout << "invoke before: " << age << "\n";
    incr(age);
    std::cout << "invoke after: " << age << "\n";
}
```

輸出結果：

```plain
invoke before: 10
incr before: 10
incr after: 11
invoke after: 11
```

分析：可以看到，在 `incr` 函數中對形參的修改，可以影響到實參的值。要注意：這裏的 `incr` 形參的數據類型用的是 `int&` 才爲引用傳遞，如果是用 `int` 的話還是值傳遞哦！

## 爲什麼 Java 不引入引用傳遞呢？

引用傳遞看似很好，能在方法內就直接把實參的值修改了，但是，爲什麼 Java 不引入引用傳遞呢？

**注意：以下爲個人觀點看法，並非來自於 Java 官方：**

1. 出於安全考慮，方法內部對值進行的操作，對於調用者都是未知的（把方法定義爲接口，調用方不關心具體實現）。你也想象一下，如果拿着銀行卡去取錢，取的是 100，扣的是 200，是不是很可怕。
2. Java 之父 James Gosling 在設計之初就看到了 C、C++ 的許多弊端，所以纔想着去設計一門新的語言 Java。在他設計 Java 的時候就遵循了簡單易用的原則，摒棄了許多開發者一不留意就會造成問題的“特性”，語言本身的東西少了，開發者要學習的東西也少了。

## 總結

Java 中將實參傳遞給方法（或函數）的方式是 **值傳遞**：

- 如果參數是基本類型的話，很簡單，傳遞的就是基本類型的字面量值的拷貝，會創建副本。
- 如果參數是引用類型，傳遞的就是實參所引用的對象在堆中地址值的拷貝，同樣也會創建副本。

## 參考

- 《Java 核心技術卷 Ⅰ》基礎知識第十版第四章 4.5 小節
- [Java 到底是值傳遞還是引用傳遞？ - Hollis 的回答 - 知乎](https://www.zhihu.com/question/31203609/answer/576030121)
- [Oracle Java Tutorials - Passing Information to a Method or a Constructor](https://docs.oracle.com/javase/tutorial/java/javaOO/arguments.html)
- [Interview with James Gosling, Father of Java](https://mappingthejourney.com/single-post/2017/06/29/episode-3-interview-with-james-gosling-father-of-java/)

<!-- @include: @article-footer.snippet.md -->
