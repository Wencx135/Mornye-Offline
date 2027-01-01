# 离线化改动说明

基于上游 [Mornye](https://github.com/mornyeapp/Mornye) commit
`aa3a6c674ecab133d20a797e207d8a997dea9fa7`（5.6.7+187）。
包名 `com.zarz.mornye.offline`，应用名「Mornye 离线版」，
versionName 带 `-offline` 后缀，可与官方版共存安装。

## 硬保证：无联网权限

AndroidManifest 中以下权限用 `tools:node="remove"` 强制移除
（库 manifest 合并也带不回来），最终 APK 用 aapt 验证无 INTERNET：

`INTERNET`、`ACCESS_NETWORK_STATE`、`ACCESS_WIFI_STATE`、
`ACCESS_LOCAL_NETWORK`、`CHANGE_WIFI_MULTICAST_STATE`、
`RECORD_AUDIO`、`REQUEST_INSTALL_PACKAGES`

（注：`FOREGROUND_SERVICE_CONNECTED_DEVICE` 保留，它是 USB DAC
直出播放的前台服务类型权限，属本地硬件非联网。）

即使用户恢复了官方版备份（带扩展、订阅、Link 配对、scrobbler 账号），
操作系统层也发不出任何网络请求。

## 真删（入口与调用路径删除）

- 底栏只剩 Home / Library / Settings：Search、Repo/Store、Radio 标签删除，
  `requestSearch`、听歌识曲请求直接丢弃；启动页选项、设置/Radio 切换行删除
- 设置顶层分类删除：Donate、Network Storage、Link、Download、Extensions、
  Podcasts/Spoken、Accounts、Devices、Quality、Sources
  （Material places 同步过滤，设置搜索目录同步删条目）
- 设置子页行删除：在线歌词源/AI 翻译/逐字模型包、元数据 provider、
  Discord/Last.fm/Libre.fm/ListenBrainz、扩展商店/自动更新/验证浏览器/
  更新检查/更新渠道、重新 enrich/在线找封面/艺人图片、网络下载目的地、
  下载目录/命名/文件夹组织、下载标签设置、下载/播客/版本通知、下载小组件、
  缓存修复封面（会下载封面）、关于页捐赠与全部外链（贡献者头像改本地图标）
- AndroidManifest：Cast provider、ML Kit 条码 meta-data、
  Spotify/Deezer/Tidal/YouTube Music 深链、`mornye://` 深链、分享文本 intent、
  DownloadService/VersionCheckService/RecognizeTileService/
  LinkConnectionService/DlnaService/下载队列小组件全部删除；
  **音频服务 `com.ryanheise.audioservice.AudioService` 声明必须保留**
  （mediaPlayback|connectedDevice，connectedDevice 供 USB DAC 直出），
  删掉它 AudioService.init 绑定失败、点击播放静默无反应；
  WorkControlReceiver 同样保留（后台扫描通知的取消动作）
- 快捷方式只剩 Shuffle / Loved（Dart + Kotlin 两侧）
- 引导删除 Extensions/Find/Save 导览步，Nearby 权限票关闭
- Home：在线区块（downloads/link/播客/电台/推荐/新发行等）不可见且编辑页
  加不回来；快捷方式默认换 Loved 且过滤在线项；
  空库首屏的找歌/服务器/设备入口删除
- 歌曲菜单中心过滤（MenuLayout + showContextMenu）：
  download/downloadNext/wishlist/website/downloadEpisode/findDetails/findLyrics
  全部不出现；专辑头部下载按钮、演唱会按钮、音频输出 Cast/DLNA/Link 行删除，
  只留本机输出
- 分享只分享歌名文本，删分享链接行；试听按钮、相关推荐、补齐缺失歌曲、
  Wishlist 磁贴、乐库内嵌待下载行删除
- AutoEq 入口删除（数据在线拉取、曲线只存内存，无法离线保留；手动 EQ 保留）

## 禁用/不可达（代码保留，路径掐断）

逐行删光在线代码会连锁编译错误，以下采用掐断调用路径 + 强制开关 +
无 INTERNET 权限兜底：

- 启动版本检查、远程公告：函数开头 return
  （原实现先请求后查开关，只改默认值不够）
- 设置强制关（默认值+反序列化+copyWith 三处）：checkForUpdates、
  autoUpdateExtensions、podcastAutoRefresh、homeRecommendations、
  homeFeedProvider='__off__'、showRadioTab、showExtensionStore
- 扩展自动更新仓库刷新、扩展健康检查：开头 return
- 恢复的下载队列强制暂停，不自动续下
- Mornye Link：`linkClientSupportedProvider` 恒 false，
  整套配对/同步/host 不启动
- Discord presence、Last.fm/Libre.fm/ListenBrainz scrobbler：不再 bind
- 分享链接解析 `_handleSharedUrl`、深链监听：不处理
  （分享音频文件进来播放保留）
- 在线歌词：`canSearchOnline` 恒 false，详情页/编辑页在线找歌词函数掐断、
  按钮删除；AI 翻译 `lyricsAiReady` 恒 false
- 艺人图片在线搜图 provider 返回空；人声分离模型下载掐断
  （offerSongPartsModel 恒 false，设置页下载按钮删除）
- 在线专辑/艺人页、扩展系统、下载引擎、Radio、播客、NAS/DLNA/Cast
  实现代码仍在包内，但无入口可达；点艺人/专辑走本地页

## 保留的离线功能

本地乐库扫描、播放器（队列/歌单/睡眠定时/AutoMix）、内嵌与文件歌词、
手动均衡器、USB DAC 比特完美/直出、本地听歌统计/Rewind、本地备份恢复、
USB 传歌到播放器、本地有声书、手动改标签/编辑详情、M3U 导入、
分享音频文件播放。

## 已知问题 / 取舍

- AutoEq 删除（在线数据）；逐字歌词模型包、人声分离模型未预置，
  全新安装无此功能；官方版已下载的模型不会带过来（包名不同、数据隔离）
- 恢复官方版备份后，个别恢复数据（如远程封面 URL）会加载失败显示占位，
  不影响本地播放
- 扩展后端初始化保留（本地乐库扫描与之耦合），无扩展时纯本地
- 只验证了 Android arm64 构建；iOS / 桌面端未经离线化测试

## 跟随上游更新

把 offline-only 改动 rebase/merge 到上游新 commit，冲突点多为上述中心闸门
文件，逐个保留离线逻辑即可；版本号随上游 pubspec 自动走，
build 号需递增以便覆盖安装。
