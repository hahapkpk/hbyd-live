# hbyd-live

湖北移动 魔百和 **M301H**（海思 Hi3798MV300，Android 4.4.2，BesTV 百视通桌面）的直播频道清单，以及一份可直接给其它电视盒子订阅的 m3u。

## 文件

| 文件 | 内容 |
|---|---|
| `hbyd-live.m3u` | 52 个频道的可播源（CCTV 全套 + 各省卫视 + 金鹰卡通），每个频道 1–3 条，均已验证到 TS 分片 |
| `hbyd_channels.json` | 盒子上真实的 **117 个频道**清单（编号 / 名称 / 移动频道码 `Umai:CHAN/...`） |

## 订阅地址

```
https://raw.githubusercontent.com/hahapkpk/hbyd-live/main/hbyd-live.m3u
```

TVBox / TiviMate / DIYP / MyTV 都可直接填这个地址。EPG 已内置在 m3u 头部：
`x-tvg-url="https://live.fanmingming.com/e.xml"`。

## 覆盖情况

- **52 / 117** 个频道有可用的公共源。
- 未覆盖的 65 个是：湖北本地台（湖北经视、湖北综合、垄上、影视、教育、公共）、CGTN 各语种、中国教育 1/2/4、以及 CHC / 睛彩 / 乐游 / 游戏风云 / 梨园 等付费与测试频道。这些在盒子上能看（走移动 IPTV 专网），但公网没有稳定源；`hbyd_channels.json` 里保留了它们的频道码，方便以后自己补。
- 公共源会失效。本文件里每条 URL 在 **2026-11-28 17:45 CST** 都做过「跟随 master playlist → 取到首块 TS 分片（0x47 同步字节）」的验证，不是只看 HTTP 200。

## 为什么不能直接把盒子自己的播放地址扒出来用

盒子播放的是移动 IPTV 流，地址形如：

```
http://huaweicdn.hb.chinamobile.com/PLTV/88888888/224/<channelid>/index.m3u8?accountinfo=~~~V2.0~<签名>&GuardEncType=2&tenantId=8601
```

- `accountinfo` 是**每次播放时由移动鉴权服务现签**的（含设备 ID、时间戳、频道码），分钟级过期；
- 裸地址（不带签名）请求会 `302` 到一个带 `hms_devid`/`RTS` 的地址，然后 `403`；
- 所以抓到的地址只能给**同一台盒子**当场用，做进静态 m3u 在别的设备上放不了。

想复刻这条链路，需要像客户端那样带账号鉴权去换签名地址，属于另做一个播放器的范畴，不在本仓库范围。

## 复现方式

```bash
# 1. 盒子开 ADB 后用 root 取出频道库
adb connect <盒子IP>:30016
adb shell "sqlite3 /data/data/com.bestv.ott.baseservices/databases/channellist.db \
  'select no,name,channelcode from channellist'"

# 2. 公共源取自 best-fan/iptv-sources 的 cn_all_status.m3u8，按频道名对齐后逐条验证
```

## 说明

所有播放源均收集自互联网，仅供个人测试与家庭使用，请勿商用。本仓库不存储任何流媒体内容。