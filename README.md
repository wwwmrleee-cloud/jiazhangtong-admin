# 甲账通运营后台（开发方专用）

可用线上地址：[甲账通运营后台](https://cloud1-d4gzjyeo83019bad3-1549205656.tcloudbaseapp.com/jzt-ops/index.html)。不要把口令发给商家。

GitHub Pages 仍发布源码页面，但当前云环境套餐不支持添加该域名的跨域白名单，实际使用同环境静态托管地址。每次代码更新后需同步上传 `jzt-ops/index.html`，不要覆盖平台的 `cloud-admin/` 与 `__auth/` 目录。

用法：打开页面，填三项后点「保存并连接」。

- 云开发环境 ID：默认已填 cloud1。
- Publishable Key：去云开发控制台 → 环境管理 → API Key 配置，读取 cloud1 已有的客户端 Publishable Key，复制到页面里（只存在这台电脑的浏览器里）。
- 管理口令：云函数 adminStats 的环境变量 ADMIN_KEY。

功能：看租户列表和用量、点详情、手动开通 / 停用 / 恢复试用、按租户分配功能模块（记件报工、订单、库存、发货、生产，默认只有记件报工）。

注意：模块分配功能（setModules）需要云函数 adminStats 更新到最新版——在微信开发者工具里重新部署一次 adminStats 才生效；没重部署时点保存会提示。
