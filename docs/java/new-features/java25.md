---
title: Java 25 新特性概覽
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 25,JDK25,LTS,作用域值,緊湊對象頭,分代 Shenandoah,模塊導入,結構化併發
  - - meta
    - name: description
      content: 概覽 JDK 25 的關鍵新特性與預覽改動，關注併發、GC 與語言/平臺增強。
---

JDK 25 於 2025 年 9 月 16 日 發佈，這是一個非常重要的版本，里程碑式。

JDK 25 是 LTS（長期支持版），至此爲止，目前有 JDK8、JDK11、JDK17、JDK21 和 JDK 25 這四個長期支持版了。

JDK 21 共有 18 個新特性，這篇文章會挑選其中較爲重要的一些新特性進行詳細介紹：

- [JEP 506: Scoped Values (作用域值)](https://openjdk.org/projects/jdk/25/)
- [JEP 512: Compact Source Files and Instance Main Methods (緊湊源文件與實例主方法)](https://openjdk.org/jeps/512)
- [JEP 519: Compact Object Headers (緊湊對象頭)](https://openjdk.org/jeps/519)
- [JEP 521: Generational Shenandoah (分代 Shenandoah GC)](https://openjdk.org/jeps/521)
- [JEP 507: Primitive Types in Patterns, instanceof, and switch (模式匹配支持基本類型, 第三次預覽)](https://openjdk.org/jeps/507)
- [JEP 505: Structured Concurrency (結構化併發, 第五次預覽)](https://openjdk.org/jeps/505)
- [JEP 511: Module Import Declarations (模塊導入聲明)](https://openjdk.org/jeps/511)
- [JEP 513: Flexible Constructor Bodies (靈活的構造函數體)](https://openjdk.org/jeps/513)
- [JEP 508: Vector API (向量 API, 第十次孵化)](https://openjdk.org/jeps/508)

下圖是從 JDK 8 到 JDK 24 每個版本的更新帶來的新特性數量和更新時間：

![](https://oss.javaguide.cn/github/javaguide/java/new-features/jdk8~jdk24.png)

## JEP 506: 作用域值

作用域值（Scoped Values）可以在線程內和線程間共享不可變的數據，優於線程局部變量 `ThreadLocal` ，尤其是在使用大量虛擬線程時。

```java
final static ScopedValue<...> V = new ScopedValue<>();

// In some method
ScopedValue.where(V, <value>)
           .run(() -> { ... V.get() ... call methods ... });
```
