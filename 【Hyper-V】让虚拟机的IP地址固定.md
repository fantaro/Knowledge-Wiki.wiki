## 让 Hyper-V 虚拟机的IP地址固定

默认情况下，Hyper-V 的虚拟机在每次重启后将重新获取IP地址，如果要把虚拟机作为服务器来使用，

每次通过ssh远程访问前都要先确认该虚拟机的当前IP地址，非常麻烦！

通过如下设定，可以让虚拟机的IP地址保持固定，方便远程访问。

***

**环境信息**
* Windows 11 Pro 64bit（日文版）
* Intel Core i5-6500 CPU @ 3.20GHz 3.19GHz
* メモリ 16GB

***

**操作步骤（Host端）**
### 1. 打开 Hyper-V 的虚拟交换机管理画面

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/1.png)

### 2. 新建内部虚拟交换机

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/2.png)

### 3. 设定内部虚拟交换机

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/3.png)

### 4. 设定内部虚拟交换机的适配器属性

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/4.png)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/5.png)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/6.png)

### 5. 执行PowerShell命令，建立NAT网络

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/7.png)

**操作步骤（Guest端）**

### 6. 虚拟机网络设定

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/8.png)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/9.png)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/10.png)

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/11.png)

### 7. 网络疏通测试

![](https://github.com/fantaro/Knowledge-Wiki/blob/master/Hyper-%EF%BC%B6%E5%86%85%E9%83%A8%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A(%E5%9B%BA%E5%AE%9AIP)/12.png)