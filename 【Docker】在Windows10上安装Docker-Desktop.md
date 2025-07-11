## 在Windows10上安装Docker Desktop

**环境信息**
* Windows 10 Pro 64bit（日文版）
* Intel Core i5-6500 CPU @ 3.20GHz 3.19GHz
* メモリ 16GB

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/%E7%8E%AF%E5%A2%83%E4%BF%A1%E6%81%AF.jpg)
***

**操作步骤**
### 1. 查看当前Windows系统是否已经启用了虚拟化

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/%E7%A1%AE%E8%AE%A4%E6%98%AF%E5%90%A6%E5%90%AF%E7%94%A8%E8%99%9A%E6%8B%9F%E5%8C%96.jpg)

### 2. 启用Windows的Hyper-V功能，重启Windows后生效

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/%E5%90%AF%E7%94%A8Hyper-V%E5%8A%9F%E8%83%BD.jpg)

### 3. 安装Docker Desktop（安装完需重启Windows）

参考：[Docker for windows官方文档](https://docs.docker.com/docker-for-windows/install/)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/Docker%20installer%20Configuration.jpg)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/Docker%20installing.jpg)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/Docker%20installed.jpg)

### 4. Windows重启后更新WSL2内核（更行完需重启Docker）

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/install%20WSL%202%20kernel%20update.jpg)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/Windows%20Subsystem%20for%20Linux%20Update%20Download.jpg)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/Windows%20Subsystem%20for%20Linux%20Update%20Setup_1.jpg)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/Windows%20Subsystem%20for%20Linux%20Update%20Setup_2.jpg)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/after%20install%20WSL%202%20kernel%20update.jpg)

### 5. GUI查看安装后Docker Desktop的版本信息

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/About%20Docker%20Desktop.jpg)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/Docker%20Desktop_version.jpg)

### 6. CLI查看安装后Docker Desktop的版本信息

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/CLI_cmd_version.jpg)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Install%20Docker%20Desktop%20on%20Windows%2010/CLI_PowerShell_version.jpg)
