# 介绍
本项目基于 Node.js 环境编写，所以只需要 Node.js 环境就可以运行

# 通过 docker 快速部署
项目配置了 Dockerfile，可以通过 Docker 快速构建镜像并部署
```
git clone https://github.com/zgq354/weibo-rss.git
cd weibo-rss
docker build .
docker images
（找到构建好的镜像的ID，后面的命令中的[CONTAINER ID]实际操作中需要替换为实际的镜像的ID）
docker run -p 3000:3000 -d --name weibo-rss --restart=always [CONTAINER ID]
```

# 手动部署
## Node.js 的安装
参考官网的 [安装文档](https://nodejs.org/en/download/package-manager/) 

假设你使用的是Ubuntu，可以通过这个方式安装：
  
```
curl -sL https://deb.nodesource.com/setup | sudo bash -
sudo apt-get install nodejs
```

Node.js 顺利安装好以后，终端运行 `node -v` 可以看到当前的 Node.js 版本。

## 程序的部署
定位到你需要部署程序的目录，用 Git 克隆本项目源代码
```
git clone https://github.com/zgq354/weibo-rss.git
```

切换到程序目录
```
cd weibo-rss
```

使用 npm 安装项目的依赖
```
npm install
```

至此，需要的文件已经准备好了。

## 程序的启动
在程序的实际部署中，需要使用进程管理器来保证程序的稳定运行，这里使用的是 PM2

PM2的安装
```
npm install pm2 -g
```

使用 PM2 启动程序
```
pm2 start bin/www
```

通过 `pm2 list` 可以查看应用的运行状态，可以通过 `pm2 stop` `pm2 restart` 停止或重启程序  
关于 pm2 的使用，可以参考 [这篇文档](http://expressjs.com/zh-cn/advanced/pm.html)

默认程序会监听服务器的 3000 端口，你也可以通过 Nginx 的 proxy_pass 指令配置请求转发，具体可以搜索相关教程，这里不再赘述

## 更新已有代码至最新版本
拉取最新代码
```
cd weibo-rss
git pull
```
找到应用的ID
```
pm2 list
```
假设这里看到的运行实例ID是0，请以实际为准  
重启应用
```
pm2 restart 0
```

