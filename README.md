# 甲账通运营后台（开发方专用）

可用线上地址：[甲账通运营后台](https://cloud1-d4gzjyeo83019bad3-1549205656.tcloudbaseapp.com/jzt-ops/index.html)。不要把口令发给商家。

GitHub Pages 仍发布源码页面，但当前云环境套餐不支持添加该域名的跨域白名单，实际使用同环境静态托管地址。每次代码更新后需同步上传 `jzt-ops/index.html`，不要覆盖平台的 `cloud-admin/` 与 `__auth/` 目录。

用法：在独立登录页填写管理口令，进入后使用左侧菜单。首次打开或更换浏览器时，在「高级连接设置」中填写云环境与 Publishable Key。

- 云开发环境 ID：默认已填 cloud1。
- Publishable Key：云开发控制台 → 环境管理 → API Key 配置中的客户端 Publishable Key。
- 管理口令：与云函数 adminStats 环境变量 ADMIN_KEY 一致，不能填服务端密钥。

退出登录会清除本浏览器保存的管理口令。更换云环境需重新验证，未通过登录不能查看租户数据。

## 整体管理后台

独立登录后进入侧栏系统：运营总览、租户管理、功能权限、连接设置。支持租户搜索、状态筛选、本地分页、资料侧边详情、账号状态管理与模块授权。只有记件工资已发布，订单/库存/发货/生产显示待开发。

主项目中的 admin/ 为界面源文件，node scripts/build-admin.js 生成单文件并同步本仓库 index.html；请避免直接改生成文件导致下次构建丢失。云端发布仍需上传 jzt-ops/index.html。
