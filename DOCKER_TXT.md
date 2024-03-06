# 安裝
參考官網 https://docs.docker.com/engine/install/

# 查看鏡像
> docker images

# 搜索鏡像
> docker search [名稱]:[版本]

# 下載鏡像
> docker pull [名稱]:[版本]

# 上傳鏡像
> docker push [名稱]:[鏡像標籤]

# 備份鏡像
> docker save [鏡像名稱]:[鏡像標籤] -o [備份名稱].tar

# 恢復鏡像
> docker loag -i [備份名稱].tar

# 刪除鏡像
> docker rmi [鏡像名稱]:[鏡像標籤]

# 強制刪除鏡像
> docker rmi -f [鏡像名稱]:[鏡像標籤]

# 查看鏡像歷史
> docker history [鏡像名稱]:[鏡像標籤]

# 查看鏡像訊息
> docker inspect [鏡像名稱]:[鏡像標籤]

# 重新命名鏡像名稱&標籤
> docker tag [鏡像名稱]:[鏡像標籤] [新鏡像名稱]:[鏡像標籤]

# 建立運行容器
> docker run -[參數] [鏡像名稱]:[鏡像標籤] 啟動命令

 ## 參數
>   -i		交互式
***

>   -t		終端
***

>   -d		後臺運行
***

>   -p		綁定連接埠	ex:-p [服務連接埠]:[容器連接埠] 
***

>   -v		映射文件	ex:-v [映射文件位置]:[容器文件位置]
***

>   -h		指定主機名	ex:-h [主機名]
***

>   --name	容器名		ex:--name [容器名]
***

>   --network	網路共享設定	ex:--network=[網路類型]
***

      ### 網路類型
>     		host		與主機共享網路
***

>     		container	共享其他容器網路命名空間
***

>     		none		無網路模式
***

>     		bridge		默認模式
***

>     		自訂義網路	自由創建橋接網路或者overlay網路
***


# 建立運行容器綁定服務連接埠實例
> docker run -itd -p [服務連接埠]:[容器連接埠] image:[服務名稱]

# 建立運行並映射參數
> docker run -itd -p [服務連接埠]:[容器連接埠] -v [映射文件位置]:[容器文件位置] image:[服務名稱]

# 進入容器終端
> docker run -it [鏡像名稱]:[鏡像標籤]

# 退出容器終端
> exit

# 查看正在運行的容器
> docker ps [-參數]
***

>   -a		所有容器
***

>   -q		只顯示容器ID
***


# 刪除容器
> docker rm [容器ID]

# 強制刪除容器
> docker rm -f [容器ID]

# 強制刪除所有容器
> docker rm -f $(docker ps -qa)

# 啟動容器
> docker start [容器ID]

# 停止容器
> docker stop [容器ID]

# 重啟容器
> docker restart [容器ID]

# 查看容器訊息
> docker inspect [容器ID]

# 連接容器啟動進程(上帝進程，退出容器會中斷)
> docker attach [容器ID]

# 連接容器啟動新進程
> docker exec -it [容器ID] /bin/bash

# 容器內服務前台運行參數
> [執行命令] -DFOREGROUND

# 建立容器網路
> docker network create --driver=[網路類型] [自訂名稱]
***

>   host		與主機共享網路
***

>   container	共享其他容器網路命名空間
***

>   none		無網路模式
***

>   bridge	默認模式
***

>   自訂義網路	自由創建橋接網路或者overlay網路
***


# 複製文件(上傳)
> docker cp [本機文件路徑] [容器ID]:[容器內路徑]

# 複製文件(下載)
> docker cp [容器ID]:[容器內路徑] [本機文件路徑]

# Harbor鏡像倉庫
## 依賴套件
> apt-get install docker-compose-plugin
> Harbor下載網址
> https://github.com/goharbor/harbor/releases
## 解壓
> tar -xf [Harbor壓縮檔位置] -C /usr/local/
## 私鑰生成
> cd /usr/local/barbor
> openssl genrsa -out [自定義路徑]/cert.key 2048
> openssl req -new -x509 -days 3650 -key [自定義路徑]/cert.key -out [自定義路徑]/cert.crt -subj "/C=[國家]/ST=[城市]/L=[所在地]/O=[公司名稱]/OU=[公司類型]/CN=[網域]"

