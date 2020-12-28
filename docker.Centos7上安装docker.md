## <center>Centos7上安装docker</center>
####  说明
Docker从1.13版本之后采用时间线的方式作为版本号，分为社区版CE和企业版EE。  社区版是免费提供给个人开发者和小型团体使用的，企业版会提供额外的收费服务，比如经过官方测试认证过的基础设施、容器、插件等。  社区版按照stable和edge两种方式发布每个季度更新stable版本,每个月份更新edge版本

***

####  安装
1.  Docker 要求 CentOS 系统的内核版本高于 3.10 
    ###### 通过 uname -r 命令查看你当前的内核版本
    ```linux
    $ uname -r
    ```

2.  使用 root 权限登录 Centos。确保 yum 包更新到最新。
     ```
    $ sudo yum update
    
    ```

3.  卸载旧版本(如果安装过旧版本的话)
    ```
    $ sudo yum remove docker  docker-common docker-selinux docker-engine
    ```
    
4.  安装需要的软件包 yum-util 提供yum-config-manager功能，另外两个是devicemapper驱动依赖的
    ```
    $ sudo yum install -y yum-utils device-mapper-persistent-data lvm2
    ```
    
5.  设置yum源
    ###### 官方yum(国外的慢)
    ```
    $ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    ```
    
    ###### 阿里云yum(国内加速器)       
    ```
    $ sudo yum-config-manager \--add-repo \http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
    ```
    
6.  可以查看所有仓库中所有docker版本，并选择特定版本安装
    ```
    $ yum list docker-ce --showduplicates | sort -r
    ```

7.  安装docker
    ```
    $ sudo yum install docker-ce
    ```
    
    ###### 由于repo中默认只开启stable仓库，故这里安装的是最新稳定版17.12.0
    ```
    $ sudo yum install <FQPN>  # 例如：sudo yum install docker-ce-17.12.0.ce
    ```
    
    ###### 设置USTC的镜像,默认文件夹,文件都没有需要手动建立
    
    ```
    vim /etc/docker/daemon.json
    //加入以下内容
    {
    "registry-mirrors" :["https://docker.mirrors.ustc.edu.cn"]
    }

    ```

8.  启动并加入开机启动
    ```
    $ sudo systemctl start docker
    $ sudo systemctl enable docker
    ```
    
9.  验证安装是否成功(有client和service两部分表示docker安装启动都成功了)
    ```
    $ docker version
    ```

10. 注意：

    1. 创建并修改完daemon.json文件后，需要让这个文件生效,修改完成后reload配置文件
    
        ```
        sudo systemctl daemon-reload
        ```

    2. 重启docker服务

        ```
        sudo systemctl restartdocker.service
        ```

    3. 查看状态

        ```
        sudo systemctl status docker -l
        ```
         
    4. 查看服务
        ```
        sudo docker info
        ```

***

###### GPG key 0x621E9F35:
###### 用户ID     : "Docker Release (CE rpm) <docker@docker.com>"
###### 指纹       : 060a 61c5 1b55 8a7f 742b 77aa c52f eb6b 621e 9f35
###### 来自       : https://mirrors.aliyun.com/docker-ce/linux/centos/gpg
