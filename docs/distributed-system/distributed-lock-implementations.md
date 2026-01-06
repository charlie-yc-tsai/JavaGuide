---
title: 分佈式鎖常見實現方案總結
category: 分佈式
---

<!-- @include: @small-advertisement.snippet.md -->

通常情況下，我們一般會選擇基於 Redis 或者 ZooKeeper 實現分佈式鎖，Redis 用的要更多一點，我這裏也先以 Redis 爲例介紹分佈式鎖的實現。

## 基於 Redis 實現分佈式鎖

### 如何基於 Redis 實現一個最簡易的分佈式鎖？

不論是本地鎖還是分佈式鎖，核心都在於“互斥”。

在 Redis 中， `SETNX` 命令是可以幫助我們實現互斥。`SETNX` 即 **SET** if **N**ot e**X**ists (對應 Java 中的 `setIfAbsent` 方法)，如果 key 不存在的話，纔會設置 key 的值。如果 key 已經存在， `SETNX` 啥也不做。

```bash
> SETNX lockKey uniqueValue
(integer) 1
> SETNX lockKey uniqueValue
(integer) 0
```

釋放鎖的話，直接通過 `DEL` 命令刪除對應的 key 即可。

```bash
> DEL lockKey
(integer) 1
```

爲了防止誤刪到其他的鎖，這裏我們建議使用 Lua 腳本通過 key 對應的 value（唯一值）來判斷。

選用 Lua 腳本是爲了保證解鎖操作的原子性。因爲 Redis 在執行 Lua 腳本時，可以以原子性的方式執行，從而保證了鎖釋放操作的原子性。

```lua
// 釋放鎖時，先比較鎖對應的 value 值是否相等，避免鎖的誤釋放
if redis.call("get",KEYS[1]) == ARGV[1] then
    return redis.call("del",KEYS[1])
else
    return 0
end
```

