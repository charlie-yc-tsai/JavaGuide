---
title: Github實用小技巧總結
category: 開發工具
tag:
  - Git
head:
  - - meta
    - name: keywords
      content: Github 技巧,個人主頁,README,統計信息,開源貢獻,簡歷
  - - meta
    - name: description
      content: 彙總 Github 的高效使用技巧，包括個性化主頁、自動簡歷與統計展示，提升個人品牌與開源協作體驗。
---

我使用 Github 已經有 6 年多了，今天毫無保留地把自己覺得比較有用的 Github 小技巧送給關注 JavaGuide 的各位小夥伴。

## 一鍵生成 Github 簡歷 & Github 年報

通過 [https://resume.github.io/](https://resume.github.io/) 這個網站你可以一鍵生成一個在線的 Github 簡歷。

當時我參加的校招的時候，個人信息那裏就放了一個在線的 Github 簡歷。我覺得這樣會讓面試官感覺你是一個內行，會提高一些印象分。

但是，如果你的 Github 沒有什麼項目的話還是不要放在簡歷裏面了。生成後的效果如下圖所示。

![Github簡歷](https://oss.javaguide.cn/2020-11/image-20201108192205620.png)

通過 <https://www.githubtrends.io/wrapped> 這個網站，你可以生成一份 Github 個人年報，這個年報會列舉出你在這一年的項目貢獻情況、最常使用的編程語言、詳細的貢獻信息。

![](https://oss.javaguide.cn/github/dootask/image-20211226144607457.png)

## 個性化 Github 首頁

Github 目前支持在個人主頁自定義展示一些內容。展示效果如下圖所示。

![個性化首頁展示效果](https://oss.javaguide.cn/java-guide-blog/image-20210616221212259.png)

想要做到這樣非常簡單，你只需要創建一個和你的 Github 賬戶同名的倉庫，然後自定義`README.md`的內容即可。

展示在你主頁的自定義內容就是`README.md`的內容（_不會 Markdown 語法的小夥伴自行面壁 5 分鐘_）。

![創建一個和你的Github賬戶同名的倉庫](https://oss.javaguide.cn/java-guide-blog/image-20201107110309341.png)

這個也是可以玩出花來的！比如說：通過 [github-readme-stats](https://hellogithub.com/periodical/statistics/click/?target=https://github.com/anuraghazra/github-readme-stats) 這個開源項目，你可以 README 中展示動態生成的 GitHub 統計信息。展示效果如下圖所示。

![通過github-readme-stats動態生成GitHub統計信息 ](https://oss.javaguide.cn/java-guide-blog/image-20210616221312426.png)

關於個性化首頁這個就不多提了，感興趣的小夥伴自行研究一下。

## 自定義項目徽章

你在 Github 上看到的項目徽章都是通過 [https://shields.io/](https://shields.io/) 這個網站生成的。我的 JavaGuide 這個項目的徽章如下圖所示。

![項目徽章](https://oss.javaguide.cn/2020-11/image-20201107143136559.png)

並且，你不光可以生成靜態徽章，shield.io 還可以動態讀取你項目的狀態並生成對應的徽章。

![自定義項目徽章](https://oss.javaguide.cn/2020-11/image-20201107143502356.png)

生成的描述項目狀態的徽章效果如下圖所示。

![描述項目狀態的徽章](https://oss.javaguide.cn/2020-11/image-20201107143752642.png)

## 自動爲項目添加貢獻情況圖標

通過 repobeats 這個工具可以爲 Github 項目添加如下圖所示的項目貢獻基本情況圖表，挺不錯的 👍

![](https://oss.javaguide.cn/github/dootask/repobeats.png)

地址：<https://repobeats.axiom.co/> 。

## Github 表情

![Github表情](https://oss.javaguide.cn/2020-11/image-20201107162254582.png)

如果你想要在 Github 使用表情的話，可以在這裏找找：[www.webfx.com/tools/emoji-cheat-sheet/](https://www.webfx.com/tools/emoji-cheat-sheet/)。

![在線Github表情](https://oss.javaguide.cn/2020-11/image-20201107162432941.png)

## 高效閱讀 Github 項目的源代碼

Github 前段時間推出的 Codespaces 可以提供類似 VS Code 的在線 IDE，不過目前還沒有完全開發使用。

簡單介紹幾種我最常用的閱讀 Github 項目源代碼的方式。

### Chrome 插件 Octotree

這個已經老生常談了，是我最喜歡的一種方式。使用了 Octotree 之後網頁側邊欄會按照樹形結構展示項目，爲我們帶來 IDE 般的閱讀源代碼的感受。

![Chrome插件Octotree](https://oss.javaguide.cn/2020-11/image-20201107144944798.png)

### Chrome 插件 SourceGraph

我不想將項目 clone 到本地的時候一般就會使用這種方式來閱讀項目源代碼。SourceGraph 不僅可以讓我們在 Github 優雅的查看代碼，它還支持一些騷操作，比如：類之間的跳轉、代碼搜索等功能。

當你下載了這個插件之後，你的項目主頁會多出一個小圖標如下圖所示。點擊這個小圖標即可在線閱讀項目源代碼。

![](https://oss.javaguide.cn/2020-11/image-20201107145749659.png)

使用 SourceGraph 閱讀代碼的就像下面這樣，同樣是樹形結構展示代碼，但是我個人感覺沒有 Octotree 的手感舒服。不過，SourceGraph 內置了很多插件，而且還支持類之間的跳轉！

![](https://oss.javaguide.cn/2020-11/image-20201107150307314.png)

### 克隆項目到本地

先把項目克隆到本地，然後使用自己喜歡的 IDE 來閱讀。可以說是最酸爽的方式了！

如果你想要深入瞭解某個項目的話，首選這種方式。一個`git clone` 就完事了。

## 擴展 Github 的功能

**Enhanced GitHub** 可以讓你的 Github 更好用。這個 Chrome 插件可以可視化你的 Github 倉庫大小，每個文件的大小並且可以讓你快速下載單個文件。

![](https://oss.javaguide.cn/2020-11/image-20201107160817672.png)

## 自動爲 Markdown 文件生成目錄

如果你想爲 Github 上的 Markdown 文件生成目錄的話，通過 VS Code 的 **Markdown Preview Enhanced** 這個插件就可以了。

生成的目錄效果如下圖所示。你直接點擊目錄中的鏈接即可跳轉到文章對應的位置，可以優化閱讀體驗。

![](<https://oss.javaguide.cn/2020-11/iShot2020-11-07%2016.14.14%20(1).png>)

不過，目前 Github 已經自動爲 Markdown 文件生成了目錄，只是需要通過點擊的方式才能顯示出來。

![](https://oss.javaguide.cn/github/cosy/image-20211227093215005.png)

## 善用 Github Explore

其實，Github 自帶的 Explore 是一個非常強大且好用的功能。不過，據我觀察，國內很多 Github 用戶都不知道這個到底是幹啥的。

簡單來說，Github Explore 可以爲你帶來下面這些服務：

1. 可以根據你的個人興趣爲你推薦項目；
2. Githunb Topics 按照類別/話題將一些項目進行了分類彙總。比如 [Data visualization](https://github.com/topics/data-visualization) 彙總了數據可視化相關的一些開源項目，[Awesome Lists](https://github.com/topics/awesome) 彙總了 Awesome 系列的倉庫；
3. 通過 Github Trending 我們可以看到最近比較熱門的一些開源項目，我們可以按照語言類型以及時間維度對項目進行篩選；
4. Github Collections 類似一個收藏夾集合。比如 [Teaching materials for computational social science](https://github.com/collections/teaching-computational-social-science) 這個收藏夾就彙總了計算機課程相關的開源資源，[Learn to Code](https://github.com/collections/learn-to-code) 這個收藏夾就彙總了對你學習編程有幫助的一些倉庫；
5. ……

![](https://oss.javaguide.cn/github/javaguide/github-explore.png)

## GitHub Actions 很強大

你可以簡單地將 GitHub Actions 理解爲 Github 自帶的 CI/CD ，通過 GitHub Actions 你可以直接在 GitHub 構建、測試和部署代碼，你還可以對代碼進行審查、管理 API、分析項目依賴項。總之，GitHub Actions 可以自動化地幫你完成很多事情。

關於 GitHub Actions 的詳細介紹，推薦看一下阮一峯老師寫的 [GitHub Actions 入門教程](https://www.ruanyifeng.com/blog/2019/09/getting-started-with-github-actions.html) 。

GitHub Actions 有一個官方市場，上面有非常多別人提交的 Actions ，你可以直接拿來使用。

![](https://oss.javaguide.cn/github/javaguide/image-20211227100147433.png)

## 後記

這一篇文章，我毫無保留地把自己這些年總結的 Github 小技巧分享了出來，真心希望對大家有幫助，真心希望大家一定要利用好 Github 這個專屬程序員的寶藏。

另外，這篇文章中，我並沒有提到 Github 搜索技巧。在我看來，Github 搜索技巧不必要記網上那些文章說的各種命令啥的，真沒啥卵用。你會發現你用的最多的還是關鍵字搜索以及 Github 自帶的篩選功能。

<!-- @include: @article-footer.snippet.md -->
