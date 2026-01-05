---
title: Java 序列化詳解
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: 序列化,反序列化,Serializable,transient,serialVersionUID,ObjectInputStream,ObjectOutputStream,協議
  - - meta
    - name: description
      content: 講解 Java 對象的序列化/反序列化機制與關鍵細節，涵蓋 transient、版本號與常見應用場景。
---

## 什麼是序列化和反序列化?

如果我們需要持久化 Java 對象比如將 Java 對象保存在文件中，或者在網絡傳輸 Java 對象，這些場景都需要用到序列化。

簡單來說：

- **序列化**：將數據結構或對象轉換成可以存儲或傳輸的形式，通常是二進制字節流，也可以是 JSON, XML 等文本格式
- **反序列化**：將在序列化過程中所生成的數據轉換爲原始數據結構或者對象的過程

對於 Java 這種面向對象編程語言來說，我們序列化的都是對象（Object）也就是實例化後的類(Class)，但是在 C++這種半面向對象的語言中，struct(結構體)定義的是數據結構類型，而 class 對應的是對象類型。

下面是序列化和反序列化常見應用場景：

- 對象在進行網絡傳輸（比如遠程方法調用 RPC 的時候）之前需要先被序列化，接收到序列化的對象之後需要再進行反序列化；
- 將對象存儲到文件之前需要進行序列化，將對象從文件中讀取出來需要進行反序列化；
- 將對象存儲到數據庫（如 Redis）之前需要用到序列化，將對象從緩存數據庫中讀取出來需要反序列化；
- 將對象存儲到內存之前需要進行序列化，從內存中讀取出來之後需要進行反序列化。

維基百科是如是介紹序列化的：

> **序列化**（serialization）在計算機科學的數據處理中，是指將數據結構或對象狀態轉換成可取用格式（例如存成文件，存於緩衝，或經由網絡中發送），以留待後續在相同或另一臺計算機環境中，能恢復原先狀態的過程。依照序列化格式重新獲取字節的結果時，可以利用它來產生與原始對象相同語義的副本。對於許多對象，像是使用大量引用的複雜對象，這種序列化重建的過程並不容易。面向對象中的對象序列化，並不概括之前原始對象所關係的函數。這種過程也稱爲對象編組（marshalling）。從一系列字節提取數據結構的反向操作，是反序列化（也稱爲解編組、deserialization、unmarshalling）。

綜上：**序列化的主要目的是通過網絡傳輸對象或者說是將對象存儲到文件系統、數據庫、內存中。**

