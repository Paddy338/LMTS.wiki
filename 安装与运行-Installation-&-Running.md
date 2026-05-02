# 系统环境要求 / System requirements
## 打包版
- Windows 10 及以上，必须为 64 位操作系统（经本人测试，学校的机房电脑能正常使用，教室大屏的电脑同理）
## 源代码
- Windows XP 及以上（Windows 7 电脑上需要安装 Microsoft Visual C++ 2019 Redistributable 运行库；Windows 7 以下不建议使用）
- MacOS
- Linux（必须是有 GUI 的操作系统，如 Ubuntu）
### 依赖项
先安装 `pyperclip`（v1.3 及以上）、`ttkbootstrap`（v1.5.0 及以上）。
```
pip install ttkbootstrap
pip install pyperclip
```
假如在 Linux 上运行，检查一下是否有 tkinter。

# 部署指南 / Deployment guide
  
<div style="background: #fff3cd; border-left: 4px solid #ffc107; color: #856404; padding: 12px 16px; border-radius: 4px; margin: 16px 0;">
 <strong>注意⚠️</strong> <br>
 建议在部署后，在硬盘还原系统中更新还原点。对于如何更新还原点，请咨询学校电教管理部门。
</div>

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

先从本仓库的 Releases 下载 Release.zip，在本地解压。  
之后将解压的文件夹重命名为 LMTS 等名字（下文假设文件夹路径位于 `D:\LMTS`）。
打开文件夹中的 `接收端.exe`，尝试运行。

如果一切顺利，应该弹出一个“启动信息”对话框。  
如果弹出任何错误弹窗，检查端口号为 12345 的端口是否被占用。（本程序默认使用 12345 端口，目前只能修改源代码来改端口。）请参考相关端口排查教程。

再打开文件夹中的发送端。接收端地址填 `127.0.0.1`，并输入一串信息。是否加急自行决定。  
点击发送。如果配置正确，将出现类似以下的界面：
<img alt="成功接收信息的界面" height="600" src="https://github.com/user-attachments/assets/488c0c4d-8625-4ba1-b86c-2d8de7cc55a8" />

建议将 exe 文件内包含的数字签名/证书导入电脑，防止弹出 UAC 警告。打开属性，数字签名->嵌入式签名，选中其中的条目->详细信息->查看证书->安装证书，走完向导（安装在本地计算机，放置在“受信任的根证书颁发机构”）即可。

可将接收端加入自启动项，如下操作：
### 添加自启动 方法 1（原版）
1. 打开计算机管理（右击此电脑->[显示更多选项]->管理）。
2. 在左侧边栏找到“系统工具->任务计划程序”。
3. 单击“创建基本任务”，填入自定名称。点击下一页。  
    <img height="421" alt="image" src="https://github.com/user-attachments/assets/1c5895d9-3494-4bb7-89a2-a820767beb68" />
4. （“触发器”页）选择“当前用户登录时”。  
    <img width="600" alt="image" src="https://github.com/user-attachments/assets/646d6952-b61e-45dc-ba7e-4e7bc9e3e6b7" />
5. （“操作”页）选择“启动程序”。
6. 选择或填入接收端（如 `D:\LMTS\接收端.exe`）。
7. （“完成”页）确认信息无误后点击“完成”。

### 添加自启动 方法 2
1. 给 `接收端.exe` 创建一个快捷方式，放到桌面上（右击->[显示更多选项]->发送到->桌面快捷方式）。
2. 在文件资源管理器中定位到 `%systemdrive%\ProgramData\Microsoft\Windows\Start Menu\Programs` 或 `%userprofile%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs`。
3. 把快捷方式移动到其中一个目录的“启动”文件夹下。

---

该系统已安装完毕。您可能需要更新还原点。请咨询学校电教管理部门。

## 其他操作系统 / Other OS
因为本收发系统本来是为学校的 Windows 电脑设计的，若想在其他操作系统上运行，请自行下载源代码并生成对应操作系统的可执行文件。自行搜索打包教程。

# 参考资料 / References
[端口被占用？两步解决端口占用问题-CSDN博客](https://blog.csdn.net/weixin_43530798/article/details/124318641)  
[Windows系统端口被占用解决方案 - 愚昧小生 - 博客园](https://www.cnblogs.com/yumeixiaosheng/p/18711372)  
[How to Check Open TCP/IP Ports in Windows - How-To Geek](https://www.howtogeek.com/28609/how-can-i-tell-what-is-listening-on-a-tcpip-port-in-windows/)