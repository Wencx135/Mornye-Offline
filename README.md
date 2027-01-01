# Mornye Offline（Mornye 离线版）

> **非官方 fork，与上游 Mornye 项目及作者无隶属关系。**
> Unofficial offline-only fork of [Mornye](https://github.com/mornyeapp/Mornye). Not affiliated with the upstream project or its author.

Mornye 本身是一个很好用的本地音乐播放器（Flutter + Rust，开源、无广告、无订阅），
但它也带了大量在线功能：扩展商店、下载、在线搜索、电台、播客、听歌识曲、
在线歌词、NAS、投放、Discord / Last.fm 等等。如果你只想安安静静听自己手机里的歌，
这些入口只会碍事。

这个 fork 把在线功能全部删掉或掐断，并从安装包里**移除了 `INTERNET` 权限**——
不是「默认不联网」，而是操作系统层面根本发不出网络请求。

## 删了什么

- 底栏只剩 **Home / Library / Settings**：Search、Repo/Store、Radio 标签删除
- 扩展系统入口、下载、在线搜索信息流
- 电台、播客在线订阅、听歌识曲
- 在线歌词源、AI 歌词翻译、逐字歌词模型包下载
- 在线元数据 / 封面补全、艺人图片在线搜索、演唱会信息
- NAS / SMB / WebDAV / Subsonic 网络存储、DLNA / Cast 投放、Mornye Link 设备互联
- Discord、Last.fm / Libre.fm / ListenBrainz
- 更新检查、远程公告、捐赠与关于页外链、深链与分享链接解析
- AutoEq（耳机曲线数据是在线拉取的，无法离线保留；手动均衡器保留）

一部分在线模块的代码仍留在包内（逐行删光会引发连锁编译错误），
但入口和调用路径已全部掐断，且没有联网权限，属于不可达的死代码。
细节见 [OFFLINE_CHANGES.md](OFFLINE_CHANGES.md)。

## 保留了什么

- 本地乐库扫描（歌曲 / 专辑 / 艺人 / 歌单）、重复歌曲检查
- 播放器：队列、歌单、睡眠定时、AutoMix、锁屏播放器
- 内嵌与文件歌词、手动均衡器
- **USB DAC 比特完美 / 直出**（含 DSD，视 DAC 而定）
- 本地听歌统计与 Rewind、本地备份恢复
- USB 传歌到便携播放器 / SD 卡、本地有声书、手动改标签、M3U 导入

## 与官方版的关系

- 包名改为 `com.zarz.mornye.offline`，应用名「Mornye 离线版」，
  可与官方版**共存安装**，数据互不影响（官方版的设置/模型不会带过来，
  可用本地备份功能迁移设置与歌单）
- 基于上游 commit `aa3a6c6`（Mornye 5.6.7），离线化改动见
  [OFFLINE_CHANGES.md](OFFLINE_CHANGES.md)；上游原 README 保存在
  [README.upstream.md](README.upstream.md)
- 已在小米 15 上实测：安装、扫描本地 FLAC、播放均正常

## 下载

到本仓库的 **Releases** 页面下载 `Mornye-offline-arm64.apk`（arm64，约 98 MB）。
安装时系统提示「未知来源」属正常现象（非应用商店分发）。
Release 说明里附有 SHA256，可自行校验。

> 注意：Release APK 用维护者自己的签名密钥签名。自行编译的版本签名不同，
> 不能覆盖安装 Release 版（需先卸载，数据会丢失，请先备份）。

## 自行编译

工具链版本以仓库内文件为准：

- Flutter：`.fvmrc`（3.50.4）
- Rust：`rust_backend/rust-toolchain.toml`（1.101.0）
- Android SDK / NDK / JDK：见 `.github/workflows/ci.yml` 与上游
  [CONTRIBUTING.md](CONTRIBUTING.md)

```bash
# 首次准备（与上游相同）
dart scripts/prepare_flutter_sdk.dart
flutter pub get
dart scripts/gen_l10n.dart

# 只编 arm64、Lite 构建（不含 Discord SDK）
export MORNYE_RUST_ANDROID_ABIS=arm64-v8a
bash scripts/build_android.sh --lite --target lib/main.dart
```

签名（可选）：复制 `android/key.properties.example` 为 `android/key.properties`
并填入你自己的 keystore 信息；不填则使用默认的本地构建签名方式
（见 `android/app/build.gradle.kts` 中的说明）。
`key.properties` 与 keystore 文件已被 `.gitignore` 覆盖，**不要提交到仓库**。

## 已知取舍

- 没有 AutoEq、逐字歌词模型包、人声分离模型（都依赖在线下载，未预置）
- 恢复官方版备份后，个别远程封面 URL 会加载失败显示占位图，不影响本地播放
- 只提供 Android arm64 构建；iOS / 桌面端未做离线化适配（代码保留上游原样，
  但未经测试）

## 许可与致谢

本项目是 [Mornye](https://github.com/mornyeapp/Mornye) 的衍生作品，
按 **GNU Lesser General Public License v3.0（LGPL-3.0）** 发布，
与上游一致；`LICENSE`、`COPYING`、`NOTICE` 保持上游原样，第三方组件保留各自许可。

感谢原作者 zarzet 及 Mornye 的所有贡献者做出了这么好用的播放器。
如果你需要在线功能，请直接使用官方版 Mornye。

---

## English summary

Mornye Offline is an unofficial, offline-only fork of
[Mornye](https://github.com/mornyeapp/Mornye) (based on upstream 5.6.7,
commit `aa3a6c6`). All online features — extensions, downloads, online search,
radio, podcasts, song recognition, online lyrics/metadata, NAS, DLNA/Cast,
device linking, Discord/Last.fm, update checks, and AutoEq — are removed or
disabled, and the `INTERNET` permission is stripped from the APK, so the app
cannot make network requests at the OS level. Local library, player, file
lyrics, manual EQ, USB DAC bit-perfect output, local stats and backups remain.
Package name `com.zarz.mornye.offline` coexists with the official app.
Download the arm64 APK from Releases, or build it yourself (see above).
Licensed under LGPL-3.0, same as upstream. All credit for the player itself
goes to the upstream author and contributors.
