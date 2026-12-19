# musicdl-cloud-updates

MusicDL 云音乐版（包名 `com.musicdl.app.cloud`）App 内更新清单仓库。

- `latest.json`：由 GitHub Actions 自动生成，App 启动时读取；包含版本号、更新说明、安装包大小与 SHA-256。
- `release.json`：发版输入文件；修改其中的版本号、说明、大小、SHA-256 并提交后，工作流会自动创建 GitHub Release、上传 APK 并更新 `latest.json`。
- 下载地址使用 `gh-proxy.com` 主通道与 `edgeone.gh-proxy.com` 备用通道，安装前由 App 校验大小与 SHA-256。
