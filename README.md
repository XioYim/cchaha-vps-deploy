# cchaha-vps-deploy

[B站视频说明](https://www.bilibili.com/video/BV1g3CzznEu5)

让 Claude Code 跑在VPS服务器上，用你自己的订阅账号。然后用的是很强大的开源项目[cc-haha](https://github.com/NanmiCoder/cc-haha)链接双端。

原生登录Claude （CLI 原生登录）即可，该包会帮你部署完99%内容，你只需要准备 Claude 的订阅账号（Pro / Max）等AI部署完后，用AI给你生成的远程桌面链接过去VPS，从命令行中登录你的Claude账户即可。

还有一条通道，让服务器上的 Claude 直接读写你自己电脑上指定的那几个目录。改完的文件就在你本机，不用来回传。这条通道只认你白名单里的路径，而且没有删除功能，写错了也有自动备份。

**要自己买 VPS。** 建议 2 核 2G、40G 硬盘、Ubuntu 24.04，别用更低的配置。机房离你越近越好，跨洲链路的延迟在远程桌面上是能明显感觉到的。

**不是一键。** 它会先给你一张表（机器 IP、密码、你需要设定的账户）你填完它才开工。全程大概十几分钟到几十分钟，看网速。

可自由挂载项目，本机远程控制（反向 SSH 通道，让服务器 AI 连本机命令行）说明都在包里，让部署Ai读完帮你执行就行。

## 还没有 VPS

我用的是雨云，这是我的邀请链接，拿它[注册有 5 折优惠券](https://www.rainyun.com/MTMxMTM4MA==_)

[文章](https://linux.do)
