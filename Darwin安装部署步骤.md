##一、安装程序获取
>请访问[Darwin安装源码库](https://github.com/9zdata-darwin/Darwin)，选择最新的稳定版（Tag），下载安装文件

##二、安装部署
###1、准备工作
* 请确认已经有可访问的Hadoop集群，且集群的Spark等服务版本符合要求，且Hadoop Namenode可被访问
* 请确认有正常运行，可被访问的Mysql数据库服务，且有账号具备创建库表的权限

###2、安装
1）解压缩
>cd install-pkgs<br>
>unzip darwin_installer-5.0.x.zip<br>
>解压后目录结构如下<br>
>![](https://github.com/9zdata-darwin/Darwin/blob/master/images/unzip.jpg)

2）执行安装脚本

安装流程为一个自动化脚本，仅需执行以下命令<br>

>./darwin-install

其执行细节如下：

* 2.1检查系统环境

>![](https://github.com/9zdata-darwin/Darwin/blob/master/images/installing-init-system.jpg)

* 2.2安装Darwin，成功则显示下一步在浏览器中的操作指导

>![](https://github.com/9zdata-darwin/Darwin/blob/master/images/installing-installdarwin.jpg)


* 2.3 Web配置 - 许可界面

>![](https://github.com/9zdata-darwin/Darwin/blob/master/images/license.jpg)

* 2.4 Web配置 - 初始化Darwin数据库

>![](https://github.com/9zdata-darwin/Darwin/blob/master/images/init-db.jpg)

* 2.5 Web配置 - 初始化Darwin数据库成功后，以管理员账号登录，进行系统设置，界面上提示下一步操作

>![](https://github.com/9zdata-darwin/Darwin/blob/master/images/init-success.jpg)

* 2.6 Web配置 - 登录界面

>![](https://github.com/9zdata-darwin/Darwin/blob/master/images/loginpage.jpg)

* 2.7 Web配置 - 使用2.5步提示的账号登录后，添加主机节点，部署系统服务

>![](https://github.com/9zdata-darwin/Darwin/blob/master/images/main-page.jpg)

* 2.8 Web配置 - 添加主机节点

>![](https://github.com/9zdata-darwin/Darwin/blob/master/images/add-node-edit.jpg)

* 2.9 Web配置 - 按引导添加服务

* 2.10 Web配置 - 按引导添加流程，测试

>流程测试成功，恭喜您！至此Darwin已经成功安装。