# 接收端端口被占用。/ 发送端无法发送消息。
见 [安装与运行 Installation & Running](https://github.com/Paddy338/LMTS/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E8%BF%90%E8%A1%8C-Installation-&-Running) 页面。

# 软件界面显示异常。
如果因为兼容性原因使用 v1.4.0 及以前的版本，且屏幕分辨率较高（≥2K），可能会出现显示模糊的问题。这是因为 tkinter 原生缺乏 DPI 感知。最简单的解决方法如下：

1. 打开 `发送端.exe` 或 `接收端.exe` 的属性。
2. 切换到 “兼容性” 选项卡，点击 “更改高 DPI 设置”。
3. 在弹出的对话框的 “高 DPI 缩放替代” 标签框中勾选复选框，选择 “应用程序”。
4. 一路点击确定。

# 打开可执行文件时弹出 Windows 病毒拦截的弹窗。
可以忽略它，来自正规渠道的本软件无任何病毒，请放心使用。

屏蔽方法：
1. 将可执行文件中的数字签名导入电脑（如果有）。见 [安装与运行 Installation & Running](https://github.com/Paddy338/LMTS/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E8%BF%90%E8%A1%8C-Installation-&-Running) 页面。
2. 关闭 Windows Defender SmartScreen（Windows 安全中心->应用和浏览器控制）。