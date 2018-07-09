**作者： zhuzhenping**

**目录**
- [安装centos7](#安装centos7)
- [更新软件源](#更新软件源)
- [安装Python](#安装Python)
- [安装依赖项](#安装依赖项)
- [安装和配置MongoDB](#安装和配置MongoDB)
- [安装vn.py](#安装vn.py)
- [运行VnTrader](#运行VnTrader)


## 安装CentOS7

# 更新软件源
 

## 安装MongoDB

```bash

#yum install mongodb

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


## 使用yum安装编译API相关的工具：

```bash

#yum install git  python-devel cmake
#yum install gcc gcc-c++ kernel-devel
#yum install boost-devel

```

## 安装virtualenv

```bash

 pip install virtualenv

```bash

升级pip

```bash

$ pip install --upgrade pip

```
 

安装ta-lib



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

 

打开vnpy/examples/VnTrader/run.py，把以下2行注释掉：

    #if system == 'Linux':

    #    me.addGateway(xtpGateway)




![成功运行]( )

