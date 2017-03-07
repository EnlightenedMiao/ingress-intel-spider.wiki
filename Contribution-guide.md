Welcome to the ingress-intel-spider wiki!

## 项目目的
本项目主要目的是监测日志，从他人的轨迹中获得更加节省时间的多重方案，结合现在的link情况，做出在有限时间内拿到最多AP的field

## 项目结构
本项目可以使用docker部署，使用 ``docker-compose`` 做应用编排,有如下应用

1. ingress-web 
使用``django``框架, 提供网页服务，同时也提供一个数据库的中间件，可以用来操作数据库，具体views和models暂时没有文档，可以看源码
2. ingress-mysql 
提供数据库， 使用了docker 的volume功能，数据默认挂载在启动用户的 mysql 目录下
3. ingress-phantomjs-worker
phantomjs 所写，用python调用命令行再调用phantomjs，刷新cookie专用，worker使用方法后期补充
4. ingress-rabbit
rabbitMQ , worker 使用的管道，用来传递参数和结果