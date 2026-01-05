---
title: MyBatis常見面試題總結
category: 框架
icon: "database"
tag:
  - MyBatis
head:
  - - meta
    - name: keywords
      content: MyBatis
  - - meta
    - name: description
      content: 幾道常見的 MyBatis 常見
---

<!-- @include: @small-advertisement.snippet.md -->

> 本篇文章由 JavaGuide 收集自網絡，原出處不明。
>
> 比起這些枯燥的面試題，我更建議你看看文末推薦的 MyBatis 優質好文。

### #{} 和 \${} 的區別是什麼？

注：這道題是面試官面試我同事的。

答：

- `${}`是 Properties 文件中的變量佔位符，它可以用於標籤屬性值和 sql 內部，屬於原樣文本替換，可以替換任意內容，比如\${driver}會被原樣替換爲`com.mysql.jdbc. Driver`。

一個示例：根據參數按任意字段排序：

```sql
select * from users order by ${orderCols}
```

`orderCols`可以是 `name`、`name desc`、`name,sex asc`等，實現靈活的排序。

- `#{}`是 sql 的參數佔位符，MyBatis 會將 sql 中的`#{}`替換爲? 號，在 sql 執行前會使用 PreparedStatement 的參數設置方法，按序給 sql 的? 號佔位符設置參數值，比如 ps.setInt(0, parameterValue)，`#{item.name}` 的取值方式爲使用反射從參數對象中獲取 item 對象的 name 屬性值，相當於 `param.getItem().getName()`。

### xml 映射文件中，除了常見的 select、insert、update、delete 標籤之外，還有哪些標籤？

注：這道題是京東面試官面試我時問的。

答：還有很多其他的標籤， `<resultMap>`、 `<parameterMap>`、 `<sql>`、 `<include>`、 `<selectKey>` ，加上動態 sql 的 9 個標籤， `trim|where|set|foreach|if|choose|when|otherwise|bind` 等，其中 `<sql>` 爲 sql 片段標籤，通過 `<include>` 標籤引入 sql 片段， `<selectKey>` 爲不支持自增的主鍵生成策略標籤。

### Dao 接口的工作原理是什麼？Dao 接口裏的方法，參數不同時，方法能重載嗎？

注：這道題也是京東面試官面試我被問的。

答：最佳實踐中，通常一個 xml 映射文件，都會寫一個 Dao 接口與之對應。Dao 接口就是人們常說的 `Mapper` 接口，接口的全限名，就是映射文件中的 namespace 的值，接口的方法名，就是映射文件中 `MappedStatement` 的 id 值，接口方法內的參數，就是傳遞給 sql 的參數。 `Mapper` 接口是沒有實現類的，當調用接口方法時，接口全限名+方法名拼接字符串作爲 key 值，可唯一定位一個 `MappedStatement` ，舉例：`com.mybatis3.mappers. StudentDao.findStudentById` ，可以唯一找到 namespace 爲 `com.mybatis3.mappers. StudentDao` 下面 `id = findStudentById` 的 `MappedStatement` 。在 MyBatis 中，每一個 `<select>`、 `<insert>`、 `<update>`、 `<delete>` 標籤，都會被解析爲一個 `MappedStatement` 對象。

~~Dao 接口裏的方法，是不能重載的，因爲是全限名+方法名的保存和尋找策略。~~

Dao 接口裏的方法可以重載，但是 Mybatis 的 xml 裏面的 ID 不允許重複。

Mybatis 版本 3.3.0，親測如下：

```java
/**
 * Mapper接口裏面方法重載
 */
public interface StuMapper {

 List<Student> getAllStu();

 List<Student> getAllStu(@Param("id") Integer id);
}
```

然後在 `StuMapper.xml` 中利用 Mybatis 的動態 sql 就可以實現。

```xml
<select id="getAllStu" resultType="com.pojo.Student">
  select * from student
  <where>
    <if test="id != null">
      id = #{id}
    </if>
  </where>
</select>
```

