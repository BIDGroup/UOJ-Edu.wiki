# UOJ-Edited安装指南

UOJ-Edited可以采用UOJ本身提供的二次开发功能进行安装。

本文默认读者在Linux环境下。

注：在进行UOJ-Edited安装前，请务必备份docker容器，避免操作失误导致数据丢失。

首先从UOJ-Edited的[Release](https://github.com/BIDGroup/UOJ-Edited/releases)中下载所需版本的源代码，并在本地进行解压。

然后按照[UOJ官方开发文档](https://vfleaking.github.io/uoj/dev/)中的说明为svn添加用户。

然后执行：
```
svn co svn://server-ip/uoj
````
server-ip替换为UOJ的docker容器映射到主机上的地址或docker容器本身的地址。

例如：使用官方文档中启动的docker容器server-ip为127.0.0.1。

然后将UOJ-Edited中的源代码文件覆盖到当前目录下的uoj/1文件夹中。

然后执行：`cd uoj/1`进入源代码目录。

然后执行：`svn add . --force && svn commit -m "Update"`来提交更改。

最后使用`docker exec`命令进入UOJ容器内，在/var/www/uoj目录下执行`svn cleanup && svn update`来更新源代码，UOJ-Edited就安装完成了，如果在使用过程中发现OJ部分内容没有更改，请使用Ctrl+F5进行强制刷新。