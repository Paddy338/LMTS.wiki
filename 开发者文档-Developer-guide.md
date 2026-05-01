# 项目结构说明
```plaintext
|- .github/ 
|  |- workflows/ # GitHub Actions 配置文件
|  | |- jekyll-gh-pages.yml
|- cert/ # 数字签名
|  |- root.cer # 安全证书
|  |- root.spc # PKCS #7 证书
|- icons/ # 程序中使用的图标
|- COPYING # 许可证
|- README.md
|- Release.zip # 发布的 zip 压缩包，包含 exe 格式的主程序
|- build.ps1 # 本人用来生成 & 签名的 powershell 脚本
|- index.html # 原“软件发布”页
|- receive.pyw                   # 接收端源代码
|- send.pyw                      # 发送端源代码
```

# 开发准则
1. 不要随便增加无关的依赖库。能写出来的小功能就不要引用库。
2. 代码结构中，每个函数只干一件事，越短越好。
3. 不要在代码中存注释掉的代码/空函数/不用的变量。旧代码直接使用仓库的提交记录查看。
4. 消息处理逻辑不膨胀（不处理文件/图片/群聊/加密/跨网段），保持简洁。

# 打包
本仓库的 Release 中打包了源码的 Windows 可执行文件，打包命令行详见 [build.ps1](https://github.com/Paddy338/LMTS/blob/main/build.ps1) 的前两行。
