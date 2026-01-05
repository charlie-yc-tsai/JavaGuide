---
title: 樹
category: 計算機基礎
tag:
  - 數據結構
head:
  - - meta
    - name: keywords
      content: 樹,二叉樹,二叉搜索樹,平衡樹,遍歷,前序,中序,後序,層序,高度,深度
  - - meta
    - name: description
      content: 系統講解樹與二叉樹的核心概念與遍歷方法，結合高度/深度等指標，夯實數據結構基礎與算法思維。
---

樹就是一種類似現實生活中的樹的數據結構（倒置的樹）。任何一顆非空樹只有一個根節點。

一棵樹具有以下特點：

1. 一棵樹中的任意兩個結點有且僅有唯一的一條路徑連通。
2. 一棵樹如果有 n 個結點，那麼它一定恰好有 n-1 條邊。
3. 一棵樹不包含迴路。

下圖就是一顆樹，並且是一顆二叉樹。

![二叉樹](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/%E4%BA%8C%E5%8F%89%E6%A0%91-2.png)

如上圖所示，通過上面這張圖說明一下樹中的常用概念：

- **節點**：樹中的每個元素都可以統稱爲節點。
- **根節點**：頂層節點或者說沒有父節點的節點。上圖中 A 節點就是根節點。
- **父節點**：若一個節點含有子節點，則這個節點稱爲其子節點的父節點。上圖中的 B 節點是 D 節點、E 節點的父節點。
- **子節點**：一個節點含有的子樹的根節點稱爲該節點的子節點。上圖中 D 節點、E 節點是 B 節點的子節點。
- **兄弟節點**：具有相同父節點的節點互稱爲兄弟節點。上圖中 D 節點、E 節點的共同父節點是 B 節點，故 D 和 E 爲兄弟節點。
- **葉子節點**：沒有子節點的節點。上圖中的 D、F、H、I 都是葉子節點。
- **節點的高度**：該節點到葉子節點的最長路徑所包含的邊數。
- **節點的深度**：根節點到該節點的路徑所包含的邊數
- **節點的層數**：節點的深度+1。
- **樹的高度**：根節點的高度。

