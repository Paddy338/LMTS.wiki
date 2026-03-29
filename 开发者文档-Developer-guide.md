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
|- send_seems_to_be_receive.pyw  # 不明源码
```
