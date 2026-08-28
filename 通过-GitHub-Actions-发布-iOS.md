# 通过 GitHub Actions 发布 iOS  - 免 macOS

仓库根目录的 `publish-yourapp-ios.yml` 工作流会在带 Xcode 26 的 `macos-26` runner 上生成签名 IPA，将 IPA 保存为 GitHub Actions 构件，并上传到 App Store Connect。上传完成后，构建会先出现在 TestFlight；正式上架仍需在 App Store Connect 中选择该构建并提交审核。

## Apple 端准备

1. 加入 Apple Developer Program。
2. 在 Certificates, Identifiers & Profiles 中创建显式 App ID `com.company.yourapp`。
3. 创建 Apple Distribution 证书，并连同私钥导出为带密码的 `AppleDistribution.p12` 文件。
4. 为该 App ID 和证书创建 App Store distribution provisioning profile，并下载 `Yourapp_AppStore.mobileprovision` 文件。
5. 在 App Store Connect 创建 Bundle ID 同为 `com.densentpv.fichup` 的应用记录。
6. 在 Users and Access > Integrations > App Store Connect API 创建具有上传构建权限的 API Key，并立即下载唯一一份 `.p8` 私钥。

## GitHub 环境和 secrets

在仓库 Settings > Environments 中创建 `app-store` 环境。建议限制为 `master` 分支并配置 required reviewer，然后添加以下 environment secrets：

| Secret | 内容 |
| --- | --- |
| `IOS_CERTIFICATE_BASE64` | `.p12` 文件的单行 Base64 内容 |
| `IOS_CERTIFICATE_PASSWORD` | 导出 `.p12` 时设置的密码 |
| `IOS_PROVISION_PROFILE_BASE64` | `.mobileprovision` 文件的单行 Base64 内容 |
| `APP_STORE_CONNECT_KEY_ID` | App Store Connect API Key ID |
| `APP_STORE_CONNECT_ISSUER_ID` | App Store Connect API Issuer ID |
| `APP_STORE_CONNECT_PRIVATE_KEY` | `AuthKey_*.p8` 文件的完整文本，包括 BEGIN/END 行 |

在 Windows PowerShell 中生成两个 Base64 secret：

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("AppleDistribution.p12"))
[Convert]::ToBase64String([IO.File]::ReadAllBytes("Yourapp_AppStore.mobileprovision"))
```

不要提交 `.p12`、`.mobileprovision`、`.p8` 或它们的 Base64 内容。

## 发布

1. 打开仓库 Actions > Publish TuFicha iOS to App Store Connect。
2. 选择 Run workflow，并输入 App Store 营销版本，例如 `1.0.0`。
3. 构建号可留空；默认值为 GitHub run number 和 run attempt，可避免重新运行时与已上传构建冲突。
4. 工作流成功后，在 App Store Connect 等待 Apple 完成构建处理，再通过 TestFlight 测试或选择该构建提交审核。

版本必须包含两到三个数字段，构建号必须包含一到三个数字段。每次上传到相同营销版本时，构建号都必须高于此前已上传的值。

## 结论

1. 可以直接在 VSC 叫 AI 帮你发布, 会一步步提示你的
2. mac 端需要装证书后导出.p12
3. 构建工作流, 第一次要很久很久


<img width="510" height="500" alt="b5ca7cee58705217aa7b1e298555650b" src="https://github.com/user-attachments/assets/fc2237ef-b7a5-45a9-b79c-635c12a42f35" />
