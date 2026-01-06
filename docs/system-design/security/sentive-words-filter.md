---
title: 敏感詞過濾方案總結
category: 系統設計
tag:
  - 安全
---

系統需要對用戶輸入的文本進行敏感詞過濾如色情、政治、暴力相關的詞彙。

敏感詞過濾用的使用比較多的 **Trie 樹算法** 和 **DFA 算法**。

## 算法實現

### Trie 樹

**Trie 樹** 也稱爲字典樹、單詞查找樹，哈希樹的一種變種，通常被用於字符串匹配，用來解決在一組字符串集合中快速查找某個字符串的問題。像瀏覽器搜索的關鍵詞提示就可以基於 Trie 樹來做的。

![瀏覽器 Trie 樹效果展示](https://oss.javaguide.cn/github/javaguide/system-design/security/brower-trie.png)

假如我們的敏感詞庫中有以下敏感詞：

- 高清視頻
- 高清 CV
- 東京冷
- 東京熱

我們構造出來的敏感詞 Trie 樹就是下面這樣的：

![敏感詞 Trie 樹](https://oss.javaguide.cn/github/javaguide/system-design/security/sensitive-word-trie.png)

當我們要查找對應的字符串“東京熱”的話，我們會把這個字符串切割成單個的字符“東”、“京”、“熱”，然後我們從 Trie 樹的根節點開始匹配。

可以看出， **Trie 樹的核心原理其實很簡單，就是通過公共前綴來提高字符串匹配效率。**

[Apache Commons Collections](https://mvnrepository.com/artifact/org.apache.commons/commons-collections4) 這個庫中就有 Trie 樹實現：

![Apache Commons Collections 中的 Trie 樹實現](https://oss.javaguide.cn/github/javaguide/system-design/security/common-collections-trie.png)

```java
Trie<String, String> trie = new PatriciaTrie<>();
trie.put("Abigail", "student");
trie.put("Abi", "doctor");
trie.put("Annabel", "teacher");
trie.put("Christina", "student");
trie.put("Chris", "doctor");
Assertions.assertTrue(trie.containsKey("Abigail"));
assertEquals("{Abi=doctor, Abigail=student}", trie.prefixMap("Abi").toString());
assertEquals("{Chris=doctor, Christina=student}", trie.prefixMap("Chr").toString());
```

Trie 樹是一種利用空間換時間的數據結構，佔用的內存會比較大。也正是因爲這個原因，實際工程項目中都是使用的改進版 Trie 樹例如雙數組 Trie 樹（Double-Array Trie，DAT）。

DAT 的設計者是日本的 Aoe Jun-ichi，Mori Akira 和 Sato Takuya，他們在 1989 年發表了一篇論文[《An Efficient Implementation of Trie Structures》](https://www.co-ding.com/assets/pdf/dat.pdf)，詳細介紹了 DAT 的構造和應用，原作者寫的示例代碼地址：<https://github.com/komiya-atsushi/darts-java/blob/e2986a55e648296cc0a6244ae4a2e457cd89fb82/src/main/java/darts/DoubleArrayTrie.java>。相比較於 Trie 樹，DAT 的內存佔用極低，可以達到 Trie 樹內存的 1%左右。DAT 在中文分詞、自然語言處理、信息檢索等領域有廣泛的應用，是一種非常優秀的數據結構。

### AC 自動機

Aho-Corasick（AC）自動機是一種建立在 Trie 樹上的一種改進算法，是一種多模式匹配算法，由貝爾實驗室的研究人員 Alfred V. Aho 和 Margaret J.Corasick 發明。

AC 自動機算法使用 Trie 樹來存放模式串的前綴，通過失敗匹配指針（失配指針）來處理匹配失敗的跳轉。關於 AC 自動機的詳細介紹，可以查看這篇文章：[地鐵十分鐘 | AC 自動機](https://zhuanlan.zhihu.com/p/146369212)。

如果使用上面提到的 DAT 來表示 AC 自動機 ，就可以兼顧兩者的優點，得到一種高效的多模式匹配算法。Github 上已經有了開源 Java 實現版本：<https://github.com/hankcs/AhoCorasickDoubleArrayTrie> 。

### DFA

**DFA**（Deterministic Finite Automata)即確定有窮自動機，與之對應的是 NFA（Non-Deterministic Finite Automata，不確定有窮自動機)。

關於 DFA 的詳細介紹可以看這篇文章：[有窮自動機 DFA&NFA (學習筆記) - 小蝸牛的文章 - 知乎](https://zhuanlan.zhihu.com/p/30009083) 。

[Hutool](https://hutool.cn/docs/#/dfa/%E6%A6%82%E8%BF%B0) 提供了 DFA 算法的實現：

![Hutool 的 DFA 算法](https://oss.javaguide.cn/github/javaguide/system-design/security/hutool-dfa.png)

```java
WordTree wordTree = new WordTree();
wordTree.addWord("大");
wordTree.addWord("大憨憨");
wordTree.addWord("憨憨");
String text = "那人真是個大憨憨！";
// 獲得第一個匹配的關鍵字
String matchStr = wordTree.match(text);
System.out.println(matchStr);
// 標準匹配，匹配到最短關鍵詞，並跳過已經匹配的關鍵詞
List<String> matchStrList = wordTree.matchAll(text, -1, false, false);
System.out.println(matchStrList);
//匹配到最長關鍵詞，跳過已經匹配的關鍵詞
List<String> matchStrList2 = wordTree.matchAll(text, -1, false, true);
System.out.println(matchStrList2);
```

輸出：

```plain
大
[大, 憨憨]
[大, 大憨憨]
```

## 開源項目

- [ToolGood.Words](https://github.com/toolgood/ToolGood.Words)：一款高性能敏感詞(非法詞/髒字)檢測過濾組件，附帶繁體簡體互換，支持全角半角互換，漢字轉拼音，模糊搜索等功能。
- [sensitive-words-filter](https://github.com/hooj0/sensitive-words-filter)：敏感詞過濾項目，提供 TTMP、DFA、DAT、hash bucket、Tire 算法支持過濾。可以支持文本的高亮、過濾、判詞、替換的接口支持。

## 論文

- [一種敏感詞自動過濾管理系統](https://patents.google.com/patent/CN101964000B)
- [一種網絡遊戲中敏感詞過濾方法及系統](https://patents.google.com/patent/CN103714160A/zh)

<!-- @include: @article-footer.snippet.md -->
