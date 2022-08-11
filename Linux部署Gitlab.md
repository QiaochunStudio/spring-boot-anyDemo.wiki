# Linux部署Gitlab

## 1.拉取镜像

```bash
docker pull gitlab/gitlab-ce
```

## 2.运行如下命令来启动Gitlab

> 需要注意的是我们的Gitlab的http服务运行在宿主机的1080端口上，这里我们将Gitlab的配置，日志以及数据目录映射到了宿主机的指定文件夹下，防止我们在重新创建容器后丢失数据。



```bash
docker run --detach \
  --publish 10443:443 --publish 8081:80 --publish 1022:22 \
  --name gitlab \
  --restart always \
  --volume /mydata/gitlab/config:/etc/gitlab \
  --volume /mydata/gitlab/logs:/var/log/gitlab \
  --volume /mydata/gitlab/data:/var/opt/gitlab \
  gitlab/gitlab-ce:latest
```

> 

## 3.访问Gitlab

- 访问地址：http://192.168.1.219:8081/
- 由于Gitlab启动比较慢，需要耐心等待10分钟左右，如果Gitlab没有启动完成访问，会出现如下错误

![image-20220803140948597](https://user-images.githubusercontent.com/76513734/184071167-3b9310fd-1553-40b5-9fdb-f0f472a0b1a2.png)

等几分钟后继续访问该地址 

第一次输入你的账号密码

![image-20220803141014042](https://user-images.githubusercontent.com/76513734/184071212-ce8e58a9-795a-4156-ae07-a03b54d43c69.png)

## 4.查看gitlab初始账号密码

进入容器

```dockerfile
docker exec -it gitlab /bin/bash
```

执行

```
vi  /etc/gitlab/initial_root_password
```

![image-20220803142924037](https://user-images.githubusercontent.com/76513734/184071256-08395214-7f80-490c-96cc-3f97bd83710d.png)

默认账号是root  密码输入上面那个即可登录

## 5.改下密码

![image-20220803143158128](https://user-images.githubusercontent.com/76513734/184071262-eb44d792-fb5f-4930-bb9d-304c034c1f92.png)

​	

## 6.设置中文

![image-20220803143931344](https://user-images.githubusercontent.com/76513734/184071269-816a9883-312b-4d41-9fc3-256259bef4bf.png)

新建好项目，这个改为你的ip+端口

![image-20220803145008521](https://user-images.githubusercontent.com/76513734/184071276-8d3ff8b8-d3c7-485e-a29d-1686bc9afe29.png)



## 7.linux安装maven

这里选择的是wget安装

```
查看以前maven的地址：

https://archive.apache.org/dist/maven/maven-3
```



直接wget安装

```
wget https://archive.apache.org/dist/maven/maven-3/3.8.1/binaries/apache-maven-3.8.1-bin.tar.gz
```



解压

```
tar -zxvf  apache-maven-3.8.1-bin.tar.gz
```



新建localMaven

![image-20220805112351547](https://user-images.githubusercontent.com/76513734/184071324-44b2396e-8f71-46f0-b3e3-7e4486d15318.png)

在conf/setting.xml中修改本地仓库路径

![image-20220805112623382](https://user-images.githubusercontent.com/76513734/184071333-dfcdfc0f-23e9-4071-b202-1f76a67300a8.png)

修改环境变量

```
vi /etc/profile
```

添加一下内容

```
MAVEN_HOME=/opt/maven/apache-maven-3.8.1
PATH=$MAVEN_HOME/bin:$PATH
export MAVEN_HOME PATH
```

/usr/local/apache-maven-3.8.1

立即生效

```
source /etc/profile
```

测试

```
mvn -version
```
![image-20220805113141996](https://user-images.githubusercontent.com/76513734/184071345-4b208e23-a11c-4840-960c-2a1a048739fb.png)



## 8.问题

通过 gitlab 容器创建了一个项目，想 clone 到本地，结果发现项目的 IP 地址是一串数字



![image-20220804113352287](https://user-images.githubusercontent.com/76513734/184071365-38c3e091-8379-4453-a436-79461940fb55.png)



解决方案：

首先，先看我docker容器启动时候的映射

```
docker run --detach \
  --publish 10443:443 --publish 8081:80 --publish 1022:22 \
  --name gitlab \
  --restart always \
  --volume /mydata/gitlab/config:/etc/gitlab \
  --volume /mydata/gitlab/logs:/var/log/gitlab \
  --volume /mydata/gitlab/data:/var/opt/gitlab \
  gitlab/gitlab-ce:latest
```

所以执行linux查找文件

```linux
find /mydata/gitlab/config -name gitlab.rb
```



![image-20220804113622348](https://user-images.githubusercontent.com/76513734/184071378-638c96eb-5a25-4102-b737-db382651484c.png)



![image-20220804114435719](https://user-images.githubusercontent.com/76513734/184071399-67f273fa-5a06-47ab-bf75-d3cae35b50ce.png)

```shell
执行vi /mydata/gitlab/config/gitlab.rb
```

将这个 external_url 改成主机的 IP，不需要加端口哦

保存！

![image-20220804113935089](Linux%E9%83%A8%E7%BD%B2Gitlab.assets/image-20220804113935089.png

重启gitlab容器

```
docker restart gitlab
```

![image-20220804114634069](https://user-images.githubusercontent.com/76513734/184071405-3b620640-6567-4fc9-9b9a-87ea60409f86.png)

ps:如果你gitlab访问的端口不是80的话 这是要用tcp代理 把你原先的端口代理到80端口