能正常運行，並能得到相應的結果，這樣就實現了在 Dao 接口中寫重載方法。

**Mybatis 的 Dao 接口可以有多個重載方法，但是多個方法對應的映射必須只有一個，否則啓動會報錯。**

相關 issue：[更正：Dao 接口裏的方法可以重載，但是 Mybatis 的 xml 裏面的 ID 不允許重複！](https://github.com/Snailclimb/JavaGuide/issues/1122)。

Dao 接口的工作原理是 JDK 動態代理，MyBatis 運行時會使用 JDK 動態代理爲 Dao 接口生成代理 proxy 對象，代理對象 proxy 會攔截接口方法，轉而執行 `MappedStatement` 所代表的 sql，然後將 sql 執行結果返回。

**補充**：

Dao 接口方法可以重載，但是需要滿足以下條件：

1. 僅有一個無參方法和一個有參方法
2. 多個有參方法時，參數數量必須一致。且使用相同的 `@Param` ，或者使用 `param1` 這種

**測試如下**：

`PersonDao.java`

```java
Person queryById();

Person queryById(@Param("id") Long id);

Person queryById(@Param("id") Long id, @Param("name") String name);
```

`PersonMapper.xml`

```xml
<select id="queryById" resultMap="PersonMap">
    select
      id, name, age, address
    from person
    <where>
        <if test="id != null">
            id = #{id}
        </if>
        <if test="name != null and name != ''">
            name = #{name}
        </if>
    </where>
    limit 1
</select>
```

`org.apache.ibatis.scripting.xmltags. DynamicContext. ContextAccessor#getProperty` 方法用於獲取 `<if>` 標籤中的條件值

```java
public Object getProperty(Map context, Object target, Object name) {
  Map map = (Map) target;

  Object result = map.get(name);
  if (map.containsKey(name) || result != null) {
    return result;
  }

  Object parameterObject = map.get(PARAMETER_OBJECT_KEY);
  if (parameterObject instanceof Map) {
    return ((Map)parameterObject).get(name);
  }

  return null;
}
```

`parameterObject` 爲 map，存放的是 Dao 接口中參數相關信息。

`((Map)parameterObject).get(name)` 方法如下

```java
public V get(Object key) {
  if (!super.containsKey(key)) {
    throw new BindingException("Parameter '" + key + "' not found. Available parameters are " + keySet());
  }
  return super.get(key);
}
```

1. `queryById()`方法執行時，`parameterObject`爲 null，`getProperty`方法返回 null 值，`<if>`標籤獲取的所有條件值都爲 null，所有條件不成立，動態 sql 可以正常執行。
2. `queryById(1L)`方法執行時，`parameterObject`爲 map，包含了`id`和`param1`兩個 key 值。當獲取`<if>`標籤中`name`的屬性值時，進入`((Map)parameterObject).get(name)`方法中，map 中 key 不包含`name`，所以拋出異常。
3. `queryById(1L,"1")`方法執行時，`parameterObject`中包含`id`,`param1`,`name`,`param2`四個 key 值，`id`和`name`屬性都可以獲取到，動態 sql 正常執行。

### MyBatis 是如何進行分頁的？分頁插件的原理是什麼？

注：我出的。

答：**(1)** MyBatis 使用 RowBounds 對象進行分頁，它是針對 ResultSet 結果集執行的內存分頁，而非物理分頁；**(2)** 可以在 sql 內直接書寫帶有物理分頁的參數來完成物理分頁功能，**(3)** 也可以使用分頁插件來完成物理分頁。

分頁插件的基本原理是使用 MyBatis 提供的插件接口，實現自定義插件，在插件的攔截方法內攔截待執行的 sql，然後重寫 sql，根據 dialect 方言，添加對應的物理分頁語句和物理分頁參數。

舉例：`select _ from student` ，攔截 sql 後重寫爲：`select t._ from （select \* from student）t limit 0，10`

### 簡述 MyBatis 的插件運行原理，以及如何編寫一個插件

注：我出的。

答：MyBatis 僅可以編寫針對 `ParameterHandler`、 `ResultSetHandler`、 `StatementHandler`、 `Executor` 這 4 種接口的插件，MyBatis 使用 JDK 的動態代理，爲需要攔截的接口生成代理對象以實現接口方法攔截功能，每當執行這 4 種接口對象的方法時，就會進入攔截方法，具體就是 `InvocationHandler` 的 `invoke()` 方法，當然，只會攔截那些你指定需要攔截的方法。

實現 MyBatis 的 `Interceptor` 接口並複寫 `intercept()` 方法，然後在給插件編寫註解，指定要攔截哪一個接口的哪些方法即可，記住，別忘了在配置文件中配置你編寫的插件。

### MyBatis 執行批量插入，能返回數據庫主鍵列表嗎？

注：我出的。

答：能，JDBC 都能，MyBatis 當然也能。

### MyBatis 動態 sql 是做什麼的？都有哪些動態 sql？能簡述一下動態 sql 的執行原理不？

注：我出的。

答：MyBatis 動態 sql 可以讓我們在 xml 映射文件內，以標籤的形式編寫動態 sql，完成邏輯判斷和動態拼接 sql 的功能。其執行原理爲，使用 OGNL 從 sql 參數對象中計算表達式的值，根據表達式的值動態拼接 sql，以此來完成動態 sql 的功能。

MyBatis 提供了 9 種動態 sql 標籤:

- `<if></if>`
- `<where></where>(trim,set)`
- `<choose></choose>（when, otherwise）`
- `<foreach></foreach>`
- `<bind/>`

關於 MyBatis 動態 SQL 的詳細介紹，請看這篇文章：[Mybatis 系列全解（八）：Mybatis 的 9 大動態 SQL 標籤你知道幾個？](https://segmentfault.com/a/1190000039335704) 。

關於這些動態 SQL 的具體使用方法，請看這篇文章：[Mybatis【13】-- Mybatis 動態 sql 標籤怎麼使用？](https://cloud.tencent.com/developer/article/1943349)

### MyBatis 是如何將 sql 執行結果封裝爲目標對象並返回的？都有哪些映射形式？

注：我出的。

答：第一種是使用 `<resultMap>` 標籤，逐一定義列名和對象屬性名之間的映射關係。第二種是使用 sql 列的別名功能，將列別名書寫爲對象屬性名，比如 T_NAME AS NAME，對象屬性名一般是 name，小寫，但是列名不區分大小寫，MyBatis 會忽略列名大小寫，智能找到與之對應對象屬性名，你甚至可以寫成 T_NAME AS NaMe，MyBatis 一樣可以正常工作。

有了列名與屬性名的映射關係後，MyBatis 通過反射創建對象，同時使用反射給對象的屬性逐一賦值並返回，那些找不到映射關係的屬性，是無法完成賦值的。

### MyBatis 能執行一對一、一對多的關聯查詢嗎？都有哪些實現方式，以及它們之間的區別

注：我出的。

答：能，MyBatis 不僅可以執行一對一、一對多的關聯查詢，還可以執行多對一，多對多的關聯查詢，多對一查詢，其實就是一對一查詢，只需要把 `selectOne()` 修改爲 `selectList()` 即可；多對多查詢，其實就是一對多查詢，只需要把 `selectOne()` 修改爲 `selectList()` 即可。

關聯對象查詢，有兩種實現方式，一種是單獨發送一個 sql 去查詢關聯對象，賦給主對象，然後返回主對象。另一種是使用嵌套查詢，嵌套查詢的含義爲使用 join 查詢，一部分列是 A 對象的屬性值，另外一部分列是關聯對象 B 的屬性值，好處是隻發一個 sql 查詢，就可以把主對象和其關聯對象查出來。

那麼問題來了，join 查詢出來 100 條記錄，如何確定主對象是 5 個，而不是 100 個？其去重複的原理是 `<resultMap>` 標籤內的 `<id>` 子標籤，指定了唯一確定一條記錄的 id 列，MyBatis 根據 `<id>` 列值來完成 100 條記錄的去重複功能， `<id>` 可以有多個，代表了聯合主鍵的語意。

同樣主對象的關聯對象，也是根據這個原理去重複的，儘管一般情況下，只有主對象會有重複記錄，關聯對象一般不會重複。

舉例：下面 join 查詢出來 6 條記錄，一、二列是 Teacher 對象列，第三列爲 Student 對象列，MyBatis 去重複處理後，結果爲 1 個老師 6 個學生，而不是 6 個老師 6 個學生。

| t_id | t_name  | s_id |
| ---- | ------- | ---- |
| 1    | teacher | 38   |
| 1    | teacher | 39   |
| 1    | teacher | 40   |
| 1    | teacher | 41   |
| 1    | teacher | 42   |
| 1    | teacher | 43   |

### MyBatis 是否支持延遲加載？如果支持，它的實現原理是什麼？

注：我出的。

答：MyBatis 僅支持 association 關聯對象和 collection 關聯集合對象的延遲加載，association 指的就是一對一，collection 指的就是一對多查詢。在 MyBatis 配置文件中，可以配置是否啓用延遲加載 `lazyLoadingEnabled=true|false。`

它的原理是，使用 `CGLIB` 創建目標對象的代理對象，當調用目標方法時，進入攔截器方法，比如調用 `a.getB().getName()` ，攔截器 `invoke()` 方法發現 `a.getB()` 是 null 值，那麼就會單獨發送事先保存好的查詢關聯 B 對象的 sql，把 B 查詢上來，然後調用 a.setB(b)，於是 a 的對象 b 屬性就有值了，接着完成 `a.getB().getName()` 方法的調用。這就是延遲加載的基本原理。

當然了，不光是 MyBatis，幾乎所有的包括 Hibernate，支持延遲加載的原理都是一樣的。

### MyBatis 的 xml 映射文件中，不同的 xml 映射文件，id 是否可以重複？

注：我出的。

答：不同的 xml 映射文件，如果配置了 namespace，那麼 id 可以重複；如果沒有配置 namespace，那麼 id 不能重複；畢竟 namespace 不是必須的，只是最佳實踐而已。

原因就是 namespace+id 是作爲 `Map<String, MappedStatement>` 的 key 使用的，如果沒有 namespace，就剩下 id，那麼，id 重複會導致數據互相覆蓋。有了 namespace，自然 id 就可以重複，namespace 不同，namespace+id 自然也就不同。

### MyBatis 中如何執行批處理？

注：我出的。

答：使用 `BatchExecutor` 完成批處理。

### MyBatis 都有哪些 Executor 執行器？它們之間的區別是什麼？

注：我出的

答：MyBatis 有三種基本的 `Executor` 執行器：

- **`SimpleExecutor`：** 每執行一次 update 或 select，就開啓一個 Statement 對象，用完立刻關閉 Statement 對象。
- **`ReuseExecutor`：** 執行 update 或 select，以 sql 作爲 key 查找 Statement 對象，存在就使用，不存在就創建，用完後，不關閉 Statement 對象，而是放置於 Map<String, Statement>內，供下一次使用。簡言之，就是重複使用 Statement 對象。
- **`BatchExecutor`**：執行 update（沒有 select，JDBC 批處理不支持 select），將所有 sql 都添加到批處理中（addBatch()），等待統一執行（executeBatch()），它緩存了多個 Statement 對象，每個 Statement 對象都是 addBatch()完畢後，等待逐一執行 executeBatch()批處理。與 JDBC 批處理相同。

作用範圍：`Executor` 的這些特點，都嚴格限制在 SqlSession 生命週期範圍內。

### MyBatis 中如何指定使用哪一種 Executor 執行器？

注：我出的

答：在 MyBatis 配置文件中，可以指定默認的 `ExecutorType` 執行器類型，也可以手動給 `DefaultSqlSessionFactory` 的創建 SqlSession 的方法傳遞 `ExecutorType` 類型參數。

### MyBatis 是否可以映射 Enum 枚舉類？

注：我出的

答：MyBatis 可以映射枚舉類，不單可以映射枚舉類，MyBatis 可以映射任何對象到表的一列上。映射方式爲自定義一個 `TypeHandler` ，實現 `TypeHandler` 的 `setParameter()` 和 `getResult()` 接口方法。 `TypeHandler` 有兩個作用：

- 一是完成從 javaType 至 jdbcType 的轉換；
- 二是完成 jdbcType 至 javaType 的轉換，體現爲 `setParameter()` 和 `getResult()` 兩個方法，分別代表設置 sql 問號佔位符參數和獲取列查詢結果。

### MyBatis 映射文件中，如果 A 標籤通過 include 引用了 B 標籤的內容，請問，B 標籤能否定義在 A 標籤的後面，還是說必須定義在 A 標籤的前面？

注：我出的

答：雖然 MyBatis 解析 xml 映射文件是按照順序解析的，但是，被引用的 B 標籤依然可以定義在任何地方，MyBatis 都可以正確識別。

原理是，MyBatis 解析 A 標籤，發現 A 標籤引用了 B 標籤，但是 B 標籤尚未解析到，尚不存在，此時，MyBatis 會將 A 標籤標記爲未解析狀態，然後繼續解析餘下的標籤，包含 B 標籤，待所有標籤解析完畢，MyBatis 會重新解析那些被標記爲未解析的標籤，此時再解析 A 標籤時，B 標籤已經存在，A 標籤也就可以正常解析完成了。

### 簡述 MyBatis 的 xml 映射文件和 MyBatis 內部數據結構之間的映射關係？

注：我出的

答：MyBatis 將所有 xml 配置信息都封裝到 All-In-One 重量級對象 Configuration 內部。在 xml 映射文件中， `<parameterMap>` 標籤會被解析爲 `ParameterMap` 對象，其每個子元素會被解析爲 ParameterMapping 對象。 `<resultMap>` 標籤會被解析爲 `ResultMap` 對象，其每個子元素會被解析爲 `ResultMapping` 對象。每一個 `<select>、<insert>、<update>、<delete>` 標籤均會被解析爲 `MappedStatement` 對象，標籤內的 sql 會被解析爲 BoundSql 對象。

### 爲什麼說 MyBatis 是半自動 ORM 映射工具？它與全自動的區別在哪裏？

注：我出的

答：Hibernate 屬於全自動 ORM 映射工具，使用 Hibernate 查詢關聯對象或者關聯集合對象時，可以根據對象關係模型直接獲取，所以它是全自動的。而 MyBatis 在查詢關聯對象或關聯集合對象時，需要手動編寫 sql 來完成，所以，稱之爲半自動 ORM 映射工具。

面試題看似都很簡單，但是想要能正確回答上來，必定是研究過源碼且深入的人，而不是僅會使用的人或者用的很熟的人，以上所有面試題及其答案所涉及的內容，在我的 MyBatis 系列博客中都有詳細講解和原理分析。

<!-- @include: @article-footer.snippet.md -->

### 文章推薦

- [2W 字全面剖析 Mybatis 中的 9 種設計模式](https://juejin.cn/post/7273516671574687759)
- [從零開始實現一個 MyBatis 加解密插件](https://mp.weixin.qq.com/s/WUEAdFDwZsZ4EKO8ix0ijg)
- [MyBatis 最全使用指南](https://juejin.cn/post/7051910683264286750)
- [腦洞打開！第一次看到這樣使用 MyBatis 的，看得我一愣一愣的。](https://juejin.cn/post/7269390456530190376)
- [MyBatis 居然也有併發問題](https://juejin.cn/post/7264921613551730722)
