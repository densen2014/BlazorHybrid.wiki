# 通过 GitHub Actions 发布 Android

仓库根目录的 `publish-yourapp-android.yml` 工作流会生成签名 AAB，将 AAB 保存为 GitHub Actions 构件，并上传至 Google Play。默认发布到内部测试轨道，正式发布可通过受保护的 `google-play` environment 审批。

## Android 签名准备

1. 创建专用于 yourapp 的上传密钥。此操作只执行一次：

   ```powershell
   keytool -genkeypair -v -keystore yourapp-upload.keystore -alias yourapp-upload -keyalg RSA -keysize 2048 -validity 10000
   ```

2. 将 keystore、别名和密码备份到受控的密码管理或离线存储中。丢失上传密钥会影响后续更新。
3. 在 Google Play Console 创建包名为 `com.company.yourapp` 的应用并启用 Play App Signing。
4. 首次发布需要在 Play Console 手动创建内部测试版本并上传一次使用该密钥签名的 AAB。Google Play 建立包记录后，工作流才能通过 API 上传后续版本。

不要提交 keystore、密码或它们的 Base64 内容。

## Google Play API 准备

1. 在 Google Cloud 项目中启用 Google Play Android Developer API。
2. 创建服务账号和 JSON 密钥。
3. 在 Google Play Console 的用户和权限页面邀请该服务账号。
4. 至少授予该服务账号访问 yourapp 以及管理测试轨道版本的权限。需要发布正式版时，再授予相应生产发布权限。

## GitHub environment 和 secrets

在仓库 Settings > Environments 中创建 `google-play` environment。建议限制为 `master` 分支并配置 required reviewer，然后添加以下 environment secrets：

| Secret | 内容 |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | `tuficha-upload.keystore` 的单行 Base64 内容 |
| `ANDROID_KEY_ALIAS` | 创建 keystore 时使用的别名，例如 `tuficha-upload` |
| `ANDROID_KEY_PASSWORD` | 上传密钥密码 |
| `ANDROID_STORE_PASSWORD` | keystore 密码 |
| `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` | 服务账号 JSON 文件的完整文本 |

在 Windows PowerShell 中生成 keystore Base64：

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("yourapp-upload.keystore"))
```

## 首次手动上传 AAB

配置 secrets 后，可以先运行工作流并让 Google Play 上传步骤失败；在该次运行的 Artifacts 中下载签名 AAB，然后在 Play Console 手动上传至内部测试轨道。完成应用资料和必要声明后，再次运行工作流即可由 API 上传。

## 发布

1. 打开仓库 Actions > Publish TuFicha Android to Google Play。
2. 选择 Run workflow，输入版本名称，例如 `1.0.0`。
3. 版本码可留空，默认使用 GitHub run number；如果 Play Console 中已有更大的版本码，必须手动输入更大的正整数。
4. 首次自动发布选择 `internal` 和 `completed`。
5. 工作流成功后，在 Play Console 的内部测试页面确认版本，并维护测试人员名单或测试链接。

每个新 AAB 的版本码必须高于此前上传的所有版本。发布到 `production` 前，应先完成内部测试及 Google Play 要求的应用内容、数据安全、隐私政策和审核信息。