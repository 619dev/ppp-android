# PaperPhonePlus — Android 客户端

🌐 **其他语言 / Other Languages:** [English](README_EN.md)

> 本仓库是 [PaperPhonePlus](https://github.com/619dev/Paperphone-plus) 的 **Android 原生客户端**（Capacitor 打包），基于上游前端代码构建，适用于 Google Play 及侧载分发。

[![Upstream](https://img.shields.io/badge/上游仓库-619dev%2FPaperphone--plus-blue?logo=github)](https://github.com/619dev/Paperphone-plus)
[![React](https://img.shields.io/badge/React-19-blue)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)](#)
[![Capacitor](https://img.shields.io/badge/Capacitor-8-green)](#)
[![Version](https://img.shields.io/badge/版本-2.8.5-orange)](package.json)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](LICENSE)

[![Google Play](https://img.shields.io/badge/Google%20Play-下载-green?logo=google-play)](https://play.google.com/store/apps/details?id=com.fm619.paperphoneplus)

---

## 📖 项目简介

PaperPhonePlus 是一款微信风格的端对端加密即时通讯应用。本仓库为其 Android 原生客户端，使用 [Capacitor](https://capacitorjs.com/) 将 React + TypeScript 前端打包为 Android APK/AAB。

### 核心特性

| 功能 | 说明 |
|------|------|
| 🔐 端对端加密 | X25519 + XSalsa20-Poly1305，逐消息临时密钥及 Ed25519 签名 |
| ✅ 身份验证 | 基于共享文本外观密码的双向验证、身份变化提示及签名状态标记 |
| 🗝️ 安全本地密钥 | 身份私钥和群聊 Sender Keys 由 Android Keystore 保护，聊天缓存使用设备专属 AES-256-GCM 密钥加密 |
| 📹 视频/语音通话 | 私聊与群组会议统一使用 LiveKit SFU（最多 100 人），支持自由讨论与讲课模式 |
| 🎙️ 实时变声 | 语音消息 / 通话支持 3 档变声（0.8x / 1.0x / 1.2x） |
| 📱 会话保持 | 网络中断、普通鉴权失败或服务器地址变化时保留登录状态，仅在服务器明确撤销会话时退出 |
| 📴 离线访问 | 按账户缓存联系人、群组、聊天记录、朋友圈、时间线及媒体，断网时仍可浏览已缓存内容 |
| 👥 群聊 | 最多 2000 人群组，新消息使用 Sender Key 加密和身份签名，保留历史密钥版本 |
| 💬 消息功能 | 文字、图片、视频、文件、语音消息、消息引用、Emoji 面板、Telegram 贴纸包、已读状态 |
| 🌐 朋友圈 | 发动态（文字+图片/视频）、点赞、评论、标签可见性控制 |
| 📰 时间线 | 小红书风格公开发帖区，双列瀑布流布局，支持匿名发帖 |
| 🔔 消息推送 | FCM + ntfy 原生推送 |
| 🌐 多语言 | 中文、英文、日语、韩语、法语、德语、俄语、西班牙语 |
| 🔑 两步验证 | Google Authenticator 兼容 TOTP，8 个恢复码 |
| 📷 扫码 | 扫二维码添加好友、加入群聊 |

### 更新日志

完整版本更新记录已迁移至 [changelog.md](changelog.md)。

2.8.5 同步公共前端 `e77042e`。管理员重置单个账号的身份后，用户可在下次通过登录验证时注册新密钥。Android 将待注册密钥保存在 Keystore 保护的原生存储中，以便在登录中断后继续。

### 2.8.5 升级与验证

账号删除和密码找回需要上游 2.6.7 或更高版本的服务端，请在升级前备份 MySQL。服务启动时会迁移 MySQL，并根据已有活动记录补齐未登录计时。首次清理在启动时执行，此后每小时检查一次。使用升级后的服务端验证删除设置、密码找回以及会话撤销。在 Android 上核对个人信息页版本、身份验证对勾、群消息签名状态及表情面板。

跨服功能需要兼容的上游服务端，部署时请包含 `b436003` 的 MySQL 群迁移修复。请在来源服务器启用公开发布，并在读取端的管理后台启用来源。升级后，已有的好友关系可在管理后台按用户或批量修复。

已有时间线封面可由服务端维护功能修复。部署上游 `2b58260` 可兼容旧上传地址，并清理已无引用的黑屏封面。

通话需要同步升级服务端和所有参与者的客户端。Android WebView 必须支持 Web Crypto、Workers 和 WebRTC 编码帧转换。

身份重置需要 2.8.5 服务端。重置会撤销现有会话，旧身份加密的历史消息可能无法读取，联系人需要重新验证新身份。

```bash
npm run test:security
npm run test:attachments
npm run test:media-cache
npm run test:federated-chat
npm run test:timeline
npm run test:i18n
npm run build
```

---

## 🔐 额外加密文本外观：工作原理与安全边界

这项功能是**建立在原有端到端加密（E2EE）之上的额外保险**，不是用文本外观代替 E2EE，也不会绕过或降低原有加密。2.8.5 私聊签名消息使用 X25519 密钥协商、XSalsa20-Poly1305 加密及 Ed25519 签名；群聊使用 Sender Key 加密及 Ed25519 签名。身份私钥和群聊 Sender Key 继续由 Android Keystore 保护。

启用后，发送的私聊消息按以下顺序处理。新群消息直接使用 Sender Key 加密和 Ed25519 签名。旧群消息如使用了文本外观加密，仍可用原密码读取。

1. 发送方先用私聊双方约定的额外密码处理消息正文。密码通过 PBKDF2-SHA-256（210,000 次迭代及随机盐）派生 AES-256-GCM 密钥；每条消息使用独立随机 IV，并通过认证标签校验完整性。
2. 额外加密后的完整数据帧（版本、盐、IV 和密文）再转换成所选的 8 种文本外观之一。这不是单纯替换字符的装饰效果，外观字符实际承载的是额外加密密文。
3. 客户端通过私聊端到端加密链路加密外观密文，并将结果与投递所需元数据一同发送。
4. 接收端执行相反流程：先用原有 私聊 E2EE 解密消息，再还原文本外观数据，并用额外密码解密出正文。

额外密码不会上传、自动同步或由服务器分发。私聊双方必须设置相同密码。文本外观不需要一致：每条消息都会携带自己的外观类型标记，接收端会自动识别并还原发送方选择的外观。例如一方发送“与佛论禅”、另一方发送“韩文”，只要额外密码相同，双方都能正常解密；每个人的外观设置只决定自己发出的密文样式。密码缺失、仍处于锁定状态或密码不一致时，消息依然能够正常发送、接收并完成原有 E2EE 解密，但应用只能显示文本外观密文，无法显示原文。

应用不会持久保存额外密码：解锁后密码只保留在当前运行内存中，本地仅保存随机盐和用于验证密码是否正确的 AES-GCM 验证数据。用户可以立即锁定，也可在应用离开前台 5、15、30 或 60 分钟后自动锁定。如果功能处于锁定状态，请在个人信息的「消息隐私」页面手动解锁。此额外层用于在原有 E2EE 之外增加一个独立的共享秘密；它不能替代强密码、设备锁、系统安全存储，也不能在设备已被完全控制且密码仍驻留内存时提供绝对保护。

## 🏗️ 技术架构

```
ppp-android/
├── android/                  # Capacitor Android 原生工程
├── src/                      # React + TypeScript 前端源码
│   ├── App.tsx               # 路由 + 鉴权守卫
│   ├── index.css             # PaperPhone 设计系统（亮色/暗色与无障碍偏好）
│   ├── main.tsx              # React 入口
│   ├── api/                  # HTTP 客户端 + WebSocket 客户端
│   ├── components/           # UI 组件（TabBar、通话覆盖层、QR码等）
│   ├── contexts/             # React Context
│   ├── crypto/               # 加密模块
│   │   ├── ratchet.ts        # ECDH + XSalsa20-Poly1305 加密
│   │   ├── keystore.ts       # Android Keystore 私钥持久化
│   │   └── groupCrypto.ts    # 群组加密（Sender Key 协议）
│   ├── hooks/                # 自定义 Hooks
│   │   └── useGroupCall.ts   # LiveKit 群组会议与主持控制
│   ├── i18n/                 # 多语言支持
│   ├── pages/                # 页面组件
│   ├── store/                # Zustand 状态管理
│   └── utils/                # 工具函数
│       ├── messagePayload.ts # 消息正文与引用信息的兼容编码
│       ├── offlineCache.ts   # 按账户隔离的数据与媒体离线缓存
│       ├── stickerCache.ts   # Telegram 贴纸持久化缓存
│       └── session.ts        # 会话终止信号识别与安全退出
├── capacitor.config.ts       # Capacitor 配置
├── vite.config.ts            # Vite 构建配置
├── package.json              # 依赖管理
└── google-services.json      # Firebase 配置（FCM 推送）
```

### 技术栈

- **前端框架**：React 19 + TypeScript 5.7
- **构建工具**：Vite 6
- **状态管理**：Zustand 5
- **原生桥接**：Capacitor 8（Android）
- **加密库**：libsodium-wrappers-sumo（WebAssembly，Curve25519 / XSalsa20-Poly1305）
- **兼容加密依赖**：保留 crystals-kyber-js；2.8.5 签名消息路径使用 X25519，当前注册接口的 `kem_pub` 实际承载 Ed25519 签名公钥，不代表已启用抗量子密钥注册。
- **视频通话**：LiveKit SFU，客户端 SDK 2.26.3（私聊与群组会议）
- **推送通知**：Firebase Cloud Messaging (FCM)
- **UI 图标**：Lucide React
- **动画**：Lottie Web
- **二维码**：qrcode + jsqr

---

## 🚀 快速开始

### 前置要求

- [Node.js](https://nodejs.org/) ≥ 22.22
- [Android Studio](https://developer.android.com/studio) + Android SDK
- JDK 21（项目 Gradle 配置使用 Temurin 21）
- Android SDK Platform 36；当前 `minSdkVersion 24`、`targetSdkVersion 36`

### 安装与构建

```bash
# 1. 克隆仓库
git clone <repo-url> && cd ppp-android

# 2. 安装依赖
npm ci

# 3. 构建前端
npm run build

# 4. 同步到 Android 工程
npx cap sync android

# 5. 在 Android Studio 中打开
npx cap open android
```

### 开发模式

```bash
# 启动前端开发服务器
npm run dev

# 在另一个终端运行 Android 实时重载
npx cap run android --livereload --external
```

> **注意**：开发模式下需要配置后端服务器地址。可在登录页面手动输入后端地址，例如 `https://your-server.com`。

---

## 🔧 配置说明

### Capacitor 配置

核心配置位于 [capacitor.config.ts](capacitor.config.ts)：

| 配置项 | 值 | 说明 |
|--------|-----|------|
| `appId` | `com.fm619.paperphoneplus` | Android 应用包名 |
| `appName` | `PaperPhonePlus` | 应用显示名称 |
| `webDir` | `dist` | 前端构建输出目录 |
| `androidScheme` | `https` | WebRTC 和 crypto API 需要 HTTPS |

### Firebase 推送配置

1. 在 [Firebase Console](https://console.firebase.google.com) 创建项目并添加 Android 应用
2. 下载 `google-services.json` 并放置在项目根目录
3. 在后端服务器配置 FCM 凭据（参见[上游文档](https://github.com/619dev/Paperphone-plus#配置-fcmcapacitor-原生-android-app)）

---

## 📦 构建发布

### 构建 Release APK/AAB

```bash
# 构建前端
npm run build

# 同步到 Android 工程
npx cap sync android

# 检查 Android 原生代码并构建测试包
cd android
./gradlew --no-daemon assembleDebug lintRelease

# 配置正确的签名环境变量后生成 Google Play AAB 和侧载 APK
./gradlew --no-daemon bundleRelease assembleRelease
```

### 签名配置

发布签名使用 `paperphone-release.keystore`，密码由 `KEYSTORE_PASSWORD` 和 `KEY_PASSWORD` 环境变量提供；请在本机安全设置，勿将凭据提交到仓库。生成正式发布包前必须提供与现有密钥库匹配的正确凭据，勿依赖回退密码。

应用版本为 `2.8.5`，Google Play `versionCode` 为 `28005`；个人信息页面底部显示 `PaperPhonePlus v2.8.5`。正式构建启用 R8，原生库仅允许 `arm64-v8a`。AAB 位于 `android/app/build/outputs/bundle/release/app-release.aab`，APK 位于 `android/app/build/outputs/apk/release/app-release.apk`。Google Play 使用 AAB，GitHub Releases 提供签名 APK。

---

## 🔗 相关项目

| 项目 | 说明 |
|------|------|
| [Paperphone-plus](https://github.com/619dev/Paperphone-plus) | 上游主仓库（前端 + 后端） |
| [ppp-win](https://github.com/619dev/ppp-win) | Windows 桌面客户端 |
| [ppp-mac](https://github.com/619dev/ppp-mac) | Mac 桌面客户端 |

---

## 🔒 安全模型

- 身份私钥、群组 Sender Key 和身份信任记录由 Android Keystore 支持的原生安全存储保护；聊天缓存按账户加密，解密正文仅保留在运行内存中。
- 私聊使用逐消息临时 X25519 密钥和 XSalsa20-Poly1305 加密，Ed25519 签名绑定发件人、收件人、消息类型及密文；群聊签名还绑定群组、密钥版本及消息上下文。
- 私聊双向验证使用共享文本外观密码保护挑战和回执。群消息签名以服务端公布的公钥为校验依据，成员变更时轮换 Sender Key。
- 服务器可见密文、公开身份/签名密钥及投递元数据。消息签名不会对上传文件本身实施端到端加密。
- 详细协议、安全边界和人工验收步骤见 [tests/README.md](tests/README.md)。

---

## 📄 开源许可

本项目基于 [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE) 开源，与上游仓库 [619dev/Paperphone-plus](https://github.com/619dev/Paperphone-plus) 保持一致。

简而言之：
- ✅ 个人和企业均可自由部署和使用
- ✅ 允许修改代码
- ⚠️ 修改后通过网络提供服务时，必须公开修改后的源代码
- ⚠️ 衍生作品必须使用相同协议（AGPL-3.0）
- ⚠️ 必须保留原始版权声明和许可信息

完整协议文本请参阅 [LICENSE](LICENSE) 文件。

---

## 🤝 贡献

欢迎通过 Issue 和 Pull Request 参与贡献！

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/your-feature`)
3. 提交更改 (`git commit -m 'Add your feature'`)
4. 推送到分支 (`git push origin feature/your-feature`)
5. 创建 Pull Request

---

## 📬 联系方式

- Telegram 群组：https://t.me/+vHJtvWJY_gEyMTUx
- 上游仓库 Issues：https://github.com/619dev/Paperphone-plus/issues
