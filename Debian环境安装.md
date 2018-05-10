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

## 使用apt-get安装编译API相关的工具：

```bash
#apt-get install git build-essential libboost-all-dev python-dev cmake

```bash

## 安装Anaconda

https://www.anaconda.com/download/#linux

https://repo.anaconda.com/archive/Anaconda2-5.1.0-Linux-x86_64.sh

```bash
$bash  Anaconda2-5.1.0-Linux-x86_64.sh
```

## 更新Anaconda：
```bash
$bash  Anaconda2-5.1.0-Linux-x86_64.sh -u
```

建立一个 conda 计算环境vnpy
```bash
$ conda create -n vnpy python=2.7
```

激活环境,使用 conda 安装 vnpy

$cd ~/miniconda2/envs

~/miniconda2/envs$ source activate vnpy

.
升级pip
(vnpy)*****:~/miniconda2/envs$ pip install --upgrade pip


使用pip安装MongoDB驱动和Qt黑色主题
(vnpy)*****:~/miniconda2/envs$ pip install pymongo qdarkstyle



安装ta-lib
$ conda install -c https://conda.anaconda.org/quantopian ta-lib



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


## 安装vn.py

下载vn.py的最新发行版：[Releases](https://github.com/vnpy/vnpy/releases)

解压zip后，打开terminal，以管理员模式运行install.sh脚本来安装vn.py：

```bash
~/git/vnpy# bash install.sh

```

该脚本会自动安装vn.py的相关依赖库。 

把vnpy/vnpy/api/ctp/文件下的vnctpmd.so和vnctptd.so两个文件复制到vnpy/examples/VnTrader/下面。 

把vnpy/vnpy/api/ib/ibapi/linux/build/lib/twsapi.so复制到/usr/lib/下面。
 
```
#cd /usr/lib/x86_64-linux-gnu
# cp libboost_python-py27.so libboost_python-py27.so.1.58.0
# cp libboost_thread.so   libboost_thread.so.1.58.0
# cp libboost_system.so   libboost_system.so.1.58.0
```

打开vnpy/examples/VnTrader/run.py，把以下2行注释掉：
    #if system == 'Linux':
    #    me.addGateway(xtpGateway)

## 运行VnTrader

完成以上安装步骤后，可以尝试运行VnTrader来检查是否成功安装了所有的环境，进入vnpy/examples/VnTrader，运行：

```python
$python run.py
```

出现下图所显示的界面，则说明安装成功：

![成功运行]( )

