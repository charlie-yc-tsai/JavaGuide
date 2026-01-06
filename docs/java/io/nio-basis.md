---
title: Java NIO 核心知識總結
category: Java
tag:
  - Java IO
  - Java基礎
head:
  - - meta
    - name: keywords
      content: NIO,Channel,Buffer,Selector,非阻塞IO,零拷貝,文件與網絡
  - - meta
    - name: description
      content: 介紹 Java NIO 的核心組件與使用方式，理解 Channel/Buffer/Selector 的協作與性能優勢。
---

在學習 NIO 之前，需要先了解一下計算機 I/O 模型的基礎理論知識。還不瞭解的話，可以參考我寫的這篇文章：[Java IO 模型詳解](https://javaguide.cn/java/io/io-model.html)。

## NIO 簡介

在傳統的 Java I/O 模型（BIO）中，I/O 操作是以阻塞的方式進行的。也就是說，當一個線程執行一個 I/O 操作時，它會被阻塞直到操作完成。這種阻塞模型在處理多個併發連接時可能會導致性能瓶頸，因爲需要爲每個連接創建一個線程，而線程的創建和切換都是有開銷的。

爲了解決這個問題，在 Java1.4 版本引入了一種新的 I/O 模型 — **NIO** （New IO，也稱爲 Non-blocking IO） 。NIO 彌補了同步阻塞 I/O 的不足，它在標準 Java 代碼中提供了非阻塞、面向緩衝、基於通道的 I/O，可以使用少量的線程來處理多個連接，大大提高了 I/O 效率和併發。

下圖是 BIO、NIO 和 AIO 處理客戶端請求的簡單對比圖（關於 AIO 的介紹，可以看我寫的這篇文章：[Java IO 模型詳解](https://javaguide.cn/java/io/io-model.html)，不是重點，瞭解即可）。

![BIO、NIO 和 AIO 對比](https://oss.javaguide.cn/github/javaguide/java/nio/bio-aio-nio.png)

⚠️需要注意：使用 NIO 並不一定意味着高性能，它的性能優勢主要體現在高併發和高延遲的網絡環境下。當連接數較少、併發程度較低或者網絡傳輸速度較快時，NIO 的性能並不一定優於傳統的 BIO 。

## NIO 核心組件

NIO 主要包括以下三個核心組件：

- **Buffer（緩衝區）**：NIO 讀寫數據都是通過緩衝區進行操作的。讀操作的時候將 Channel 中的數據填充到 Buffer 中，而寫操作時將 Buffer 中的數據寫入到 Channel 中。
- **Channel（通道）**：Channel 是一個雙向的、可讀可寫的數據傳輸通道，NIO 通過 Channel 來實現數據的輸入輸出。通道是一個抽象的概念，它可以代表文件、套接字或者其他數據源之間的連接。
- **Selector（選擇器）**：允許一個線程處理多個 Channel，基於事件驅動的 I/O 多路複用模型。所有的 Channel 都可以註冊到 Selector 上，由 Selector 來分配線程來處理事件。

三者的關係如下圖所示（暫時不理解沒關係，後文會詳細介紹）：

![Buffer、Channel和Selector三者之間的關係](https://oss.javaguide.cn/github/javaguide/java/nio/channel-buffer-selector.png)

下面詳細介紹一下這三個組件。

### Buffer（緩衝區）

在傳統的 BIO 中，數據的讀寫是面向流的， 分爲字節流和字符流。

在 Java 1.4 的 NIO 庫中，所有數據都是用緩衝區處理的，這是新庫和之前的 BIO 的一個重要區別，有點類似於 BIO 中的緩衝流。NIO 在讀取數據時，它是直接讀到緩衝區中的。在寫入數據時，寫入到緩衝區中。 使用 NIO 在讀寫數據時，都是通過緩衝區進行操作。

`Buffer` 的子類如下圖所示。其中，最常用的是 `ByteBuffer`，它可以用來存儲和操作字節數據。

![Buffer 的子類](https://oss.javaguide.cn/github/javaguide/java/nio/buffer-subclasses.png)

你可以將 Buffer 理解爲一個數組，`IntBuffer`、`FloatBuffer`、`CharBuffer` 等分別對應 `int[]`、`float[]`、`char[]` 等。

爲了更清晰地認識緩衝區，我們來簡單看看`Buffer` 類中定義的四個成員變量：

```java
public abstract class Buffer {
    // Invariants: mark <= position <= limit <= capacity
    private int mark = -1;
    private int position = 0;
    private int limit;
    private int capacity;
}
```

這四個成員變量的具體含義如下：

1. 容量（`capacity`）：`Buffer`可以存儲的最大數據量，`Buffer`創建時設置且不可改變；
2. 界限（`limit`）：`Buffer` 中可以讀/寫數據的邊界。寫模式下，`limit` 代表最多能寫入的數據，一般等於 `capacity`（可以通過`limit(int newLimit)`方法設置）；讀模式下，`limit` 等於 Buffer 中實際寫入的數據大小。
3. 位置（`position`）：下一個可以被讀寫的數據的位置（索引）。從寫操作模式到讀操作模式切換的時候（flip），`position` 都會歸零，這樣就可以從頭開始讀寫了。
4. 標記（`mark`）：`Buffer`允許將位置直接定位到該標記處，這是一個可選屬性；

並且，上述變量滿足如下的關係：**0 <= mark <= position <= limit <= capacity** 。

另外，Buffer 有讀模式和寫模式這兩種模式，分別用於從 Buffer 中讀取數據或者向 Buffer 中寫入數據。Buffer 被創建之後默認是寫模式，調用 `flip()` 可以切換到讀模式。如果要再次切換回寫模式，可以調用 `clear()` 或者 `compact()` 方法。

![position 、limit 和 capacity 之前的關係](https://oss.javaguide.cn/github/javaguide/java/nio/JavaNIOBuffer.png)

![position 、limit 和 capacity 之前的關係](https://oss.javaguide.cn/github/javaguide/java/nio/NIOBufferClassAttributes.png)

`Buffer` 對象不能通過 `new` 調用構造方法創建對象 ，只能通過靜態方法實例化 `Buffer`。

這裏以 `ByteBuffer`爲例進行介紹：

```java
// 分配堆內存
public static ByteBuffer allocate(int capacity);
// 分配直接內存
public static ByteBuffer allocateDirect(int capacity);
```

Buffer 最核心的兩個方法：

1. `get` : 讀取緩衝區的數據
2. `put` ：向緩衝區寫入數據

除上述兩個方法之外，其他的重要方法：

- `flip` ：將緩衝區從寫模式切換到讀模式，它會將 `limit` 的值設置爲當前 `position` 的值，將 `position` 的值設置爲 0。
- `clear`: 清空緩衝區，將緩衝區從讀模式切換到寫模式，並將 `position` 的值設置爲 0，將 `limit` 的值設置爲 `capacity` 的值。
- ……

Buffer 中數據變化的過程：

```java
import java.nio.*;

public class CharBufferDemo {
    public static void main(String[] args) {
        // 分配一個容量爲8的CharBuffer
        CharBuffer buffer = CharBuffer.allocate(8);
        System.out.println("初始狀態：");
        printState(buffer);

        // 向buffer寫入3個字符
        buffer.put('a').put('b').put('c');
        System.out.println("寫入3個字符後的狀態：");
        printState(buffer);

        // 調用flip()方法，準備讀取buffer中的數據，將 position 置 0,limit 的置 3
        buffer.flip();
        System.out.println("調用flip()方法後的狀態：");
        printState(buffer);

        // 讀取字符
        while (buffer.hasRemaining()) {
            System.out.print(buffer.get());
        }

        // 調用clear()方法，清空緩衝區，將 position 的值置爲 0，將 limit 的值置爲 capacity 的值
        buffer.clear();
        System.out.println("調用clear()方法後的狀態：");
        printState(buffer);

    }

    // 打印buffer的capacity、limit、position、mark的位置
    private static void printState(CharBuffer buffer) {
        System.out.print("capacity: " + buffer.capacity());
        System.out.print(", limit: " + buffer.limit());
        System.out.print(", position: " + buffer.position());
        System.out.print(", mark 開始讀取的字符: " + buffer.mark());
        System.out.println("\n");
    }
}
```

輸出:

```bash
初始狀態：
capacity: 8, limit: 8, position: 0

寫入3個字符後的狀態：
capacity: 8, limit: 8, position: 3

準備讀取buffer中的數據！

調用flip()方法後的狀態：
capacity: 8, limit: 3, position: 0

讀取到的數據：abc

調用clear()方法後的狀態：
capacity: 8, limit: 8, position: 0
```

爲了幫助理解，我繪製了一張圖片展示 `capacity`、`limit`和`position`每一階段的變化。

![capacity、limit和position每一階段的變化](https://oss.javaguide.cn/github/javaguide/java/nio/NIOBufferClassAttributesDataChanges.png)

### Channel（通道）

Channel 是一個通道，它建立了與數據源（如文件、網絡套接字等）之間的連接。我們可以利用它來讀取和寫入數據，就像打開了一條自來水管，讓數據在 Channel 中自由流動。

BIO 中的流是單向的，分爲各種 `InputStream`（輸入流）和 `OutputStream`（輸出流），數據只是在一個方向上傳輸。通道與流的不同之處在於通道是雙向的，它可以用於讀、寫或者同時用於讀寫。

Channel 與前面介紹的 Buffer 打交道，讀操作的時候將 Channel 中的數據填充到 Buffer 中，而寫操作時將 Buffer 中的數據寫入到 Channel 中。

![Channel 和 Buffer之間的關係](https://oss.javaguide.cn/github/javaguide/java/nio/channel-buffer.png)

另外，因爲 Channel 是全雙工的，所以它可以比流更好地映射底層操作系統的 API。特別是在 UNIX 網絡編程模型中，底層操作系統的通道都是全雙工的，同時支持讀寫操作。

`Channel` 的子類如下圖所示。

![Channel 的子類](https://oss.javaguide.cn/github/javaguide/java/nio/channel-subclasses.png)

其中，最常用的是以下幾種類型的通道：

- `FileChannel`：文件訪問通道；
- `SocketChannel`、`ServerSocketChannel`：TCP 通信通道；
- `DatagramChannel`：UDP 通信通道；

![Channel繼承關係圖](https://oss.javaguide.cn/github/javaguide/java/nio/channel-inheritance-relationship.png)

Channel 最核心的兩個方法：

1. `read` ：讀取數據並寫入到 Buffer 中。
2. `write` ：將 Buffer 中的數據寫入到 Channel 中。

這裏我們以 `FileChannel` 爲例演示一下是讀取文件數據的。

```java
RandomAccessFile reader = new RandomAccessFile("/Users/guide/Documents/test_read.in", "r"))
FileChannel channel = reader.getChannel();
ByteBuffer buffer = ByteBuffer.allocate(1024);
channel.read(buffer);
```

### Selector（選擇器）

Selector（選擇器） 是 NIO 中的一個關鍵組件，它允許一個線程處理多個 Channel。Selector 是基於事件驅動的 I/O 多路複用模型，主要運作原理是：通過 Selector 註冊通道的事件，Selector 會不斷地輪詢註冊在其上的 Channel。當事件發生時，比如：某個 Channel 上面有新的 TCP 連接接入、讀和寫事件，這個 Channel 就處於就緒狀態，會被 Selector 輪詢出來。Selector 會將相關的 Channel 加入到就緒集合中。通過 SelectionKey 可以獲取就緒 Channel 的集合，然後對這些就緒的 Channel 進行相應的 I/O 操作。

![Selector 選擇器工作示意圖](https://oss.javaguide.cn/github/javaguide/java/nio/selector-channel-selectionkey.png)

一個多路複用器 Selector 可以同時輪詢多個 Channel，由於 JDK 使用了 `epoll()` 代替傳統的 `select` 實現，所以它並沒有最大連接句柄 `1024/2048` 的限制。這也就意味着只需要一個線程負責 Selector 的輪詢，就可以接入成千上萬的客戶端。

Selector 可以監聽以下四種事件類型：

1. `SelectionKey.OP_ACCEPT`：表示通道接受連接的事件，這通常用於 `ServerSocketChannel`。
2. `SelectionKey.OP_CONNECT`：表示通道完成連接的事件，這通常用於 `SocketChannel`。
3. `SelectionKey.OP_READ`：表示通道準備好進行讀取的事件，即有數據可讀。
4. `SelectionKey.OP_WRITE`：表示通道準備好進行寫入的事件，即可以寫入數據。

`Selector`是抽象類，可以通過調用此類的 `open()` 靜態方法來創建 Selector 實例。Selector 可以同時監控多個 `SelectableChannel` 的 `IO` 狀況，是非阻塞 `IO` 的核心。

一個 Selector 實例有三個 `SelectionKey` 集合：

1. 所有的 `SelectionKey` 集合：代表了註冊在該 Selector 上的 `Channel`，這個集合可以通過 `keys()` 方法返回。
2. 被選擇的 `SelectionKey` 集合：代表了所有可通過 `select()` 方法獲取的、需要進行 `IO` 處理的 Channel，這個集合可以通過 `selectedKeys()` 返回。
3. 被取消的 `SelectionKey` 集合：代表了所有被取消註冊關係的 `Channel`，在下一次執行 `select()` 方法時，這些 `Channel` 對應的 `SelectionKey` 會被徹底刪除，程序通常無須直接訪問該集合，也沒有暴露訪問的方法。

簡單演示一下如何遍歷被選擇的 `SelectionKey` 集合並進行處理：

```java
Set<SelectionKey> selectedKeys = selector.selectedKeys();
Iterator<SelectionKey> keyIterator = selectedKeys.iterator();
while (keyIterator.hasNext()) {
    SelectionKey key = keyIterator.next();
    if (key != null) {
        if (key.isAcceptable()) {
            // ServerSocketChannel 接收了一個新連接
        } else if (key.isConnectable()) {
            // 表示一個新連接建立
        } else if (key.isReadable()) {
            // Channel 有準備好的數據，可以讀取
        } else if (key.isWritable()) {
            // Channel 有空閒的 Buffer，可以寫入數據
        }
    }
    keyIterator.remove();
}
```

Selector 還提供了一系列和 `select()` 相關的方法：

- `int select()`：監控所有註冊的 `Channel`，當它們中間有需要處理的 `IO` 操作時，該方法返回，並將對應的 `SelectionKey` 加入被選擇的 `SelectionKey` 集合中，該方法返回這些 `Channel` 的數量。
- `int select(long timeout)`：可以設置超時時長的 `select()` 操作。
- `int selectNow()`：執行一個立即返回的 `select()` 操作，相對於無參數的 `select()` 方法而言，該方法不會阻塞線程。
- `Selector wakeup()`：使一個還未返回的 `select()` 方法立刻返回。
- ……

使用 Selector 實現網絡讀寫的簡單示例：

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.SelectionKey;
import java.nio.channels.Selector;
import java.nio.channels.ServerSocketChannel;
import java.nio.channels.SocketChannel;
import java.util.Iterator;
import java.util.Set;

public class NioSelectorExample {

  public static void main(String[] args) {
    try {
      ServerSocketChannel serverSocketChannel = ServerSocketChannel.open();
      serverSocketChannel.configureBlocking(false);
      serverSocketChannel.socket().bind(new InetSocketAddress(8080));

      Selector selector = Selector.open();
      // 將 ServerSocketChannel 註冊到 Selector 並監聽 OP_ACCEPT 事件
      serverSocketChannel.register(selector, SelectionKey.OP_ACCEPT);

      while (true) {
        int readyChannels = selector.select();

        if (readyChannels == 0) {
          continue;
        }

        Set<SelectionKey> selectedKeys = selector.selectedKeys();
        Iterator<SelectionKey> keyIterator = selectedKeys.iterator();

        while (keyIterator.hasNext()) {
          SelectionKey key = keyIterator.next();

          if (key.isAcceptable()) {
            // 處理連接事件
            ServerSocketChannel server = (ServerSocketChannel) key.channel();
            SocketChannel client = server.accept();
            client.configureBlocking(false);

            // 將客戶端通道註冊到 Selector 並監聽 OP_READ 事件
            client.register(selector, SelectionKey.OP_READ);
          } else if (key.isReadable()) {
            // 處理讀事件
            SocketChannel client = (SocketChannel) key.channel();
            ByteBuffer buffer = ByteBuffer.allocate(1024);
            int bytesRead = client.read(buffer);

            if (bytesRead > 0) {
              buffer.flip();
              System.out.println("收到數據：" +new String(buffer.array(), 0, bytesRead));
              // 將客戶端通道註冊到 Selector 並監聽 OP_WRITE 事件
              client.register(selector, SelectionKey.OP_WRITE);
            } else if (bytesRead < 0) {
              // 客戶端斷開連接
              client.close();
            }
          } else if (key.isWritable()) {
            // 處理寫事件
            SocketChannel client = (SocketChannel) key.channel();
            ByteBuffer buffer = ByteBuffer.wrap("Hello, Client!".getBytes());
            client.write(buffer);

            // 將客戶端通道註冊到 Selector 並監聽 OP_READ 事件
            client.register(selector, SelectionKey.OP_READ);
          }

          keyIterator.remove();
        }
      }
    } catch (IOException e) {
      e.printStackTrace();
    }
  }
}
```

在示例中，我們創建了一個簡單的服務器，監聽 8080 端口，使用 Selector 處理連接、讀取和寫入事件。當接收到客戶端的數據時，服務器將讀取數據並將其打印到控制檯，然後向客戶端回覆 "Hello, Client!"。

## NIO 零拷貝

零拷貝是提升 IO 操作性能的一個常用手段，像 ActiveMQ、Kafka 、RocketMQ、QMQ、Netty 等頂級開源項目都用到了零拷貝。

零拷貝是指計算機執行 IO 操作時，CPU 不需要將數據從一個存儲區域複製到另一個存儲區域，從而可以減少上下文切換以及 CPU 的拷貝時間。也就是說，零拷貝主要解決操作系統在處理 I/O 操作時頻繁複制數據的問題。零拷貝的常見實現技術有： `mmap+write`、`sendfile`和 `sendfile + DMA gather copy` 。

下圖展示了各種零拷貝技術的對比圖：

|                            | CPU 拷貝 | DMA 拷貝 | 系統調用   | 上下文切換 |
| -------------------------- | -------- | -------- | ---------- | ---------- |
| 傳統方法                   | 2        | 2        | read+write | 4          |
| mmap+write                 | 1        | 2        | mmap+write | 4          |
| sendfile                   | 1        | 2        | sendfile   | 2          |
| sendfile + DMA gather copy | 0        | 2        | sendfile   | 2          |

可以看出，無論是傳統的 I/O 方式，還是引入了零拷貝之後，2 次 DMA(Direct Memory Access) 拷貝是都少不了的。因爲兩次 DMA 都是依賴硬件完成的。零拷貝主要是減少了 CPU 拷貝及上下文的切換。

Java 對零拷貝的支持：

- `MappedByteBuffer` 是 NIO 基於內存映射（`mmap`）這種零拷⻉⽅式的提供的⼀種實現，底層實際是調用了 Linux 內核的 `mmap` 系統調用。它可以將一個文件或者文件的一部分映射到內存中，形成一個虛擬內存文件，這樣就可以直接操作內存中的數據，而不需要通過系統調用來讀寫文件。
- `FileChannel` 的`transferTo()/transferFrom()`是 NIO 基於發送文件（`sendfile`）這種零拷貝方式的提供的一種實現，底層實際是調用了 Linux 內核的 `sendfile`系統調用。它可以直接將文件數據從磁盤發送到網絡，而不需要經過用戶空間的緩衝區。關於`FileChannel`的用法可以看看這篇文章：[Java NIO 文件通道 FileChannel 用法](https://www.cnblogs.com/robothy/p/14235598.html)。

代碼示例：

```java
private void loadFileIntoMemory(File xmlFile) throws IOException {
  FileInputStream fis = new FileInputStream(xmlFile);
  // 創建 FileChannel 對象
  FileChannel fc = fis.getChannel();
  // FileChannel.map() 將文件映射到直接內存並返回 MappedByteBuffer 對象
  MappedByteBuffer mmb = fc.map(FileChannel.MapMode.READ_ONLY, 0, fc.size());
  xmlFileBuffer = new byte[(int)fc.size()];
  mmb.get(xmlFileBuffer);
  fis.close();
}
```

## 總結

這篇文章我們主要介紹了 NIO 的核心知識點，包括 NIO 的核心組件和零拷貝。

如果我們需要使用 NIO 構建網絡程序的話，不建議直接使用原生 NIO，編程複雜且功能性太弱，推薦使用一些成熟的基於 NIO 的網絡編程框架比如 Netty。Netty 在 NIO 的基礎上進行了一些優化和擴展比如支持多種協議、支持 SSL/TLS 等等。

## 參考

- Java NIO 淺析：<https://tech.meituan.com/2016/11/04/nio.html>

- 面試官：Java NIO 瞭解？<https://mp.weixin.qq.com/s/mZobf-U8OSYQfHfYBEB6KA>

- Java NIO：Buffer、Channel 和 Selector：<https://www.javadoop.com/post/java-nio>

<!-- @include: @article-footer.snippet.md -->
