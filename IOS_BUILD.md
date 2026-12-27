# Cage iOS 构建说明

本仓库基于上游开源项目 [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage)（MIT License）的 `0.2.9` 源码，用于通过 GitHub Actions 在 macOS 上构建 **未签名的 iOS IPA**。

- 上游源码提交：`16d6f710e3f22d650c7717ae0aa7380f273b4d97`
- 本仓库仅在源码基础上增加了 `.github/workflows/build-ios-unsigned.yml`，移除了上游与本次 iOS 打包无关的 Actions 工作流。
- 构建产物是未签名 IPA，需要用 Sideloadly / AltStore 等工具使用自己的 Apple ID 签名后安装到 iPhone。
- iOS 客户端要求 iPhone 系统为 **iOS 17 及以上**。
- 应用 Bundle ID 使用 `com.inlifeergb.cage.mobile`，避免和上游开发团队冲突。
- 免费 Apple ID 签名通常每 7 天需要重新签名；长期使用建议使用付费 Apple Developer 账号。

## 手动触发构建

在 GitHub 仓库页面打开 **Actions → Build Cage iOS unsigned IPA → Run workflow**，或执行：

```bash
gh workflow run build-ios-unsigned.yml
```

构建完成后，在对应 run 的 Artifacts 下载 `Cage-<run_number>-ios-unsigned`，解压得到 `Cage-0.2.9-ios-unsigned.ipa` 和 `SHA256SUMS`。

## 本地安装（Windows + iPhone）

1. 在 Windows 安装 [Sideloadly](https://sideloadly.io/) 和 iTunes（或 Apple Devices）。
2. 用数据线连接 iPhone，信任电脑。
3. 把 `Cage-0.2.9-ios-unsigned.ipa` 拖进 Sideloadly，Apple ID 填自己的 Apple ID。
4. 点击 Start 等待签名安装完成。
5. iPhone 上开启「设置 → 隐私与安全性 → 开发者模式」，并在「设置 → 通用 → VPN与设备管理」信任对应的开发者证书。
6. 打开 Cage，连接电脑上的 Cage 工作台（设置 → 远程连接 → 生成配对二维码）。