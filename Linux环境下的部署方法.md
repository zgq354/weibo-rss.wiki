# 介绍
本程序基于 Node.js 环境编写，所以只要服务器有 Node.js 环境就可以运行本程序；  
通过 Docker 容器方式可以更方便的完成部署工作。

这里介绍 3 种部署方式，任选其一即可  
1. 手动构建 Docker 镜像部署
2. 通过 Docker Compose 一键构建并启动
3. 不依赖 Docker 直接安装 Node.js 环境部署

# 手动构建 Docker 镜像部署
项目配置了 Dockerfile，我们可以通过 Docker 快速构建镜像并部署。

安装 Docker CE（参考 [Install Docker | Docker Documentation](https://docs.docker.com/v17.09/engine/installation/)）：
```
curl https://get.docker.io/ | sh
```

克隆代码，构建镜像：  
```
git clone https://github.com/zgq354/weibo-rss.git
cd weibo-rss
docker build .
```

然后运行 `docker images` 命令，找到刚刚构建好的镜像的ID。  
后面的命令中的 `[CONTAINER ID]` 在实际操作中需要替换为实际的镜像的ID。

```
docker run -p 3000:3000 -d --name weibo-rss --restart=always [CONTAINER ID]
```

若需要更新仓库最新的代码，在重新 Build 一个新的 Docker 镜像之后，需要 stop 并且删除原本建立的 Docker 容器，再创建一个新版本的容器，大致命令如下：

首先获得旧版容器的 [CONTAINER ID]：
```
docker images
```

```
cd weibo-rss
git pull
docker build .
docker stop [旧CONTAINER ID]
docker rm [旧CONTAINER ID]
```

然后同样的方法，通过 `docker images` 获取新建容器的 ID：
```
docker run -p 3000:3000 -d --name weibo-rss --restart=always [新CONTAINER ID]
```


# 使用 Docker Compose 一键部署
上方手动构建 Docker 镜像的方式还需要手动指定 container ID，稍显麻烦。实际上通过 Docker Compose 这个容器编排工具，我们可以把构建镜像，启动 Docker 镜像的过程完全交给计算机，更快更准确地完成部署任务，项目也配置了一个默认的 `docker-compose.yml` 方便使用。

安装 Docker CE（参考 [Install Docker | Docker Documentation](https://docs.docker.com/v17.09/engine/installation/)）：
```
curl https://get.docker.io/ | sh
```

装好 Docker 以后，再安装 Docker Compose （参考 [Install Docker Compose | Docker Documentation](https://docs.docker.com/compose/install/#prerequisites)）  

下载 Docker Compose：
```
sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
```

赋予 docker-compose 可执行权限：
```
sudo chmod +x /usr/local/bin/docker-compose
```

接下来进入程序的根目录，这里与 Docker 的使用方式一样：
```
git clone https://github.com/zgq354/weibo-rss.git
cd weibo-rss
```

一键构建和启动( `-d` 参数代表作为daemon后台运行)
```
docker-compose up -d
```

需要停止容器时，可使用 `docker-compose stop`，其它命令请参考官方文档：

若需要更新到最新代码，可以参照下方步骤：
```
cd weibo-rss
git pull
docker-compose up -d --build
```
git pull 为拉取最新代码，`docker-compose` 命令的 `--build` 参数代表重新构建容器。


# 不依赖 Docker 容器环境手动部署
## Node.js 的安装
参考官网的 [安装文档](https://nodejs.org/en/download/package-manager/)。

假设你使用的是Ubuntu，可以通过这个方式安装：
  
```
curl -sL https://deb.nodesource.com/setup_8.x | sudo bash -
sudo apt-get install nodejs
```

Node.js 顺利安装好以后，终端运行 `node -v` 可以看到当前的 Node.js 版本。

## 程序的部署
定位到你需要部署程序的目录，用 Git 克隆本项目源代码：
```
git clone https://github.com/zgq354/weibo-rss.git
```

切换到程序目录：
```
cd weibo-rss
```

使用 npm 安装项目的依赖：
```
npm install
```

至此，需要的文件已经准备好了。

## 程序的启动
在程序的实际部署中，需要使用进程管理器来保障程序的稳定运行，这里使用的是 PM2。

PM2的安装：
```
npm install pm2 -g
```

使用 PM2 启动程序（需要先切到 weibo-rss 目录）：
```
pm2 start bin/www
```

通过 `pm2 list` 可以查看应用的运行状态，可以通过 `pm2 stop` `pm2 restart` 停止或重启程序。  
关于 pm2 的使用，可以参考 [这篇文档](http://expressjs.com/zh-cn/advanced/pm.html)。

默认程序会监听服务器的 3000 端口，你也可以通过 Nginx 的 proxy_pass 指令配置请求转发，大致的server配置如下：

```
server {
    listen 80;
    server_name weibo-rss.com;

    location / {
        proxy_pass http://127.0.0.1:3000/;
    }
}
```

更具体的内容可以搜索相关教程和文档，这里不再赘述。

## 更新已有代码至最新版本
进入 weibo-rss 目录，用 Git 拉取最新代码：
```
cd weibo-rss
git pull
```
在 PM2 找到应用实例的ID：
```
pm2 list
```
假设这里看到的运行实例ID是0，请以实际为准。  
重启应用：
```
pm2 restart 0
```
