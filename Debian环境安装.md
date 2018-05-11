**作者： zhuzhenping**

**目录**
- [安装Debian9](#安装Debian9)
- [更新软件源](#更新软件源)
- [安装Python](#安装Python)
- [安装依赖项](#安装依赖项)
- [安装和配置MongoDB](#安装和配置MongoDB)
- [安装vn.py](#安装vn.py)
- [运行VnTrader](#运行VnTrader)


## 安装Debian

# 更新软件源
打开/etc/apt/sources.list，把以下内容复制进去。

#deb http://deb.debian.org/debian stretch main

#deb-src http://deb.debian.org/debian stretch main

#deb http://deb.debian.org/debian stretch-updates main

#deb-src http://deb.debian.org/debian stretch-updates main

#deb http://security.debian.org/debian-security/ stretch/updates main

#deb-src http://security.debian.org/debian-security/ stretch/updates main

deb http://mirrors.163.com/debian stretch main non-free contrib

deb http://mirrors.163.com/debian stretch-proposed-updates main contrib non-free

deb-src http://mirrors.163.com/debian stretch main non-free contrib

deb-src http://mirrors.163.com/debian stretch-proposed-updates main contrib non-free

deb http://mirrors.163.com/debian-security stretch/updates main contrib non-free

deb-src http://mirrors.163.com/debian-security stretch/updates main contrib non-free



## 安装MongoDB

```bash

#apt-get install mongodb

```
 MongoDB的数据文件和日志文件的具体位置：

```bash
$head /etc/mongodb.conf
```

会显示如下内容：

```mongodb.conf
# mongodb.conf

# Where to store the data.
dbpath=/var/lib/mongodb

#where to log
logpath=/var/log/mongodb/mongodb.log
```

dbpath 是数据文件存储路径，logpath 是日志文件存储路径。

MongoDB客户端方面推荐使用 


## 使用apt-get安装编译API相关的工具：

```bash
#apt-get install git build-essential libboost-all-dev python-dev cmake

```

## 安装Anaconda

https://www.anaconda.com/download/#linux

https://repo.anaconda.com/archive/Anaconda2-5.1.0-Linux-x86_64.sh

```bash
$bash  Anaconda2-5.1.0-Linux-x86_64.sh
```

默认安装位置为/home/****/anaconda2/

## 如果已安装Anaconda，更新命令为：

```bash
$bash  Anaconda2-5.1.0-Linux-x86_64.sh -u
```

后面根据提示按回车或者输入yes即可，要注意一下在提示是否要在.bashrc文件中更新PATH变量时，一定要输入Yes。

安装完毕之后执行如下命令让bash的配置文件即时生效

```bash
source ~/.bashrc

```

执行完之后执行python命令进行验证，如果安装成功会出现 "Anaconda"的字样：

```bash
$ python

Python 2.7.14 |Anaconda, Inc.| (default, Dec  7 2017, 17:05:42) 

[GCC 7.2.0] on linux2

Type "help", "copyright", "credits" or "license" for more information.

>>> 
```

升级pip

```bash

$ pip install --upgrade pip

```

升级conda

```bash

conda update -n base conda

```

安装ta-lib

```bash

$ conda install -c https://conda.anaconda.org/quantopian ta-lib


```

## 安装vn.py

下载vn.py的最新发行版：[Releases](https://github.com/vnpy/vnpy/releases)

解压zip后，打开terminal，运行install.sh脚本来安装vn.py：

```bash
$ bash install.sh

```

该脚本会自动安装vn.py的相关依赖库。 

把vnpy/vnpy/api/ctp/文件下的vnctpmd.so和vnctptd.so两个文件复制到~/anaconda2/lib/python2.7/site-packages/vnpy/api/ctp/下面。 

如果vnpy/vnpy/api/ctp/没有vnctpmd.so和vnctptd.so这两个文件,则用bash build.sh编译生成。


## 运行VnTrader

完成以上安装步骤后，尝试运行VnTrader来检查是否成功安装了所有的环境，进入vnpy/examples/VnTrader，运行：

```python
$python run.py
```

出现错误提示：

  File "/home/××××××/anaconda2/lib/python2.7/site-packages/vnpy/api/ib/__init__.py", line 3, in <module>
    from vnib import *

ImportError: twsapi.so: cannot open shared object file: No such file or directory


把vnpy/vnpy/api/ib/ibapi/linux/build/lib/twsapi.so复制到~/anaconda2/lib/python2.7/site-packages/vnpy/api/ib/下面，无效果。


把vnpy/vnpy/api/ib/ibapi/linux/build/lib/twsapi.so复制到/usr/lib下面，解决此问题。

建立一个 conda 计算环境vnpy
```bash
$ conda create -n vnpy python=2.7
```


激活环境,使用 conda 安装 vnpy

$cd ~/miniconda2/envs

~/miniconda2/envs$ source activate vnpy

.



使用pip安装MongoDB驱动和Qt黑色主题
(vnpy)*****:~/miniconda2/envs$ pip install pymongo qdarkstyle





 
```
#cd /usr/lib/x86_64-linux-gnu
# cp libboost_python-py27.so libboost_python-py27.so.1.58.0
# cp libboost_thread.so   libboost_thread.so.1.58.0
# cp libboost_system.so   libboost_system.so.1.58.0
```

打开vnpy/examples/VnTrader/run.py，把以下2行注释掉：
    #if system == 'Linux':
    #    me.addGateway(xtpGateway)



出现下图所显示的界面，则说明安装成功：

![成功运行]( )

