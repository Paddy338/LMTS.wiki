# 系统环境要求 / System requirements
桌面端：
- Windows
- macOS, Linux （未测试）

需要 64 位操作系统

# 部署指南 / Deployment guide
（仅限学校内部）注意：建议在部署后，在硬盘还原系统中更新还原点。对于如何更新还原点，请咨询学校电教管理部门。   

## Windows
> 在随本文档提供的压缩包中，有两个exe文件：
> ```
> |
> |- 发送端.exe
> |- 接收端.exe
> ```
> 在任意一个盘下建立一个名为LMTS的目录（建议为D盘）。  
> 将接收端拷贝到LMTS文件夹下。
>
> （来自原作者提供的使用手册）

先从 Releases 下载 Release.zip，在本地解压。  
之后将解压的文件夹重命名为LMTS等名字（下文假设你重命名为LMTS）。
打开文件夹中的 `接收端.exe`，尝试运行。

如果一切顺利，应该弹出一个“启动信息”对话框。  
如果弹出任何错误弹窗，检查端口号为12345的端口是否被占用。（本程序默认使用12345端口，目前只能修改源代码来改端口。）请参考相关端口排查教程。

再打开文件夹中的发送端。接收端地址填 `127.0.0.1`，并输入一串信息。是否加急自行决定。  
点击发送。如果配置正确，将出现类似以下的界面：
<img alt="成功接收信息的界面" src="https://github.com/user-attachments/assets/488c0c4d-8625-4ba1-b86c-2d8de7cc55a8" />

建议将exe文件内包含的数字签名/证书导入电脑，防止弹出UAC警告。打开属性，数字签名->嵌入式签名，选中其中的条目->详细信息->查看证书->安装证书，走完向导（安装在本地计算机，放置在“受信任的根证书颁发机构”）即可。

## 其他操作系统 / Other OS
因为本收发系统本来是为学校的Windows电脑设计的，若想在其他操作系统上运行，请自行下载源代码并生成对应操作系统的可执行文件。自行搜索打包教程。

# 参考资料 / References
[端口被占用？两步解决端口占用问题-CSDN博客](https://blog.csdn.net/weixin_43530798/article/details/124318641)  
[Windows系统端口被占用解决方案 - 愚昧小生 - 博客园](https://www.cnblogs.com/yumeixiaosheng/p/18711372)  
[How to Check Open TCP/IP Ports in Windows - How-To Geek](https://www.howtogeek.com/28609/how-can-i-tell-what-is-listening-on-a-tcpip-port-in-windows/)