## 複製範本文件
> cp harbor.yml.tmpl harbor.yml

## 修改配置
> vim harbor.yml

## 修改hostname(約第五行)
> hostname:reg.mydomain.com 改為 hostname:[主機名]

## 註釋掉http功能(約第八行http:)(第十行port:80)

## 修改證書(約第十七行 填入crt檔案路徑)(第十八行 填入key檔案路徑)

## 保存退出vim

## 運行./install.sh

## 修改docker鏡像下載地址
> vim /etc/docker/daemon.json
***

> {
***

> 	"registry-mirrors":[https://[主機名]:443]
***

> 	"insecure-registries":[https://[主機名]:443]
***

> }
***


## 修改hosts文件
> vim /etc/hosts
***

> [內部主機ip] harbor
***


## 重啟docker服務
> systemctl restart docker

## 登錄harbor
> docker login https://[主機名]:443

##預設帳號密碼
> Username:admin
***

> Password:Harbor12345
***


## image加入library庫
> docker tag image:[鏡像名稱] [主機名]:443/library/image:[鏡像名稱]

## 上傳鏡像
> docker push [主機名]:443/library/image:[鏡像名稱]

## 下載鏡像
> docker pull [主機名]:443/library/image:[鏡像名稱]

## harbor停止時啟動harbor方法
> cd /usr/local/harbor/
***

> docker compose start
***


# DockerFile文件方法
> FROM		基礎鏡像
***

> RUN		製作鏡像實執行的命令
***

> ADD		複製文件到鏡像(自動解壓)
***

> COPY		複製文件到鏡像(不解壓)
***

> EXPOSE		聲明開放埠口
***

> ENV		設置容器啟動後的環境變量
***

> WORKDIR		定義容器默認工作目錄

***
> CMD		容器啟動時執行的命令 ["","","" ]
***


# 創建範本VENV
> FROM	[image名稱]
***

> RUN	pip install virtualenv
***

> WORKDIR [app包目錄名]
***

> COPY	[複製app包名] ./
***

> ENV	VIRTUAL_ENV=[venv路徑]
***

> RUN	virtualenv $VIRTUAL_ENV
***

> ENV	PATH="$VIRTUAL_ENV/bin:$PATH"
***

> CMD	[執行指令]
***


# 創建範本
> FROM	[image名稱]
***

> WORKDIR [app包目錄名]
***

> COPY	[複製app包名] ./
***

> RUN	pip install --no-cache-dir -r requirements.txt

***
> CMD	[執行指令]

***

# 流程
## 建立基本網路分割
> docker network create --driver=bridge --subnet=[ip]/16 --gateway=[ip_gateway] [network_neme]
## 搜索IMAGE
> docker search [search_name]
## 推送IMAGE
> docker pull [image_name]
## DockerFile目錄結構
> d)dockerfile
***

>   ┐

***
>    d)App_File
***

>      ┐
***

>       d)App
***

>       f)requirements.txt
***

>    f)Dockerfile

***
## 創建Dockerfile
> FROM	[image_name]
***

> WORKDIR	[App_File]
***

> COPY	App_File ./
***

> RUN	pip install --no-cache-dir -r requirements.txt
***

> CMD	[執行指令]

***
## 執行build
> docker buile .
##　查看image
> docker images
## 修改image中REPOSITORY&TAG
> docker tag [image_id] [repository_name]:[tag_name]
## 查找network
> docker network ls
## 查看network資訊
> docker network inspect [network_name]
## 查看image
> docker images
## 創建執行container
> docker run --net [network_neme] -p [in_port]:[out_port] name [container_name] -d [image_name]
## 查看container分配IP
> docker container inspect [container_id]
##創建執行MYSQL container
> docker run -p [port_in]:[port_out] --net [network_name] --ip [ip] --name [name] -e MYSQL_USER="user_name" -e MYSQL_ROOT_PASSWORD=[root_password] -d [mysql_image]