> 關於樹的深度和高度的定義可以看 stackoverflow 上的這個問題：[What is the difference between tree depth and height?](https://stackoverflow.com/questions/2603692/what-is-the-difference-between-tree-depth-and-height) 。

## 二叉樹的分類

**二叉樹**（Binary tree）是每個節點最多隻有兩個分支（即不存在分支度大於 2 的節點）的樹結構。

**二叉樹** 的分支通常被稱作“**左子樹**”或“**右子樹**”。並且，**二叉樹** 的分支具有左右次序，不能隨意顛倒。

**二叉樹** 的第 i 層至多擁有 `2^(i-1)` 個節點，深度爲 k 的二叉樹至多總共有 `2^(k+1)-1` 個節點（滿二叉樹的情況），至少有 2^(k) 個節點（關於節點的深度的定義國內爭議比較多，我個人比較認可維基百科對[節點深度的定義](<https://zh.wikipedia.org/wiki/%E6%A0%91_(%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84)#/%E6%9C%AF%E8%AF%AD>)）。

![危機百科對節點深度的定義](https://oss.javaguide.cn/github/javaguide/image-20220119112736158.png)

### 滿二叉樹

一個二叉樹，如果每一個層的結點數都達到最大值，則這個二叉樹就是 **滿二叉樹**。也就是說，如果一個二叉樹的層數爲 K，且結點總數是(2^k) -1 ，則它就是 **滿二叉樹**。如下圖所示：

![滿二叉樹](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/full-binary-tree.png)

### 完全二叉樹

除最後一層外，若其餘層都是滿的，並且最後一層是滿的或者是在右邊缺少連續若干節點，則這個二叉樹就是 **完全二叉樹** 。

大家可以想象爲一棵樹從根結點開始擴展，擴展完左子節點才能開始擴展右子節點，每擴展完一層，才能繼續擴展下一層。如下圖所示：

![完全二叉樹](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/complete-binary-tree.png)

完全二叉樹有一個很好的性質：**父結點和子節點的序號有着對應關係。**

細心的小夥伴可能發現了，當根節點的值爲 1 的情況下，若父結點的序號是 i，那麼左子節點的序號就是 2i，右子節點的序號是 2i+1。這個性質使得完全二叉樹利用數組存儲時可以極大地節省空間，以及利用序號找到某個節點的父結點和子節點，後續二叉樹的存儲會詳細介紹。

### 平衡二叉樹

**平衡二叉樹** 是一棵二叉排序樹，且具有以下性質：

1. 可以是一棵空樹
2. 如果不是空樹，它的左右兩個子樹的高度差的絕對值不超過 1，並且左右兩個子樹都是一棵平衡二叉樹。

平衡二叉樹的常用實現方法有 **紅黑樹**、**AVL 樹**、**替罪羊樹**、**加權平衡樹**、**伸展樹** 等。

在給大家展示平衡二叉樹之前，先給大家看一棵樹：

![斜樹](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/oblique-tree.png)

**你管這玩意兒叫樹？？？**

沒錯，這玩意兒還真叫樹，只不過這棵樹已經退化爲一個鏈表了，我們管它叫 **斜樹**。

**如果這樣，那我爲啥不直接用鏈表呢?**

誰說不是呢？

二叉樹相比於鏈表，由於父子節點以及兄弟節點之間往往具有某種特殊的關係，這種關係使得我們在樹中對數據進行**搜索**和**修改**時，相對於鏈表更加快捷便利。

但是，如果二叉樹退化爲一個鏈表了，那麼那麼樹所具有的優秀性質就難以表現出來，效率也會大打折，爲了避免這樣的情況，我們希望每個做 “家長”（父結點） 的，都 **一碗水端平**，分給左兒子和分給右兒子的儘可能一樣多，相差最多不超過一層，如下圖所示：

![平衡二叉樹](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/balanced-binary-tree.png)

## 二叉樹的存儲

二叉樹的存儲主要分爲 **鏈式存儲** 和 **順序存儲** 兩種：

### 鏈式存儲

和鏈表類似，二叉樹的鏈式存儲依靠指針將各個節點串聯起來，不需要連續的存儲空間。

每個節點包括三個屬性：

- 數據 data。data 不一定是單一的數據，根據不同情況，可以是多個具有不同類型的數據。
- 左節點指針 left
- 右節點指針 right。

可是 JAVA 沒有指針啊！

那就直接引用對象唄（別問我對象哪裏找）

![鏈式存儲二叉樹](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/chain-store-binary-tree.png)

### 順序存儲

順序存儲就是利用數組進行存儲，數組中的每一個位置僅存儲節點的 data，不存儲左右子節點的指針，子節點的索引通過數組下標完成。根結點的序號爲 1，對於每個節點 Node，假設它存儲在數組中下標爲 i 的位置，那麼它的左子節點就存儲在 2i 的位置，它的右子節點存儲在下標爲 2i+1 的位置。

一棵完全二叉樹的數組順序存儲如下圖所示：

![完全二叉樹的數組順序存儲](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/sequential-storage.png)

大家可以試着填寫一下存儲如下二叉樹的數組，比較一下和完全二叉樹的順序存儲有何區別：

![非完全二叉樹的數組順序存儲](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/sequential-storage2.png)

可以看到，如果我們要存儲的二叉樹不是完全二叉樹，在數組中就會出現空隙，導致內存利用率降低

## 二叉樹的遍歷

### 先序遍歷

![先序遍歷](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/preorder-traversal.png)

二叉樹的先序遍歷，就是先輸出根結點，再遍歷左子樹，最後遍歷右子樹，遍歷左子樹和右子樹的時候，同樣遵循先序遍歷的規則，也就是說，我們可以遞歸實現先序遍歷。

代碼如下：

```java
public void preOrder(TreeNode root){
	if(root == null){
		return;
	}
	system.out.println(root.data);
	preOrder(root.left);
	preOrder(root.right);
}
```

### 中序遍歷

![中序遍歷](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/inorder-traversal.png)

二叉樹的中序遍歷，就是先遞歸中序遍歷左子樹，再輸出根結點的值，再遞歸中序遍歷右子樹，大家可以想象成一巴掌把樹壓扁，父結點被拍到了左子節點和右子節點的中間，如下圖所示：

![中序遍歷](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/inorder-traversal2.png)

代碼如下：

```java
public void inOrder(TreeNode root){
	if(root == null){
		return;
	}
	inOrder(root.left);
	system.out.println(root.data);
	inOrder(root.right);
}
```

### 後序遍歷

![後序遍歷](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/postorder-traversal.png)

二叉樹的後序遍歷，就是先遞歸後序遍歷左子樹，再遞歸後序遍歷右子樹，最後輸出根結點的值

代碼如下：

```java
public void postOrder(TreeNode root){
	if(root == null){
		return;
	}
 postOrder(root.left);
	postOrder(root.right);
	system.out.println(root.data);
}
```

<!-- @include: @article-footer.snippet.md -->
