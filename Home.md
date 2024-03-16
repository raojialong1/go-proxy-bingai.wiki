
Cloudflare Worker 部署
zklcdc edited this page last week · [15 revisions](https://github.com/Harry-zklcdc/go-proxy-bingai/wiki/Cloudflare-Worker-%E9%83%A8%E7%BD%B2/_history)
1. 注册 Cloudflare 账号
具体注册方法请出门右拐隔壁百度 or Google

2. 一键部署
登录账户后, 点击下面按钮

Deploy to Cloudflare Workers

Note

☝🏻 这是个按钮, ☝🏻 这真的是个按钮
点击「Authorize Workers」, 登录 Github 账号授权 Cloudflare

image-20240308100821060

点击「I have a account」

image-20240308100942925

然后点击「Worker Dashboard」

image-20240308101056834

复制 「Account ID」

image-20240308101224693

粘贴至前一步的「Account ID」输入框中

image-20240308101342895

然后点击「My Profile」-> 「创建令牌」

image-20240308101452825

image-20240308101620496

选择第四项「编辑 Cloudflare Workers」, 点击「使用模板」

image-20240308101741689

然后修改 账户资源 的值为 你的账号, 区域资源为所有区域

image-20240308102630538

然后点击「继续以显示摘要」

image-20240308102827159

点击「创建令牌」

image-20240308103110802

然后点击「Copy」按钮复制 API 令牌

image-20240308103153901

粘贴至一键部署的框中, 点击「Connect account」

aac580cdb2ba5305991c02e46baea0de

然后依次点击「Fork the repository」-> 「Repository Actions」->「I understand my workflows, go ahead and enable them」, 以启用Github Action

image-20240308103835724

回到上级页面, 依次点击「Workflows enabled」->「Deploy」

image-20240308104056663

image

回到 Fork 的仓库中, 点击「Actions」, 有如下结果即部署成功

image-20240308104412895

3. 编辑环境变量
进入 Cloudflare 控制面板, 依次点击「Workers 和 Pages」->「go-proxy-bingai」

image-20240308104701268

点击「设置」->「变量」->「添加变量」

image-20240308104918168

添加以下两个变量

APIKEY=sk-xxxxxx #设置为自定义值
BYPASS_SERVER=https://bypass.zklcdc.xyz #也可以为自己的人机验证服务地址
然后点击「保存并部署」

image-20240308105132697

可用环境变量
APIKEY                         # BingAPI APIKEY
BYPASS_SERVER                  # Bypass Server 链接
Go_Proxy_BingAI_USER_TOKEN     # _U Cookie, 可配置多个, 使用 "," 分隔
USER_KievRPSSecAuth            # KievRPSSecAuth Cookie
USER_RwBf                      # RwBf Cookie
USER_MUID                      # MUID Cookie
Go_Proxy_BingAI_BLANK_API_KEY  # 是否确定APIKEY为空，否则APIKEY为设置的值, 或随机生成
NIGHTLY                        # nightly版本
4. 获取访问链接
在 Worker 控制台找到下面的链接即可

image

5. 后续升级
在 Fork 的项目地址中, 点击「Sync Fork」, 等待 Actions 自动部署完成后即可

image

6. 进阶教程 - 自定义域名
Note

如果你是小白, 那么就在这停止一切操作

Important

请先确保域名绑定至 Cloudflare

在Worker 控制台中, 选择「触发器」-> 「添加自定义域」即可实现自定义域名

d64fcdab4dc44504909cc6faa86ae8a1