![](https://oss.javaguide.cn/github/javaguide/a478c74d-2c48-40ae-9374-87aacf05188c.png)

<p style="text-align:right;font-size:13px;color:gray">https://www.corejavaguru.com/java/serialization/interview-questions-1</p>

**序列化協議對應於 TCP/IP 4 層模型的哪一層？**

我們知道網絡通信的雙方必須要採用和遵守相同的協議。TCP/IP 四層模型是下面這樣的，序列化協議屬於哪一層呢？

1. 應用層
2. 傳輸層
3. 網絡層
4. 網絡接口層

![TCP/IP 四層模型](https://oss.javaguide.cn/github/javaguide/cs-basics/network/tcp-ip-4-model.png)

如上圖所示，OSI 七層協議模型中，表示層做的事情主要就是對應用層的用戶數據進行處理轉換爲二進制流。反過來的話，就是將二進制流轉換成應用層的用戶數據。這不就對應的是序列化和反序列化麼？

因爲，OSI 七層協議模型中的應用層、表示層和會話層對應的都是 TCP/IP 四層模型中的應用層，所以序列化協議屬於 TCP/IP 協議應用層的一部分。

## 常見序列化協議有哪些？

JDK 自帶的序列化方式一般不會用 ，因爲序列化效率低並且存在安全問題。比較常用的序列化協議有 Hessian、Kryo、Protobuf、ProtoStuff，這些都是基於二進制的序列化協議。

像 JSON 和 XML 這種屬於文本類序列化方式。雖然可讀性比較好，但是性能較差，一般不會選擇。

### JDK 自帶的序列化方式

JDK 自帶的序列化，只需實現 `java.io.Serializable`接口即可。

```java
@AllArgsConstructor
@NoArgsConstructor
@Getter
@Builder
@ToString
public class RpcRequest implements Serializable {
    private static final long serialVersionUID = 1905122041950251207L;
    private String requestId;
    private String interfaceName;
    private String methodName;
    private Object[] parameters;
    private Class<?>[] paramTypes;
    private RpcMessageTypeEnum rpcMessageTypeEnum;
}
```

**serialVersionUID 有什麼作用？**

序列化號 `serialVersionUID` 屬於版本控制的作用。反序列化時，會檢查 `serialVersionUID` 是否和當前類的 `serialVersionUID` 一致。如果 `serialVersionUID` 不一致則會拋出 `InvalidClassException` 異常。強烈推薦每個序列化類都手動指定其 `serialVersionUID`，如果不手動指定，那麼編譯器會動態生成默認的 `serialVersionUID`。

**serialVersionUID 不是被 static 變量修飾了嗎？爲什麼還會被“序列化”？**

~~`static` 修飾的變量是靜態變量，位於方法區，本身是不會被序列化的。 `static` 變量是屬於類的而不是對象。你反序列之後，`static` 變量的值就像是默認賦予給了對象一樣，看着就像是 `static` 變量被序列化，實際只是假象罷了。~~

**🐛 修正（參見：[issue#2174](https://github.com/Snailclimb/JavaGuide/issues/2174)）**：

通常情況下，`static` 變量是屬於類的，不屬於任何單個對象實例，所以它們本身不會被包含在對象序列化的數據流裏。序列化保存的是對象的狀態（也就是實例變量的值）。然而，`serialVersionUID` 是一個特例，`serialVersionUID` 的序列化做了特殊處理。關鍵在於，`serialVersionUID` 不是作爲對象狀態的一部分被序列化的，而是被序列化機制本身用作一個特殊的“指紋”或“版本號”。

當一個對象被序列化時，`serialVersionUID` 會被寫入到序列化的二進制流中（像是在保存一個版本號，而不是保存 `static` 變量本身的狀態）；在反序列化時，也會解析它並做一致性判斷，以此來驗證序列化對象的版本一致性。如果兩者不匹配，反序列化過程將拋出 `InvalidClassException`，因爲這通常意味着序列化的類的定義已經發生了更改，可能不再兼容。

官方說明如下：

> A serializable class can declare its own serialVersionUID explicitly by declaring a field named `"serialVersionUID"` that must be `static`, `final`, and of type `long`;
>
> 如果想顯式指定 `serialVersionUID` ，則需要在類中使用 `static` 和 `final` 關鍵字來修飾一個 `long` 類型的變量，變量名字必須爲 `"serialVersionUID"` 。

也就是說，`serialVersionUID` 本身（作爲 static 變量）確實不作爲對象狀態被序列化。但是，它的值被 Java 序列化機制特殊處理了——作爲一個版本標識符被讀取並寫入序列化流中，用於在反序列化時進行版本兼容性檢查。

**如果有些字段不想進行序列化怎麼辦？**

對於不想進行序列化的變量，可以使用 `transient` 關鍵字修飾。

`transient` 關鍵字的作用是：阻止實例中那些用此關鍵字修飾的變量序列化；當對象被反序列化時，被 `transient` 修飾的變量值不會被持久化和恢復。

關於 `transient` 還有幾點注意：

- `transient` 只能修飾變量，不能修飾類和方法。
- `transient` 修飾的變量，在反序列化後變量值將會被置成類型的默認值。例如，如果是修飾 `int` 類型，那麼反序列後結果就是 `0`。
- `static` 變量因爲不屬於任何對象(Object)，所以無論有沒有 `transient` 關鍵字修飾，均不會被序列化。

**爲什麼不推薦使用 JDK 自帶的序列化？**

我們很少或者說幾乎不會直接使用 JDK 自帶的序列化方式，主要原因有下面這些原因：

- **不支持跨語言調用** : 如果調用的是其他語言開發的服務的時候就不支持了。
- **性能差**：相比於其他序列化框架性能更低，主要原因是序列化之後的字節數組體積較大，導致傳輸成本加大。
- **存在安全問題**：序列化和反序列化本身並不存在問題。但當輸入的反序列化的數據可被用戶控制，那麼攻擊者即可通過構造惡意輸入，讓反序列化產生非預期的對象，在此過程中執行構造的任意代碼。相關閱讀：[應用安全:JAVA 反序列化漏洞之殤 - Cryin](https://cryin.github.io/blog/secure-development-java-deserialization-vulnerability/)、[Java 反序列化安全漏洞怎麼回事? - Monica](https://www.zhihu.com/question/37562657/answer/1916596031)。

### Kryo

Kryo 是一個高性能的序列化/反序列化工具，由於其變長存儲特性並使用了字節碼生成機制，擁有較高的運行速度和較小的字節碼體積。

另外，Kryo 已經是一種非常成熟的序列化實現了，已經在 Twitter、Groupon、Yahoo 以及多個著名開源項目（如 Hive、Storm）中廣泛的使用。

[guide-rpc-framework](https://github.com/Snailclimb/guide-rpc-framework) 就是使用的 kryo 進行序列化，序列化和反序列化相關的代碼如下：

```java
/**
 * Kryo serialization class, Kryo serialization efficiency is very high, but only compatible with Java language
 *
 * @author shuang.kou
 * @createTime 2020年05月13日 19:29:00
 */
@Slf4j
public class KryoSerializer implements Serializer {

    /**
     * Because Kryo is not thread safe. So, use ThreadLocal to store Kryo objects
     */
    private final ThreadLocal<Kryo> kryoThreadLocal = ThreadLocal.withInitial(() -> {
        Kryo kryo = new Kryo();
        kryo.register(RpcResponse.class);
        kryo.register(RpcRequest.class);
        return kryo;
    });

    @Override
    public byte[] serialize(Object obj) {
        try (ByteArrayOutputStream byteArrayOutputStream = new ByteArrayOutputStream();
             Output output = new Output(byteArrayOutputStream)) {
            Kryo kryo = kryoThreadLocal.get();
            // Object->byte:將對象序列化爲byte數組
            kryo.writeObject(output, obj);
            kryoThreadLocal.remove();
            return output.toBytes();
        } catch (Exception e) {
            throw new SerializeException("Serialization failed");
        }
    }

    @Override
    public <T> T deserialize(byte[] bytes, Class<T> clazz) {
        try (ByteArrayInputStream byteArrayInputStream = new ByteArrayInputStream(bytes);
             Input input = new Input(byteArrayInputStream)) {
            Kryo kryo = kryoThreadLocal.get();
            // byte->Object:從byte數組中反序列化出對象
            Object o = kryo.readObject(input, clazz);
            kryoThreadLocal.remove();
            return clazz.cast(o);
        } catch (Exception e) {
            throw new SerializeException("Deserialization failed");
        }
    }

}
```

GitHub 地址：[https://github.com/EsotericSoftware/kryo](https://github.com/EsotericSoftware/kryo) 。

### Protobuf

Protobuf 出自於 Google，性能還比較優秀，也支持多種語言，同時還是跨平臺的。就是在使用中過於繁瑣，因爲你需要自己定義 IDL 文件和生成對應的序列化代碼。這樣雖然不靈活，但是，另一方面導致 protobuf 沒有序列化漏洞的風險。

> Protobuf 包含序列化格式的定義、各種語言的庫以及一個 IDL 編譯器。正常情況下你需要定義 proto 文件，然後使用 IDL 編譯器編譯成你需要的語言

一個簡單的 proto 文件如下：

```protobuf
// protobuf的版本
syntax = "proto3";
// SearchRequest會被編譯成不同的編程語言的相應對象，比如Java中的class、Go中的struct
message Person {
  //string類型字段
  string name = 1;
  // int 類型字段
  int32 age = 2;
}
```

GitHub 地址：[https://github.com/protocolbuffers/protobuf](https://github.com/protocolbuffers/protobuf)。

### ProtoStuff

由於 Protobuf 的易用性較差，它的哥哥 Protostuff 誕生了。

protostuff 基於 Google protobuf，但是提供了更多的功能和更簡易的用法。雖然更加易用，但是不代表 ProtoStuff 性能更差。

GitHub 地址：[https://github.com/protostuff/protostuff](https://github.com/protostuff/protostuff)。

### Hessian

Hessian 是一個輕量級的，自定義描述的二進制 RPC 協議。Hessian 是一個比較老的序列化實現了，並且同樣也是跨語言的。

![](https://oss.javaguide.cn/github/javaguide/8613ec4c-bde5-47bf-897e-99e0f90b9fa3.png)

Dubbo2.x 默認啓用的序列化方式是 Hessian2 ,但是，Dubbo 對 Hessian2 進行了修改，不過大體結構還是差不多。

### 總結

Kryo 是專門針對 Java 語言序列化方式並且性能非常好，如果你的應用是專門針對 Java 語言的話可以考慮使用，並且 Dubbo 官網的一篇文章中提到說推薦使用 Kryo 作爲生產環境的序列化方式。(文章地址：<https://cn.dubbo.apache.org/zh-cn/docsv2.7/user/serialization/>）。

![](https://oss.javaguide.cn/github/javaguide/java/569e541a-22b2-4846-aa07-0ad479f07440-20230814090158124.png)

像 Protobuf、 ProtoStuff、hessian 這類都是跨語言的序列化方式，如果有跨語言需求的話可以考慮使用。

除了我上面介紹到的序列化方式的話，還有像 Thrift，Avro 這些。

<!-- @include: @article-footer.snippet.md -->
