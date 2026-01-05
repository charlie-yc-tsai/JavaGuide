---
title: 經典算法思想總結（含LeetCode題目推薦）
category: 計算機基礎
tag:
  - 算法
head:
  - - meta
    - name: keywords
      content: 貪心,分治,回溯,動態規劃,二分,雙指針,算法思想,題目推薦
  - - meta
    - name: description
      content: 總結常見算法思想與解題模板，配合典型題目推薦，強調思維路徑與複雜度權衡，快速構建解題體系。
---

## 貪心算法

### 算法思想

貪心的本質是選擇每一階段的局部最優，從而達到全局最優。

### 一般解題步驟

- 將問題分解爲若干個子問題
- 找出適合的貪心策略
- 求解每一個子問題的最優解
- 將局部最優解堆疊成全局最優解

### LeetCode

455.分發餅乾：<https://leetcode.cn/problems/assign-cookies/>

121.買賣股票的最佳時機：<https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/>

122.買賣股票的最佳時機 II：<https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-ii/>

55.跳躍遊戲：<https://leetcode.cn/problems/jump-game/>

45.跳躍遊戲 II：<https://leetcode.cn/problems/jump-game-ii/>

## 動態規劃

### 算法思想

動態規劃中每一個狀態一定是由上一個狀態推導出來的，這一點就區分於貪心，貪心沒有狀態推導，而是從局部直接選最優的。

經典題目：01 揹包、完全揹包

### 一般解題步驟

- 確定 dp 數組（dp table）以及下標的含義
- 確定遞推公式
- dp 數組如何初始化
- 確定遍歷順序
- 舉例推導 dp 數組

### LeetCode

509.斐波那契數：<https://leetcode.cn/problems/fibonacci-number/>

746.使用最小花費爬樓梯：<https://leetcode.cn/problems/min-cost-climbing-stairs/>

416.分割等和子集：<https://leetcode.cn/problems/partition-equal-subset-sum/>

518.零錢兌換：<https://leetcode.cn/problems/coin-change-ii/>

647.迴文子串：<https://leetcode.cn/problems/palindromic-substrings/>

516.最長迴文子序列：<https://leetcode.cn/problems/longest-palindromic-subsequence/>

## 回溯算法

### 算法思想

回溯算法實際上一個類似枚舉的搜索嘗試過程，主要是在搜索嘗試過程中尋找問題的解，當發現已不滿足求解條

件時，就“回溯”返回，嘗試別的路徑。其本質就是窮舉。

經典題目：8 皇后

### 一般解題步驟

- 針對所給問題，定義問題的解空間，它至少包含問題的一個（最優）解。
- 確定易於搜索的解空間結構,使得能用回溯法方便地搜索整個解空間 。
- 以深度優先的方式搜索解空間，並且在搜索過程中用剪枝函數避免無效搜索。

### leetcode

77.組合：<https://leetcode.cn/problems/combinations/>

39.組合總和：<https://leetcode.cn/problems/combination-sum/>

40.組合總和 II：<https://leetcode.cn/problems/combination-sum-ii/>

78.子集：<https://leetcode.cn/problems/subsets/>

90.子集 II：<https://leetcode.cn/problems/subsets-ii/>

51.N 皇后：<https://leetcode.cn/problems/n-queens/>

## 分治算法

### 算法思想

將一個規模爲 N 的問題分解爲 K 個規模較小的子問題，這些子問題相互獨立且與原問題性質相同。求出子問題的解，就可得到原問題的解。

經典題目：二分查找、漢諾塔問題

### 一般解題步驟

- 將原問題分解爲若干個規模較小，相互獨立，與原問題形式相同的子問題；
- 若子問題規模較小而容易被解決則直接解，否則遞歸地解各個子問題
- 將各個子問題的解合併爲原問題的解。

### LeetCode

108.將有序數組轉換成二叉搜索數：<https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/>

148.排序列表：<https://leetcode.cn/problems/sort-list/>

23.合併 k 個升序鏈表：<https://leetcode.cn/problems/merge-k-sorted-lists/>
