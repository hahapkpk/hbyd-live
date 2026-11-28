# hbyd-live

湖北移动 魔百和 **M301H**（海思 Hi3798MV300 / Android 4.4.2 / BesTV 桌面）上的 **117 个直播频道**，以及一份可直接给其它电视盒子订阅的 m3u。

## 文件

| 文件 | 内容 |
|---|---|
| `hbyd-live.m3u` | 117 个台的订阅列表，**114 个台可用**（101 个走湖北移动 CDN 直连，13 个走公共源兜底） |
| `hbyd_channels.json` | 盒子上的原始频道表（编号 / 名称 / 移动频道码 `Umai:CHAN/...`） |

## 订阅地址

```
https://raw.githubusercontent.com/hahapkpk/hbyd-live/main/hbyd-live.m3u
```

TVBox / TiviMate / DIYP / MyTV 直接填这个地址即可。EPG 已内置：
`x-tvg-url="https://live.fanmingming.com/e.xml"`。

## 地址是怎么来的

盒子客户端播放时用的是带签名的地址，没法复用：

```
http://huaweicdn.hb.chinamobile.com/PLTV/88888888/224/<id>/index.m3u8?accountinfo=~~V2.0~<每次现签>&GuardEncType=2
```

同一个频道在湖北移动的 ZTE CDN 上还有一个**不带 token** 的入口，用盒子数据库里的频道码直接拼得出来：

```
http://ztecdn.hb.chinamobile.com:6060/170000001115/UmaiCHAN<频道码去掉分隔符>/index.m3u8?m3u8_level=2
```

例：CCTV-1 的频道码是 `Umai:CHAN/111128@BESTV.SMG.SMG`，对应
`…/UmaiCHAN111128BESTVSMGSMG/index.m3u8?m3u8_level=2`。

这条路上限是**移动家宽**（CDN 按运营商网络放行）；联通/电信宽带访问不到时，m3u 里的公共源兜底条目仍然可用。

## 覆盖情况

- **101 台**：湖北移动 CDN 直连，含全部 CCTV、主要卫视、**湖北经视 / 湖北综合 / 湖北垄上 / 湖北影视 / 湖北教育**等本地台。
- **13 台**：公共源兜底（湖南卫视、重庆卫视、贵州卫视、宁夏卫视、海南卫视、四川卫视、山西卫视、西藏卫视、内蒙古卫视、新疆卫视、青海卫视、河北卫视、兵团卫视）。
- **3 台缺失**：BRTV 卡酷少儿、睛彩篮球、睛彩竞技（前两个的频道码不是 `Umai:CHAN` 格式，第三个没找到可用源）。

公共源会失效；直连的 101 个台不依赖第三方，稳定性由移动 CDN 决定。

## 复现

```bash
adb connect <盒子IP>:30016
adb shell "sqlite3 /data/data/com.bestv.ott.baseservices/databases/channellist.db \
  'select no,name,channelcode from channellist'"
```

拿到频道码后按上面的规则拼地址，用 ffmpeg 验证是否真的出流：

```bash
ffmpeg -v error -t 2 -i "<地址>" -f null -
```

## 说明

仅用于家庭自用与测试，请勿商用。本仓库不存储任何流媒体内容，所有地址归运营商所有。