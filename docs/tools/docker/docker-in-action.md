---
title: Docker實戰
category: 開發工具
tag:
  - Docker
head:
  - - meta
    - name: keywords
      content: Docker 實戰,鏡像構建,容器管理,環境一致性,部署,性能
  - - meta
    - name: description
      content: 通過實戰理解 Docker 的鏡像與容器管理，解決環境一致性與交付效率問題，提升開發測試部署的協同效率。
---

## Docker 介紹

開始之前，還是簡單介紹一下 Docker，更多 Docker 概念介紹可以看前一篇文章[Docker 核心概念總結](./docker-intro.md)。

### 什麼是 Docker？

說實話關於 Docker 是什麼並不太好說，下面我通過四點向你說明 Docker 到底是個什麼東西。

- Docker 是世界領先的軟件容器平臺，基於 **Go 語言** 進行開發實現。
- Docker 能夠自動執行重複性任務，例如搭建和配置開發環境，從而解放開發人員。
- 用戶可以方便地創建和使用容器，把自己的應用放入容器。容器還可以進行版本管理、複製、分享、修改，就像管理普通的代碼一樣。
- Docker 可以**對進程進行封裝隔離，屬於操作系統層面的虛擬化技術。** 由於隔離的進程獨立於宿主和其它的隔離的進程，因此也稱其爲容器。

官網地址：<https://www.docker.com/> 。