![Redis 實現簡易分佈式鎖](https://oss.javaguide.cn/github/javaguide/distributed-system/distributed-lock/distributed-lock-setnx.png)

這是一種最簡易的 Redis 分佈式鎖實現，實現方式比較簡單，性能也很高效。不過，這種方式實現分佈式鎖存在一些問題。就比如應用程序遇到一些問題比如釋放鎖的邏輯突然掛掉，可能會導致鎖無法被釋放，進而造成共享資源無法再被其他線程/進程訪問。

### 爲什麼要給鎖設置一個過期時間？

爲了避免鎖無法被釋放，我們可以想到的一個解決辦法就是：**給這個 key（也就是鎖） 設置一個過期時間** 。

```bash
127.0.0.1:6379> SET lockKey uniqueValue EX 3 NX
OK
```

- **lockKey**：加鎖的鎖名；
- **uniqueValue**：能夠唯一標識鎖的隨機字符串；
- **NX**：只有當 lockKey 對應的 key 值不存在的時候才能 SET 成功；
- **EX**：過期時間設置（秒爲單位）EX 3 標示這個鎖有一個 3 秒的自動過期時間。與 EX 對應的是 PX（毫秒爲單位），這兩個都是過期時間設置。

**一定要保證設置指定 key 的值和過期時間是一個原子操作！！！** 不然的話，依然可能會出現鎖無法被釋放的問題。

這樣確實可以解決問題，不過，這種解決辦法同樣存在漏洞：**如果操作共享資源的時間大於過期時間，就會出現鎖提前過期的問題，進而導致分佈式鎖直接失效。如果鎖的超時時間設置過長，又會影響到性能。**

你或許在想：**如果操作共享資源的操作還未完成，鎖過期時間能夠自己續期就好了！**

### 如何實現鎖的優雅續期？

對於 Java 開發的小夥伴來說，已經有了現成的解決方案：**[Redisson](https://github.com/redisson/redisson)** 。其他語言的解決方案，可以在 Redis 官方文檔中找到，地址：<https://redis.io/topics/distlock> 。

![Distributed locks with Redis](https://oss.javaguide.cn/github/javaguide/redis-distributed-lock.png)

Redisson 是一個開源的 Java 語言 Redis 客戶端，提供了很多開箱即用的功能，不僅僅包括多種分佈式鎖的實現。並且，Redisson 還支持 Redis 單機、Redis Sentinel、Redis Cluster 等多種部署架構。

Redisson 中的分佈式鎖自帶自動續期機制，使用起來非常簡單，原理也比較簡單，其提供了一個專門用來監控和續期鎖的 **Watch Dog（ 看門狗）**，如果操作共享資源的線程還未執行完成的話，Watch Dog 會不斷地延長鎖的過期時間，進而保證鎖不會因爲超時而被釋放。

![Redisson 看門狗自動續期](https://oss.javaguide.cn/github/javaguide/distributed-system/distributed-lock/distributed-lock-redisson-renew-expiration.png)

看門狗名字的由來於 `getLockWatchdogTimeout()` 方法，這個方法返回的是看門狗給鎖續期的過期時間，默認爲 30 秒（[redisson-3.17.6](https://github.com/redisson/redisson/releases/tag/redisson-3.17.6)）。

```java
//默認 30秒，支持修改
private long lockWatchdogTimeout = 30 * 1000;

public Config setLockWatchdogTimeout(long lockWatchdogTimeout) {
    this.lockWatchdogTimeout = lockWatchdogTimeout;
    return this;
}
public long getLockWatchdogTimeout() {
   return lockWatchdogTimeout;
}
```

`renewExpiration()` 方法包含了看門狗的主要邏輯：

```java
private void renewExpiration() {
         //......
        Timeout task = commandExecutor.getConnectionManager().newTimeout(new TimerTask() {
            @Override
            public void run(Timeout timeout) throws Exception {
                //......
                // 異步續期，基於 Lua 腳本
                CompletionStage<Boolean> future = renewExpirationAsync(threadId);
                future.whenComplete((res, e) -> {
                    if (e != null) {
                        // 無法續期
                        log.error("Can't update lock " + getRawName() + " expiration", e);
                        EXPIRATION_RENEWAL_MAP.remove(getEntryName());
                        return;
                    }

                    if (res) {
                        // 遞歸調用實現續期
                        renewExpiration();
                    } else {
                        // 取消續期
                        cancelExpirationRenewal(null);
                    }
                });
            }
         // 延遲 internalLockLeaseTime/3（默認 10s，也就是 30/3） 再調用
        }, internalLockLeaseTime / 3, TimeUnit.MILLISECONDS);

        ee.setTimeout(task);
    }
```

默認情況下，每過 10 秒，看門狗就會執行續期操作，將鎖的超時時間設置爲 30 秒。看門狗續期前也會先判斷是否需要執行續期操作，需要纔會執行續期，否則取消續期操作。

Watch Dog 通過調用 `renewExpirationAsync()` 方法實現鎖的異步續期：

```java
protected CompletionStage<Boolean> renewExpirationAsync(long threadId) {
    return evalWriteAsync(getRawName(), LongCodec.INSTANCE, RedisCommands.EVAL_BOOLEAN,
            // 判斷是否爲持鎖線程，如果是就執行續期操作，就鎖的過期時間設置爲 30s（默認）
            "if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then " +
                    "redis.call('pexpire', KEYS[1], ARGV[1]); " +
                    "return 1; " +
                    "end; " +
                    "return 0;",
            Collections.singletonList(getRawName()),
            internalLockLeaseTime, getLockName(threadId));
}
```

可以看出， `renewExpirationAsync` 方法其實是調用 Lua 腳本實現的續期，這樣做主要是爲了保證續期操作的原子性。

我這裏以 Redisson 的分佈式可重入鎖 `RLock` 爲例來說明如何使用 Redisson 實現分佈式鎖：

```java
// 1.獲取指定的分佈式鎖對象
RLock lock = redisson.getLock("lock");
// 2.拿鎖且不設置鎖超時時間，具備 Watch Dog 自動續期機制
lock.lock();
// 3.執行業務
...
// 4.釋放鎖
lock.unlock();
```

只有未指定鎖超時時間，纔會使用到 Watch Dog 自動續期機制。

```java
// 手動給鎖設置過期時間，不具備 Watch Dog 自動續期機制
lock.lock(10, TimeUnit.SECONDS);
```

如果使用 Redis 來實現分佈式鎖的話，還是比較推薦直接基於 Redisson 來做的。

### 如何實現可重入鎖？

所謂可重入鎖指的是在一個線程中可以多次獲取同一把鎖，比如一個線程在執行一個帶鎖的方法，該方法中又調用了另一個需要相同鎖的方法，則該線程可以直接執行調用的方法即可重入 ，而無需重新獲得鎖。像 Java 中的 `synchronized` 和 `ReentrantLock` 都屬於可重入鎖。

**不可重入的分佈式鎖基本可以滿足絕大部分業務場景了，一些特殊的場景可能會需要使用可重入的分佈式鎖。**

可重入分佈式鎖的實現核心思路是線程在獲取鎖的時候判斷是否爲自己的鎖，如果是的話，就不用再重新獲取了。爲此，我們可以爲每個鎖關聯一個可重入計數器和一個佔有它的線程。當可重入計數器大於 0 時，則鎖被佔有，需要判斷佔有該鎖的線程和請求獲取鎖的線程是否爲同一個。

實際項目中，我們不需要自己手動實現，推薦使用我們上面提到的 **Redisson** ，其內置了多種類型的鎖比如可重入鎖（Reentrant Lock）、自旋鎖（Spin Lock）、公平鎖（Fair Lock）、多重鎖（MultiLock）、 紅鎖（RedLock）、 讀寫鎖（ReadWriteLock）。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/distributed-lock/redisson-readme-locks.png)

### Redis 如何解決集羣情況下分佈式鎖的可靠性？

爲了避免單點故障，生產環境下的 Redis 服務通常是集羣化部署的。

Redis 集羣下，上面介紹到的分佈式鎖的實現會存在一些問題。由於 Redis 集羣數據同步到各個節點時是異步的，如果在 Redis 主節點獲取到鎖後，在沒有同步到其他節點時，Redis 主節點宕機了，此時新的 Redis 主節點依然可以獲取鎖，所以多個應用服務就可以同時獲取到鎖。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/distributed-lock/redis-master-slave-distributed-lock.png)

針對這個問題，Redis 之父 antirez 設計了 [Redlock 算法](https://redis.io/topics/distlock) 來解決。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/distributed-lock/distributed-lock-redis.io-realock.png)

Redlock 算法的思想是讓客戶端向 Redis 集羣中的多個獨立的 Redis 實例依次請求申請加鎖，如果客戶端能夠和半數以上的實例成功地完成加鎖操作，那麼我們就認爲，客戶端成功地獲得分佈式鎖，否則加鎖失敗。

即使部分 Redis 節點出現問題，只要保證 Redis 集羣中有半數以上的 Redis 節點可用，分佈式鎖服務就是正常的。

Redlock 是直接操作 Redis 節點的，並不是通過 Redis 集羣操作的，這樣纔可以避免 Redis 集羣主從切換導致的鎖丟失問題。

Redlock 實現比較複雜，性能比較差，發生時鐘變遷的情況下還存在安全性隱患。《數據密集型應用系統設計》一書的作者 Martin Kleppmann 曾經專門發文（[How to do distributed locking - Martin Kleppmann - 2016](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)）懟過 Redlock，他認爲這是一個很差的分佈式鎖實現。感興趣的朋友可以看看[Redis 鎖從面試連環炮聊到神仙打架](https://mp.weixin.qq.com/s?__biz=Mzg3NjU3NTkwMQ==&mid=2247505097&idx=1&sn=5c03cb769c4458350f4d4a321ad51f5a&source=41#wechat_redirect)這篇文章，有詳細介紹到 antirez 和 Martin Kleppmann 關於 Redlock 的激烈辯論。

實際項目中不建議使用 Redlock 算法，成本和收益不成正比，可以考慮基於 Redis 主從複製+哨兵模式實現分佈式鎖。

## 基於 ZooKeeper 實現分佈式鎖

ZooKeeper 相比於 Redis 實現分佈式鎖，除了提供相對更高的可靠性之外，在功能層面還有一個非常有用的特性：**Watch 機制**。這個機制可以用來實現公平的分佈式鎖。不過，使用 ZooKeeper 實現的分佈式鎖在性能方面相對較差，因此如果對性能要求比較高的話，ZooKeeper 可能就不太適合了。

### 如何基於 ZooKeeper 實現分佈式鎖？

ZooKeeper 分佈式鎖是基於 **臨時順序節點** 和 **Watcher（事件監聽器）** 實現的。

獲取鎖：

1. 首先我們要有一個持久節點`/locks`，客戶端獲取鎖就是在`locks`下創建臨時順序節點。
2. 假設客戶端 1 創建了`/locks/lock1`節點，創建成功之後，會判斷 `lock1`是否是 `/locks` 下最小的子節點。
3. 如果 `lock1`是最小的子節點，則獲取鎖成功。否則，獲取鎖失敗。
4. 如果獲取鎖失敗，則說明有其他的客戶端已經成功獲取鎖。客戶端 1 並不會不停地循環去嘗試加鎖，而是在前一個節點比如`/locks/lock0`上註冊一個事件監聽器。這個監聽器的作用是當前一個節點釋放鎖之後通知客戶端 1（避免無效自旋），這樣客戶端 1 就加鎖成功了。

釋放鎖：

1. 成功獲取鎖的客戶端在執行完業務流程之後，會將對應的子節點刪除。
2. 成功獲取鎖的客戶端在出現故障之後，對應的子節點由於是臨時順序節點，也會被自動刪除，避免了鎖無法被釋放。
3. 我們前面說的事件監聽器其實監聽的就是這個子節點刪除事件，子節點刪除就意味着鎖被釋放。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/distributed-lock/distributed-lock-zookeeper.png)

實際項目中，推薦使用 Curator 來實現 ZooKeeper 分佈式鎖。Curator 是 Netflix 公司開源的一套 ZooKeeper Java 客戶端框架，相比於 ZooKeeper 自帶的客戶端 zookeeper 來說，Curator 的封裝更加完善，各種 API 都可以比較方便地使用。

`Curator`主要實現了下面四種鎖：

- `InterProcessMutex`：分佈式可重入排它鎖
- `InterProcessSemaphoreMutex`：分佈式不可重入排它鎖
- `InterProcessReadWriteLock`：分佈式讀寫鎖
- `InterProcessMultiLock`：將多個鎖作爲單個實體管理的容器，獲取鎖的時候獲取所有鎖，釋放鎖也會釋放所有鎖資源（忽略釋放失敗的鎖）。

```java
CuratorFramework client = ZKUtils.getClient();
client.start();
// 分佈式可重入排它鎖
InterProcessLock lock1 = new InterProcessMutex(client, lockPath1);
// 分佈式不可重入排它鎖
InterProcessLock lock2 = new InterProcessSemaphoreMutex(client, lockPath2);
// 將多個鎖作爲一個整體
InterProcessMultiLock lock = new InterProcessMultiLock(Arrays.asList(lock1, lock2));

if (!lock.acquire(10, TimeUnit.SECONDS)) {
   throw new IllegalStateException("不能獲取多鎖");
}
System.out.println("已獲取多鎖");
System.out.println("是否有第一個鎖: " + lock1.isAcquiredInThisProcess());
System.out.println("是否有第二個鎖: " + lock2.isAcquiredInThisProcess());
try {
    // 資源操作
    resource.use();
} finally {
    System.out.println("釋放多個鎖");
    lock.release();
}
System.out.println("是否有第一個鎖: " + lock1.isAcquiredInThisProcess());
System.out.println("是否有第二個鎖: " + lock2.isAcquiredInThisProcess());
client.close();
```

### 爲什麼要用臨時順序節點？

每個數據節點在 ZooKeeper 中被稱爲 **znode**，它是 ZooKeeper 中數據的最小單元。

我們通常是將 znode 分爲 4 大類：

- **持久（PERSISTENT）節點**：一旦創建就一直存在即使 ZooKeeper 集羣宕機，直到將其刪除。
- **臨時（EPHEMERAL）節點**：臨時節點的生命週期是與 **客戶端會話（session）** 綁定的，**會話消失則節點消失** 。並且，**臨時節點只能做葉子節點** ，不能創建子節點。
- **持久順序（PERSISTENT_SEQUENTIAL）節點**：除了具有持久（PERSISTENT）節點的特性之外， 子節點的名稱還具有順序性。比如 `/node1/app0000000001`、`/node1/app0000000002` 。
- **臨時順序（EPHEMERAL_SEQUENTIAL）節點**：除了具備臨時（EPHEMERAL）節點的特性之外，子節點的名稱還具有順序性。

可以看出，臨時節點相比持久節點，最主要的是對會話失效的情況處理不一樣，臨時節點會話消失則對應的節點消失。這樣的話，如果客戶端發生異常導致沒來得及釋放鎖也沒關係，會話失效節點自動被刪除，不會發生死鎖的問題。

使用 Redis 實現分佈式鎖的時候，我們是通過過期時間來避免鎖無法被釋放導致死鎖問題的，而 ZooKeeper 直接利用臨時節點的特性即可。

假設不使用順序節點的話，所有嘗試獲取鎖的客戶端都會對持有鎖的子節點加監聽器。當該鎖被釋放之後，勢必會造成所有嘗試獲取鎖的客戶端來爭奪鎖，這樣對性能不友好。使用順序節點之後，只需要監聽前一個節點就好了，對性能更友好。

### 爲什麼要設置對前一個節點的監聽？

> Watcher（事件監聽器），是 ZooKeeper 中的一個很重要的特性。ZooKeeper 允許用戶在指定節點上註冊一些 Watcher，並且在一些特定事件觸發的時候，ZooKeeper 服務端會將事件通知到感興趣的客戶端上去，該機制是 ZooKeeper 實現分佈式協調服務的重要特性。

同一時間段內，可能會有很多客戶端同時獲取鎖，但只有一個可以獲取成功。如果獲取鎖失敗，則說明有其他的客戶端已經成功獲取鎖。獲取鎖失敗的客戶端並不會不停地循環去嘗試加鎖，而是在前一個節點註冊一個事件監聽器。

這個事件監聽器的作用是：**當前一個節點對應的客戶端釋放鎖之後（也就是前一個節點被刪除之後，監聽的是刪除事件），通知獲取鎖失敗的客戶端（喚醒等待的線程，Java 中的 `wait/notifyAll` ），讓它嘗試去獲取鎖，然後就成功獲取鎖了。**

### 如何實現可重入鎖？

這裏以 Curator 的 `InterProcessMutex` 對可重入鎖的實現來介紹（源碼地址：[InterProcessMutex.java](https://github.com/apache/curator/blob/master/curator-recipes/src/main/java/org/apache/curator/framework/recipes/locks/InterProcessMutex.java)）。

當我們調用 `InterProcessMutex#acquire`方法獲取鎖的時候，會調用`InterProcessMutex#internalLock`方法。

```java
// 獲取可重入互斥鎖，直到獲取成功爲止
@Override
public void acquire() throws Exception {
  if (!internalLock(-1, null)) {
    throw new IOException("Lost connection while trying to acquire lock: " + basePath);
  }
}
```

`internalLock` 方法會先獲取當前請求鎖的線程，然後從 `threadData`( `ConcurrentMap<Thread, LockData>` 類型)中獲取當前線程對應的 `lockData` 。 `lockData` 包含鎖的信息和加鎖的次數，是實現可重入鎖的關鍵。

第一次獲取鎖的時候，`lockData`爲 `null`。獲取鎖成功之後，會將當前線程和對應的 `lockData` 放到 `threadData` 中

```java
private boolean internalLock(long time, TimeUnit unit) throws Exception {
  // 獲取當前請求鎖的線程
  Thread currentThread = Thread.currentThread();
  // 拿對應的 lockData
  LockData lockData = threadData.get(currentThread);
  // 第一次獲取鎖的話，lockData 爲 null
  if (lockData != null) {
    // 當前線程獲取過一次鎖之後
    // 因爲當前線程的鎖存在， lockCount 自增後返回，實現鎖重入.
    lockData.lockCount.incrementAndGet();
    return true;
  }
  // 嘗試獲取鎖
  String lockPath = internals.attemptLock(time, unit, getLockNodeBytes());
  if (lockPath != null) {
    LockData newLockData = new LockData(currentThread, lockPath);
     // 獲取鎖成功之後，將當前線程和對應的 lockData 放到 threadData 中
    threadData.put(currentThread, newLockData);
    return true;
  }

  return false;
}
```

`LockData`是 `InterProcessMutex`中的一個靜態內部類。

```java
private final ConcurrentMap<Thread, LockData> threadData = Maps.newConcurrentMap();

private static class LockData
{
    // 當前持有鎖的線程
    final Thread owningThread;
    // 鎖對應的子節點
    final String lockPath;
    // 加鎖的次數
    final AtomicInteger lockCount = new AtomicInteger(1);

    private LockData(Thread owningThread, String lockPath)
    {
      this.owningThread = owningThread;
      this.lockPath = lockPath;
    }
}
```

如果已經獲取過一次鎖，後面再來獲取鎖的話，直接就會在 `if (lockData != null)` 這裏被攔下了，然後就會執行`lockData.lockCount.incrementAndGet();` 將加鎖次數加 1。

整個可重入鎖的實現邏輯非常簡單，直接在客戶端判斷當前線程有沒有獲取鎖，有的話直接將加鎖次數加 1 就可以了。

## 總結

在這篇文章中，我介紹了實現分佈式鎖的兩種常見方式：**Redis** 和 **ZooKeeper**。至於具體選擇 Redis 還是 ZooKeeper 來實現分佈式鎖，還是要根據業務的具體需求來決定。

- 如果對性能要求比較高的話，建議使用 Redis 實現分佈式鎖。推薦優先選擇 **Redisson** 提供的現成分佈式鎖，而不是自己實現。實際項目中不建議使用 Redlock 算法，成本和收益不成正比，可以考慮基於 Redis 主從複製+哨兵模式實現分佈式鎖。
- 如果對可靠性要求比較高，建議使用 ZooKeeper 實現分佈式鎖，推薦基於 **Curator** 框架來實現。不過，現在很多項目都不會用到 ZooKeeper，如果單純是因爲分佈式鎖而引入 ZooKeeper 的話，那是不太可取的，不建議這樣做，爲了一個小小的功能增加了系統的複雜度。

需要注意的是，無論選擇哪種方式實現分佈式鎖，包括 Redis、ZooKeeper 或 Etcd（本文沒介紹，但也經常用來實現分佈式鎖），都無法保證 100% 的安全性，特別是在遇到進程垃圾回收（GC）、網絡延遲等異常情況下。

爲了進一步提高系統的可靠性，建議引入一個兜底機制。例如，可以通過 **版本號（Fencing Token）機制** 來避免併發衝突。

<!-- @include: @article-footer.snippet.md -->
