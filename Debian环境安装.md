**作者： zhu**

**目录**
- [安装Debian9](#安装Debian)
- [更新软件源](#更新软件源)
- [安装Python](#安装Python)
- [安装依赖项](#安装依赖项)
- [安装和配置MongoDB](#安装和配置MongoDB)
- [准备编译工具](#准备编译工具)
- [安装vn.py](#安装vn.py)
- [运行VnTrader](#运行VnTrader)


## 安装Debian

## 安装依赖项

执行如下两行命令分别安装应用软件和pip的库

```bash
sudo apt-get install mongodb
sudo apt-get install libboost-all-dev
sudo apt-get install cmake
sudo apt-get install git 
 
```
 
 

## 安装和配置MongoDB

安装MongoDB

```bash
sudo apt-get install mongodb
```

 MongoDB的数据文件和日志文件的具体位置：

```bash
head /etc/mongodb.conf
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

## 准备编译工具

```bash
    apt-get install build-essential
    apt-get install python-dev
```


## 安装vn.py

下载vn.py的最新发行版：[Releases](https://github.com/vnpy/vnpy/releases)

解压zip后，打开terminal，运行install.sh脚本来安装vn.py：

```bash
bash install.sh
```

该脚本会自动安装vn.py的相关依赖库。 
 
 
## 运行VnTrader

完成以上安装步骤后，可以尝试运行VnTrader来检查是否成功安装了所有的环境，进入vnpy/examples/VnTrader，运行：

```python
python run.py
```

出现下图所显示的界面，则说明安装成功：

![成功运行](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/41successnoctp.png)