![認識容器](https://oss.javaguide.cn/github/javaguide/tools/docker/container.png)

### 爲什麼要用 Docker?

Docker 可以讓開發者打包他們的應用以及依賴包到一個輕量級、可移植的容器中，然後發佈到任何流行的 Linux 機器上，也可以實現虛擬化。

容器是完全使用沙箱機制，相互之間不會有任何接口（類似 iPhone 的 app），更重要的是容器性能開銷極低。

傳統的開發流程中，我們的項目通常需要使用 MySQL、Redis、FastDFS 等等環境，這些環境都是需要我們手動去進行下載並配置的，安裝配置流程極其複雜，而且不同系統下的操作也不一樣。

Docker 的出現完美地解決了這一問題，我們可以在容器中安裝 MySQL、Redis 等軟件環境，使得應用和環境架構分開，它的優勢在於：

1. 一致的運行環境，能夠更輕鬆地遷移
2. 對進程進行封裝隔離，容器與容器之間互不影響，更高效地利用系統資源
3. 可以通過鏡像複製多個一致的容器

另外，[《Docker 從入門到實踐》](https://yeasy.gitbook.io/docker_practice/introduction/why) 這本開源書籍中也已經給出了使用 Docker 的原因。

![](https://oss.javaguide.cn/github/javaguide/tools/docker/20210412220015698.png)

## Docker 的安裝

### Windows

接下來對 Docker 進行安裝，以 Windows 系統爲例，訪問 Docker 的官網：

![安裝 Docker](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-install-windows.png)

然後點擊`Get Started`：

![安裝 Docker](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-install-windows-download.png)

在此處點擊`Download for Windows`即可進行下載。

如果你的電腦是`Windows 10 64位專業版`的操作系統，則在安裝 Docker 之前需要開啓一下`Hyper-V`，開啓方式如下。打開控制面板，選擇程序：

![開啓 Hyper-V](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-windows-hyperv.png)

點擊`啓用或關閉Windows功能`：

![開啓 Hyper-V](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-windows-hyperv-enable.png)

勾選上`Hyper-V`，點擊確定即可：

![開啓 Hyper-V](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-windows-hyperv-check.png)

完成更改後需要重啓一下計算機。

開啓了`Hyper-V`後，我們就可以對 Docker 進行安裝了，打開安裝程序後，等待片刻點擊`Ok`即可：

![安裝 Docker](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-windows-hyperv-install.png)

安裝完成後，我們仍然需要重啓計算機，重啓後，若提示如下內容：

![安裝 Docker](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-windows-hyperv-wsl2.png)

它的意思是詢問我們是否使用 WSL2，這是基於 Windows 的一個 Linux 子系統，這裏我們取消即可，它就會使用我們之前勾選的`Hyper-V`虛擬機。

因爲是圖形界面的操作，這裏就不介紹 Docker Desktop 的具體用法了。

### Mac

直接使用 Homebrew 安裝即可

```shell
brew install --cask docker
```

### Linux

下面來看看 Linux 中如何安裝 Docker，這裏以 CentOS7 爲例。

在測試或開發環境中，Docker 官方爲了簡化安裝流程，提供了一套便捷的安裝腳本，執行這個腳本後就會自動地將一切準備工作做好，並且把 Docker 的穩定版本安裝在系統中。

```shell
curl -fsSL get.docker.com -o get-docker.sh
```

```shell
sh get-docker.sh --mirror Aliyun
```

安裝完成後直接啓動服務：

```shell
systemctl start docker
```

推薦設置開機自啓，執行指令：

```shell
systemctl enable docker
```

## Docker 中的幾個概念

在正式學習 Docker 之前，我們需要了解 Docker 中的幾個核心概念：

### 鏡像

鏡像就是一個只讀的模板，鏡像可以用來創建 Docker 容器，一個鏡像可以創建多個容器

### 容器

容器是用鏡像創建的運行實例，Docker 利用容器獨立運行一個或一組應用。它可以被啓動、開始、停止、刪除，每個容器都是相互隔離的、保證安全的平臺。 可以把容器看作是一個簡易的 Linux 環境和運行在其中的應用程序。容器的定義和鏡像幾乎一模一樣，也是一堆層的統一視角，唯一區別在於容器的最上面那一層是可讀可寫的

### 倉庫

倉庫是集中存放鏡像文件的場所。倉庫和倉庫註冊服務器是有區別的，倉庫註冊服務器上往往存放着多個倉庫，每個倉庫中又包含了多個鏡像，每個鏡像有不同的標籤。 倉庫分爲公開倉庫和私有倉庫兩種形式，最大的公開倉庫是 DockerHub，存放了數量龐大的鏡像供用戶下載，國內的公開倉庫有阿里雲、網易雲等

### 總結

通俗點說，一個鏡像就代表一個軟件；而基於某個鏡像運行就是生成一個程序實例，這個程序實例就是容器；而倉庫是用來存儲 Docker 中所有鏡像的。

其中倉庫又分爲遠程倉庫和本地倉庫，和 Maven 類似，倘若每次都從遠程下載依賴，則會大大降低效率，爲此，Maven 的策略是第一次訪問依賴時，將其下載到本地倉庫，第二次、第三次使用時直接用本地倉庫的依賴即可，Docker 的遠程倉庫和本地倉庫的作用也是類似的。

## Docker 初體驗

下面我們來對 Docker 進行一個初步的使用，這裏以下載一個 MySQL 的鏡像爲例`(在CentOS7下進行)`。

和 GitHub 一樣，Docker 也提供了一個 DockerHub 用於查詢各種鏡像的地址和安裝教程，爲此，我們先訪問 DockerHub：[https://hub.docker.com/](https://hub.docker.com/)

![DockerHub](https://oss.javaguide.cn/github/javaguide/tools/docker/dockerhub-com.png)

在左上角的搜索框中輸入`MySQL`並回車：

![DockerHub 搜索 MySQL](https://oss.javaguide.cn/github/javaguide/tools/docker/dockerhub-mysql.png)

可以看到相關 MySQL 的鏡像非常多，若右上角有`OFFICIAL IMAGE`標識，則說明是官方鏡像，所以我們點擊第一個 MySQL 鏡像：

![MySQL 官方鏡像](https://oss.javaguide.cn/github/javaguide/tools/docker/dockerhub-mysql-official-image.png)

右邊提供了下載 MySQL 鏡像的指令爲`docker pull MySQL`，但該指令始終會下載 MySQL 鏡像的最新版本。

若是想下載指定版本的鏡像，則點擊下面的`View Available Tags`：

![查看其他版本的 MySQL](https://oss.javaguide.cn/github/javaguide/tools/docker/dockerhub-mysql-view-available-tags.png)

這裏就可以看到各種版本的鏡像，右邊有下載的指令，所以若是想下載 5.7.32 版本的 MySQL 鏡像，則執行：

```shell
docker pull MySQL:5.7.32
```

然而下載鏡像的過程是非常慢的，所以我們需要配置一下鏡像源加速下載，訪問`阿里雲`官網，點擊控制檯：

![阿里雲鏡像加速](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-aliyun-mirror-admin.png)

然後點擊左上角的菜單，在彈窗的窗口中，將鼠標懸停在產品與服務上，並在右側搜索容器鏡像服務，最後點擊容器鏡像服務：

![阿里雲鏡像加速](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-aliyun-mirror-admin-accelerator.png)

點擊左側的鏡像加速器，並依次執行右側的配置指令即可。

```shell
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://679xpnpz.mirror.aliyuncs.com"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

## Docker 鏡像指令

Docker 需要頻繁地操作相關的鏡像，所以我們先來瞭解一下 Docker 中的鏡像指令。

若想查看 Docker 中當前擁有哪些鏡像，則可以使用 `docker images` 命令。

```shell
[root@izrcf5u3j3q8xaz ~]# docker images
REPOSITORY    TAG       IMAGE ID       CREATED         SIZE
MySQL         5.7.32    f07dfa83b528   11 days ago     448MB
tomcat        latest    feba8d001e3f   2 weeks ago     649MB
nginx         latest    ae2feff98a0c   2 weeks ago     133MB
hello-world   latest    bf756fb1ae65   12 months ago   13.3kB
```

其中`REPOSITORY`爲鏡像名，`TAG`爲版本標誌，`IMAGE ID`爲鏡像 id(唯一的)，`CREATED`爲創建時間，注意這個時間並不是我們將鏡像下載到 Docker 中的時間，而是鏡像創建者創建的時間，`SIZE`爲鏡像大小。

該指令能夠查詢指定鏡像名：

```shell
docker image MySQL
```

若如此做，則會查詢出 Docker 中的所有 MySQL 鏡像：

```shell
[root@izrcf5u3j3q8xaz ~]# docker images MySQL
REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
MySQL        5.6       0ebb5600241d   11 days ago     302MB
MySQL        5.7.32    f07dfa83b528   11 days ago     448MB
MySQL        5.5       d404d78aa797   20 months ago   205MB
```

該指令還能夠攜帶`-q`參數：`docker images -q` ， `-q`表示僅顯示鏡像的 id：

```shell
[root@izrcf5u3j3q8xaz ~]# docker images -q
0ebb5600241d
f07dfa83b528
feba8d001e3f
d404d78aa797
```

若是要下載鏡像，則使用：

```shell
docker pull MySQL:5.7
```

`docker pull`是固定的，後面寫上需要下載的鏡像名及版本標誌；若是不寫版本標誌，而是直接執行`docker pull MySQL`，則會下載鏡像的最新版本。

一般在下載鏡像前我們需要搜索一下鏡像有哪些版本才能對指定版本進行下載，使用指令：

```shell
docker search MySQL
```

![](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-search-mysql-terminal.png)

不過該指令只能查看 MySQL 相關的鏡像信息，而不能知道有哪些版本，若想知道版本，則只能這樣查詢：

```shell
docker search MySQL:5.5
```

若是查詢的版本不存在，則結果爲空：

![](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-search-mysql-404-terminal.png)

刪除鏡像使用指令：

```shell
docker image rm MySQL:5.5
```

若是不指定版本，則默認刪除的也是最新版本。

還可以通過指定鏡像 id 進行刪除：

```shell
docker image rm bf756fb1ae65
```

然而此時報錯了：

```shell
[root@izrcf5u3j3q8xaz ~]# docker image rm bf756fb1ae65
Error response from daemon: conflict: unable to delete bf756fb1ae65 (must be forced) - image is being used by stopped container d5b6c177c151
```

這是因爲要刪除的`hello-world`鏡像正在運行中，所以無法刪除鏡像，此時需要強制執行刪除：

```shell
docker image rm -f bf756fb1ae65
```

該指令會將鏡像和通過該鏡像執行的容器全部刪除，謹慎使用。

Docker 還提供了刪除鏡像的簡化版本：`docker rmi 鏡像名:版本標誌` 。

此時我們即可藉助`rmi`和`-q`進行一些聯合操作，比如現在想刪除所有的 MySQL 鏡像，那麼你需要查詢出 MySQL 鏡像的 id，並根據這些 id 一個一個地執行`docker rmi`進行刪除，但是現在，我們可以這樣：

```shell
docker rmi -f $(docker images MySQL -q)
```

首先通過`docker images MySQL -q`查詢出 MySQL 的所有鏡像 id，`-q`表示僅查詢 id，並將這些 id 作爲參數傳遞給`docker rmi -f`指令，這樣所有的 MySQL 鏡像就都被刪除了。

## Docker 容器指令

掌握了鏡像的相關指令之後，我們需要了解一下容器的指令，容器是基於鏡像的。

若需要通過鏡像運行一個容器，則使用：

```shell
docker run tomcat:8.0-jre8
```

當然了，運行的前提是你擁有這個鏡像，所以先下載鏡像：

```shell
docker pull tomcat:8.0-jre8
```

下載完成後就可以運行了，運行後查看一下當前運行的容器：`docker ps` 。

![](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-ps-terminal.png)

其中`CONTAINER_ID`爲容器的 id，`IMAGE`爲鏡像名，`COMMAND`爲容器內執行的命令，`CREATED`爲容器的創建時間，`STATUS`爲容器的狀態，`PORTS`爲容器內服務監聽的端口，`NAMES`爲容器的名稱。

通過該方式運行的 tomcat 是不能直接被外部訪問的，因爲容器具有隔離性，若是想直接通過 8080 端口訪問容器內部的 tomcat，則需要對宿主機端口與容器內的端口進行映射：

```shell
docker run -p 8080:8080 tomcat:8.0-jre8
```

解釋一下這兩個端口的作用(`8080:8080`)，第一個 8080 爲宿主機端口，第二個 8080 爲容器內的端口，外部訪問 8080 端口就會通過映射訪問容器內的 8080 端口。

此時外部就可以訪問 Tomcat 了：

![](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-run-tomact-8080.png)

若是這樣進行映射：

```shell
docker run -p 8088:8080 tomcat:8.0-jre8
```

則外部需訪問 8088 端口才能訪問 tomcat，需要注意的是，每次運行的容器都是相互獨立的，所以同時運行多個 tomcat 容器並不會產生端口的衝突。

容器還能夠以後臺的方式運行，這樣就不會佔用終端：

```shell
docker run -d -p 8080:8080 tomcat:8.0-jre8
```

啓動容器時默認會給容器一個名稱，但這個名稱其實是可以設置的，使用指令：

```shell
docker run -d -p 8080:8080 --name tomcat01 tomcat:8.0-jre8
```

此時的容器名稱即爲 tomcat01，容器名稱必須是唯一的。

再來引申一下`docker ps`中的幾個指令參數，比如`-a`：

```shell
docker ps -a
```

該參數會將運行和非運行的容器全部列舉出來。

`-q`參數將只查詢正在運行的容器 id：`docker ps -q` 。

```shell
[root@izrcf5u3j3q8xaz ~]# docker ps -q
f3aac8ee94a3
074bf575249b
1d557472a708
4421848ba294
```

若是組合使用，則查詢運行和非運行的所有容器 id：`docker ps -qa` 。

```shell
[root@izrcf5u3j3q8xaz ~]# docker ps -aq
f3aac8ee94a3
7f7b0e80c841
074bf575249b
a1e830bddc4c
1d557472a708
4421848ba294
b0440c0a219a
c2f5d78c5d1a
5831d1bab2a6
d5b6c177c151
```

接下來是容器的停止、重啓指令，因爲非常簡單，就不過多介紹了。

```shell
docker start c2f5d78c5d1a
```

通過該指令能夠將已經停止運行的容器運行起來，可以通過容器的 id 啓動，也可以通過容器的名稱啓動。

```shell
docker restart c2f5d78c5d1a
```

該指令能夠重啓指定的容器。

```shell
docker stop c2f5d78c5d1a
```

該指令能夠停止指定的容器。

```shell
docker kill c2f5d78c5d1a
```

該指令能夠直接殺死指定的容器。

以上指令都能夠通過容器的 id 和容器名稱兩種方式配合使用。

---

當容器被停止之後，容器雖然不再運行了，但仍然是存在的，若是想刪除它，則使用指令：

```shell
docker rm d5b6c177c151
```

需要注意的是容器的 id 無需全部寫出來，只需唯一標識即可。

若是想刪除正在運行的容器，則需要添加`-f`參數強制刪除：

```shell
docker rm -f d5b6c177c151
```

若是想刪除所有容器，則可以使用組合指令：

```shell
docker rm -f $(docker ps -qa)
```

先通過`docker ps -qa`查詢出所有容器的 id，然後通過`docker rm -f`進行刪除。

---

當容器以後臺的方式運行時，我們無法知曉容器的運行狀態，若此時需要查看容器的運行日誌，則使用指令：

```shell
docker logs 289cc00dc5ed
```

這樣的方式顯示的日誌並不是實時的，若是想實時顯示，需要使用`-f`參數：

```shell
docker logs -f 289cc00dc5ed
```

通過`-t`參數還能夠顯示日誌的時間戳，通常與`-f`參數聯合使用：

```shell
docker logs -ft 289cc00dc5ed
```

---

查看容器內運行了哪些進程，可以使用指令：

```shell
docker top 289cc00dc5ed
```

若是想與容器進行交互，則使用指令：

```shell
docker exec -it 289cc00dc5ed bash
```

此時終端將會進入容器內部，執行的指令都將在容器中生效，在容器內只能執行一些比較簡單的指令，如：ls、cd 等，若是想退出容器終端，重新回到 CentOS 中，則執行`exit`即可。

現在我們已經能夠進入容器終端執行相關操作了，那麼該如何向 tomcat 容器中部署一個項目呢？

```shell
docker cp ./test.html 289cc00dc5ed:/usr/local/tomcat/webapps
```

通過`docker cp`指令能夠將文件從 CentOS 複製到容器中，`./test.html`爲 CentOS 中的資源路徑，`289cc00dc5ed`爲容器 id，`/usr/local/tomcat/webapps`爲容器的資源路徑，此時`test.html`文件將會被複制到該路徑下。

```shell
[root@izrcf5u3j3q8xaz ~]# docker exec -it 289cc00dc5ed bash
root@289cc00dc5ed:/usr/local/tomcat# cd webapps
root@289cc00dc5ed:/usr/local/tomcat/webapps# ls
test.html
root@289cc00dc5ed:/usr/local/tomcat/webapps#
```

若是想將容器內的文件複製到 CentOS 中，則反過來寫即可：

```shell
docker cp 289cc00dc5ed:/usr/local/tomcat/webapps/test.html ./
```

所以現在若是想要部署項目，則先將項目上傳到 CentOS，然後將項目從 CentOS 複製到容器內，此時啓動容器即可。

---

雖然使用 Docker 啓動軟件環境非常簡單，但同時也面臨着一個問題，我們無法知曉容器內部具體的細節，比如監聽的端口、綁定的 ip 地址等等，好在這些 Docker 都幫我們想到了，只需使用指令：

```shell
docker inspect 923c969b0d91
```

![](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-inspect-terminal.png)

## Docker 數據卷

學習了容器的相關指令之後，我們來瞭解一下 Docker 中的數據卷，它能夠實現宿主機與容器之間的文件共享，它的好處在於我們對宿主機的文件進行修改將直接影響容器，而無需再將宿主機的文件再複製到容器中。

現在若是想將宿主機中`/opt/apps`目錄與容器中`webapps`目錄做一個數據卷，則應該這樣編寫指令：

```shell
docker run -d -p 8080:8080 --name tomcat01 -v /opt/apps:/usr/local/tomcat/webapps tomcat:8.0-jre8
```

然而此時訪問 tomcat 會發現無法訪問：

![](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-data-volume-webapp-8080.png)

這就說明我們的數據卷設置成功了，Docker 會將容器內的`webapps`目錄與`/opt/apps`目錄進行同步，而此時`/opt/apps`目錄是空的，導致`webapps`目錄也會變成空目錄，所以就訪問不到了。

此時我們只需向`/opt/apps`目錄下添加文件，就會使得`webapps`目錄也會擁有相同的文件，達到文件共享，測試一下：

```shell
[root@centos-7 opt]# cd apps/
[root@centos-7 apps]# vim test.html
[root@centos-7 apps]# ls
test.html
[root@centos-7 apps]# cat test.html
<h1>This is a test html!</h1>
```

在`/opt/apps`目錄下創建了一個 `test.html` 文件，那麼容器內的`webapps`目錄是否會有該文件呢？進入容器的終端：

```shell
[root@centos-7 apps]# docker exec -it tomcat01 bash
root@115155c08687:/usr/local/tomcat# cd webapps/
root@115155c08687:/usr/local/tomcat/webapps# ls
test.html
```

容器內確實已經有了該文件，那接下來我們編寫一個簡單的 Web 應用：

```java
public class HelloServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        resp.getWriter().println("Hello World!");
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        doGet(req,resp);
    }
}
```

這是一個非常簡單的 Servlet，我們將其打包上傳到`/opt/apps`中，那麼容器內肯定就會同步到該文件，此時進行訪問：

![](https://oss.javaguide.cn/github/javaguide/tools/docker/docker-data-volume-webapp-8080-hello-world.png)

這種方式設置的數據卷稱爲自定義數據卷，因爲數據卷的目錄是由我們自己設置的，Docker 還爲我們提供了另外一種設置數據卷的方式：

```shell
docker run -d -p 8080:8080 --name tomcat01 -v aa:/usr/local/tomcat/webapps tomcat:8.0-jre8
```

此時的`aa`並不是數據卷的目錄，而是數據卷的別名，Docker 會爲我們自動創建一個名爲`aa`的數據卷，並且會將容器內`webapps`目錄下的所有內容複製到數據卷中，該數據卷的位置在`/var/lib/docker/volumes`目錄下：

```shell
[root@centos-7 volumes]# pwd
/var/lib/docker/volumes
[root@centos-7 volumes]# cd aa/
[root@centos-7 aa]# ls
_data
[root@centos-7 aa]# cd _data/
[root@centos-7 _data]# ls
docs  examples  host-manager  manager  ROOT
```

此時我們只需修改該目錄的內容就能能夠影響到容器。

---

最後再介紹幾個容器和鏡像相關的指令：

```shell
docker commit -m "描述信息" -a "鏡像作者" tomcat01 my_tomcat:1.0
```

該指令能夠將容器打包成一個鏡像，此時查詢鏡像：

```shell
[root@centos-7 _data]# docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my_tomcat           1.0                 79ab047fade5        2 seconds ago       463MB
tomcat              8                   a041be4a5ba5        2 weeks ago         533MB
MySQL               latest              db2b37ec6181        2 months ago        545MB
```

若是想將鏡像備份出來，則可以使用指令：

```shell
docker save my_tomcat:1.0 -o my-tomcat-1.0.tar
```

```shell
[root@centos-7 ~]# docker save my_tomcat:1.0 -o my-tomcat-1.0.tar
[root@centos-7 ~]# ls
anaconda-ks.cfg  initial-setup-ks.cfg  公共  視頻  文檔  音樂
get-docker.sh    my-tomcat-1.0.tar     模板  圖片  下載  桌面
```

若是擁有`.tar`格式的鏡像，該如何將其加載到 Docker 中呢？執行指令：

```shell
docker load -i my-tomcat-1.0.tar
```

```shell
root@centos-7 ~]# docker load -i my-tomcat-1.0.tar
b28ef0b6fef8: Loading layer [==================================================>]  105.5MB/105.5MB
0b703c74a09c: Loading layer [==================================================>]  23.99MB/23.99MB
......
Loaded image: my_tomcat:1.0
[root@centos-7 ~]# docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my_tomcat           1.0                 79ab047fade5        7 minutes ago       463MB
```

<!-- @include: @article-footer.snippet.md -->
