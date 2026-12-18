# 钢铁雄心4助手 · 更新源

本仓库只存放 App 内更新用的清单文件 `manifest.json`。

- App 启动或手动点「检查更新」时读取清单
- 内容包（数据/攻略/界面热更新）与安卓 APK 的文件由清单里的 `urls` 指向，并用 `sha256` 校验
- 客户端还支持 `cdn.jsdelivr.net` / `fastly.jsdelivr.net` / `raw.githubusercontent.com` 三个镜像读取清单
