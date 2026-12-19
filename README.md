# ReelDock Support

**ReelDock** is a native iOS client for managing and browsing your self-hosted personal media libraries (**Jellyfin**, **Emby**, and **Amane NAS**).

- **Support Website**: https://jjlian197.github.io/reeldock-support/
- **Privacy Policy**: [PRIVACY.md](PRIVACY.md) ([HTML](https://jjlian197.github.io/reeldock-support/privacy.html))
- **Contact Email**: lianjie1101@gmail.com
- **Issue Tracker**: [GitHub Issues](https://github.com/jjlian197/reeldock-support/issues)

---

## Quick Start

1. **Try Offline Demo Mode (No Server Required)**  
   Launch ReelDock and tap **“先体验演示片库”** in the welcome guide (or **“体验演示片库”** on the Servers screen) to explore the poster wall, seasons/episodes, media details, and search without connecting a server.
2. **Connect Your Media Server**  
   Tap **+** on the Servers screen, choose **Jellyfin**, **Emby**, or **Amane**, and enter your server URL (LAN HTTP or public HTTPS) and credentials. Passwords are used only to authenticate directly with your server; access tokens are stored securely in the iOS Keychain.
3. **Playback & External Players**  
   ReelDock supports built-in native playback (`AVPlayer`) as well as one-tap handoff to installed external video players (**Infuse**, **VidHub**, **VLC**, **SenPlayer**, and **nPlayer**).

## ReelDock Pro (In-App Purchase)

The free tier includes 1 server connection, full media browsing, search, playback, external player handoff, and offline Demo Mode.

**ReelDock Pro** unlocks:
- Unlimited server connections (Jellyfin / Emby / Amane)
- Native NAS media organization workflow (preview paths, conflict check, confirm & task tracking)

Available plans (processed exclusively by Apple StoreKit 2):
- **Monthly Subscription** — auto-renewable, billed monthly
- **Yearly Subscription** — auto-renewable, billed yearly
- **Lifetime Unlock** — one-time non-consumable purchase

You can manage or cancel auto-renewable subscriptions anytime in **iOS Settings → Apple Account → Subscriptions**. Use **Restore Purchases (恢复购买)** inside ReelDock to restore previous purchases on a new device.

## FAQ

**Does ReelDock host or provide movies/TV shows?**  
No. ReelDock is strictly a client application. Users connect only to media libraries stored on their own self-hosted servers.

**How do I delete my saved server credentials?**  
On the Servers screen, swipe left on a server (or long-press it) and choose **Delete**. This immediately removes the local server profile, Keychain access token, and associated cached data.

**Why can't I connect to my LAN HTTP server?**  
Make sure you allowed Local Network access for ReelDock in **iOS Settings → Privacy & Security → Local Network**, and verify that your phone and server are on the same network.

---

## 中文支持说明

**ReelDock** 是一款面向自托管私有媒体库（**Jellyfin**、**Emby** 与 **Amane NAS**）的原生 iOS 客户端。

- **使用入门**：无需服务器即可在首次引导或服务器页面点击 **「体验演示片库」** 完整体验界面；添加真实服务器时支持局域网 HTTP 与公网 HTTPS，凭据仅存于本地 iOS 钥匙串。
- **播放与外部播放器**：内置原生播放器，并支持一键唤起 Infuse、VidHub、VLC、SenPlayer、nPlayer 等外部播放器。
- **订阅与恢复购买**：免费版支持连接 1 台服务器与全部基础浏览/播放功能；Pro 版通过 Apple StoreKit 2 提供包月、包年与永久买断方案，可随时在系统「设置 → Apple 账户 → 订阅」管理自动续费，或在 App 内点击「恢复购买」。
- **反馈与技术支持**：如有使用问题或建议，请提交 [GitHub Issue](https://github.com/jjlian197/reeldock-support/issues) 或发送邮件至 **lianjie1101@gmail.com**。
