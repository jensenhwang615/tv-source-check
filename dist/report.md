# 源可用性报告

检测时间: 2026-11-29 22:43 (UTC+8)　耗时 105s

**共 332 条 · 可用 128 (43%) · 失效 158 · 可疑 12 · 被限流 32 · 跳过 2**

## 按分组

| 分组 | 可用 / 总数 | 被限流 | 可用率 |
|---|---|---|---|
| 香港 | 39 / 120 | 11 | 36% |
| 广东 | 19 / 92 | 6 | 22% |
| 央视 | 46 / 75 | 2 | 63% |
| 体育 | 19 / 32 | 6 | 73% |
| 体育·国际免费 | 5 / 6 | 0 | 83% |
| 体育·足球(第三方) | 0 / 4 | 4 | — |
| Sports | 0 / 2 | 2 | — |
| 体育·国内 | 0 / 1 | 1 | — |

## 被限流（不是失效）

以下 32 条来自 `8.138.7.223`, `ali.hlspull.yximgs.com`, `bantel-cdn1.iptvperu.tv`, `barinaslive1.boldmss.com`, `bp-livetytv.bestv.cn`, `di-g7ij0rwh.vo.lswcdn.net`, `di-yx2saj20.vo.lswcdn.net`, `gcalic.v.myalicdn.com`, `gcksc.v.kcdnvip.com`, `go.bkpcp.top`, `hoytv-live-stream.hoy.tv`, `lilac19.pontiscloud.com`, `livepull-tcms.sztv.com.cn`, `pili-live-rtmp.tvliving.gdmztv.com`, `rthktv31-live.akamaized.net`, `rthktv32-live.akamaized.net`, `rthktv33-live.akamaized.net`, `rthktv34-live.akamaized.net`, `rthktv35-live.akamaized.net`, `t.061899.xyz`, `zdf-hls-19.akamaized.net`。这些地址此前实测可播，本次是本机 IP 被站点限流/封锁才失败；**已保留在 valid.m3u 里**，换个 IP（家里宽带、手机热点）通常就能看。


## 失效 / 可疑明细

| 频道 | 分组 | 状态 | 原因 | 延迟 |
|---|---|---|---|---|
| 广东大湾区 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 河源公共 | 广东 | DEAD | HTTP 404 | 1811ms |
| 河源综合 | 广东 | DEAD | HTTP 404 | 1309ms |
| 珠江卫视 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 番禺综合 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广东卫视 | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 guangdonghd \u6ca1\u6709\u914d\u7f6e\u4efb\u4f5 | 66ms |
| 珠江频道 | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 zhujianghd \u6ca1\u6709\u914d\u7f6e\u4efb\u4f55 | 35ms |
| 广东体育 | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 guangdongty \u6ca1\u6709\u914d\u7f6e\u4efb\u4f5 | 34ms |
| 深圳卫视 | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 shenzhenhd \u6ca1\u6709\u914d\u7f6e\u4efb\u4f55 | 34ms |
| 深圳卫视 (线路2) | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 szws \u6ca1\u6709\u914d\u7f6e\u4efb\u4f55\u670d | 53ms |
| 深圳都市 | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 szmv \u6ca1\u6709\u914d\u7f6e\u4efb\u4f55\u670d | 34ms |
| 南方卫视 | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 nanfang \u6ca1\u6709\u914d\u7f6e\u4efb\u4f55\u6 | 34ms |
| 广东公共 | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 gdgg \u6ca1\u6709\u914d\u7f6e\u4efb\u4f55\u670d | 34ms |
| 广东影视 | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 gdys \u6ca1\u6709\u914d\u7f6e\u4efb\u4f55\u670d | 34ms |
| 广东都市 | 广东 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 gdds \u6ca1\u6709\u914d\u7f6e\u4efb\u4f55\u670d | 39ms |
| 翡翠台 | 香港 | DEAD | 超时 >8.0s | -ms |
| 翡翠台 (线路2) | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 明珠台 (线路2) | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| Sportitalia（意大利官方免费） | 体育·国际免费 | DEAD | 超时 >8.0s | -ms |
| CCTV-世界地理 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-兵器科技 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-卫生健康 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-央视台球 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-央视高网 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-女性时尚 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-怀旧剧场 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-文化精品 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-电视指南 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-第一剧场 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-风云剧场 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-风云足球 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-风云音乐 | 央视 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV发现之旅 | 央视 | DEAD | HTTP 429 | 1482ms |
| CCTV老故事 | 央视 | DEAD | HTTP 429 | 845ms |
| CGTN Documentary English Ⓢ | 央视 | DEAD | 变体: 连接失败/DNS 解析不了 | 479ms |
| CGTN Español | 央视 | DEAD | 变体: 连接失败/DNS 解析不了 | 3ms |
| CGTN Français | 央视 | DEAD | 变体: 连接失败/DNS 解析不了 | 45ms |
| CGTN Pусский | 央视 | DEAD | 变体: 连接失败/DNS 解析不了 | 3ms |
| 东莞生活资讯 | 广东 | DEAD | HTTP 404 | 10067ms |
| 云浮公共 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 云浮综合 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 南方卫视 | 广东 | DEAD | 超时 >8.0s | -ms |
| 嘉佳卡通 | 广东 | DEAD | 超时 >8.0s | -ms |
| 大湾区卫视 | 广东 | DEAD | HTTP 429 | 833ms |
| 大湾区卫视 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广东-广州塔与海心桥视角 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广东-车八岭国家级自然保护区 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 广东公共 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 广东卫视 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 广东卫视 | 广东 | DEAD | HTTP 429 | 858ms |
| 广东卫视 | 广东 | DEAD | HTTP 404 | 1565ms |
| 广东卫视4K | 广东 | DEAD | HTTP 404 | 1962ms |
| 广东大湾区 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 广东少儿 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广东影视 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广东文化 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 广东新闻 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广东民生 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广东经济科教 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广州影视 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广州法治 | 广东 | DEAD | 超时 >8.0s | -ms |
| 广州竞赛 | 广东 | DEAD | 变体: HTTP 403 | 488ms |
| 河源公共 | 广东 | DEAD | HTTP 404 | 1308ms |
| 河源综合 | 广东 | DEAD | HTTP 404 | 1308ms |
| 深圳东部 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 深圳众创TV | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 深圳卫视 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 深圳卫视 | 广东 | DEAD | HTTP 404 | 1310ms |
| 深圳卫视 | 广东 | DEAD | HTTP 500 | 1660ms |
| 深圳卫视4K | 广东 | DEAD | HTTP 404 | 3008ms |
| 深圳龙岗 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 清新公共 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 清新综合 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 珠江卫视 | 广东 | DEAD | 超时 >8.0s | -ms |
| 珠江卫视 | 广东 | DEAD | 超时 >8.0s | -ms |
| 珠海生活 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 番禺综合 | 广东 | DEAD | 超时 >8.0s | -ms |
| 阳江公共 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 阳江公共 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 阳江公共 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 阳江公共 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 阳江综合 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 阳江综合 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 阳江综合 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 阳江综合 | 广东 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 魅力广东 | 广东 | DEAD | 超时 >8.0s | -ms |
| BSTV (Hong Kong) (576p) | 香港 | DEAD | 超时 >8.0s | -ms |
| Canal Macau | 香港 | DEAD | 超时 >8.0s | -ms |
| Golden Jade (1080p) | 香港 | DEAD | 超时 >8.0s | -ms |
| HOY资讯台 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| Jade (1080p) | 香港 | DEAD | 超时 >8.0s | -ms |
| Phoenix Chinese Channel (720p) | 香港 | DEAD | 超时 >8.0s | -ms |
| Phoenix InfoNews Channel (720p) | 香港 | DEAD | 超时 >8.0s | -ms |
| TDM Entertainment | 香港 | DEAD | 超时 >8.0s | -ms |
| TDM Information | 香港 | DEAD | 超时 >8.0s | -ms |
| TDM Ou Mun | 香港 | DEAD | 超时 >8.0s | -ms |
| TDM Sport | 香港 | DEAD | 超时 >8.0s | -ms |
| TVB Finance (Sports & Information Channel) | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| TVB J1 | 香港 | DEAD | HTTP 409 | 545ms |
| TVB News Channel | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| TVB Plus | 香港 | DEAD | 变体: 连接失败/DNS 解析不了 | 511ms |
| TVB Plus | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| TVB Plus | 香港 | DEAD | 变体: HTTP 502 | 173ms |
| TVBS欢乐台 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| TVB无线新闻 | 香港 | DEAD | HTTP 523 | 3408ms |
| TVB无线新闻（备用） | 香港 | DEAD | 超时 >8.0s | -ms |
| TVB无线星河 | 香港 | DEAD | 超时 >8.0s | -ms |
| TVB明珠台 | 香港 | DEAD | 响应体为空 | 3178ms |
| TVB星河 | 香港 | DEAD | 变体: 连接失败/DNS 解析不了 | 580ms |
| TVB生活台 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| TVB翡翠台 | 香港 | DEAD | HTTP 404 | 1310ms |
| TVB翡翠台 | 香港 | DEAD | HTTP 523 | 3213ms |
| TVB翡翠台（备用） | 香港 | DEAD | 超时 >8.0s | -ms |
| VIUTV1 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| Viu6 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| iHOY 爱历史 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 凤凰中文台 | 香港 | DEAD | HTTP 404 | 1815ms |
| 凤凰中文高清 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 凤凰卫视 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 凤凰电影 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 凤凰资讯 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 凤凰资讯台 | 香港 | DEAD | HTTP 404 | 1310ms |
| 凤凰资讯高清 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 凤凰香港 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 凤凰香港台 | 香港 | DEAD | HTTP 404 | 1310ms |
| 华丽翡翠台 | 香港 | DEAD | HTTP 523 | 3206ms |
| 华丽翡翠台 | 香港 | DEAD | 变体: 连接失败/DNS 解析不了 | 351ms |
| 房山无线频道 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 房山有线频道 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 无线新闻台 | 香港 | DEAD | 超时 >8.0s | -ms |
| 明珠台 | 香港 | DEAD | 超时 >8.0s | -ms |
| 明珠台 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 明珠台 | 香港 | DEAD | 超时 >8.0s | -ms |
| 有线新闻 | 香港 | DEAD | 超时 >8.0s | -ms |
| 港台电视31 | 香港 | DEAD | HTTP 404 | 1027ms |
| 港台电视32 | 香港 | DEAD | HTTP 404 | 965ms |
| 澳视卫星 | 香港 | DEAD | SSL 握手失败 | -ms |
| 澳视澳门 | 香港 | DEAD | SSL 握手失败 | -ms |
| 石景山有线 | 香港 | DEAD | 超时 >8.0s | -ms |
| 翡翠台 | 香港 | DEAD | 变体: 连接失败/DNS 解析不了 | 269ms |
| 翡翠台 | 香港 | DEAD | 变体: 连接失败/DNS 解析不了 | 587ms |
| 翡翠台 backup | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| 香港卫视 | 香港 | DEAD | HTTP 404 | 1310ms |
| 香港卫视 | 香港 | DEAD | 连接失败/DNS 解析不了 | -ms |
| FIFA+ | 体育 | DEAD | HTTP 404 | 1307ms |
| Sportitalia (1080p) | 体育 | DEAD | 超时 >8.0s | -ms |
| WOWOWライブ | 体育 | DEAD | InvalidURL | -ms |
| 五星体育 | 体育 | DEAD | SSL 握手失败 | -ms |
| 五星体育 | 体育 | DEAD | HTTP 404 | 1311ms |
| 劲爆体育 | 体育 | DEAD | HTTP 429 | 833ms |
| 劲爆体育 | 体育 | DEAD | 连接失败/DNS 解析不了 | -ms |
| CCTV-1 HD (1080p) | 央视 | DEAD | 返回提示文字而非视频流: the content is not available in your area | 64ms |
| CCTV-4K HD (1080p) | 央视 | DEAD | 返回提示文字而非视频流: {"error":"\u9891\u9053 cctv4khd \u6ca1\u6709\u914d\u7f6e\u4efb\u4f55\u | 98ms |
| CCTV-5+ (1080p) | 央视 | DEAD | 变体: 连接失败/DNS 解析不了 | 52ms |
| CCTV-6 [Geo-blocked] | 央视 | DEAD | HTTP 500 | 1811ms |
| CCTV-16 HD (1080p) | 央视 | DEAD | 返回提示文字而非视频流: the content is not available in your area | 35ms |
| CCTV-5 体育 | 央视 | DEAD | 返回提示文字而非视频流: the content is not available in your area | 34ms |
| CCTV-5 体育 | 央视 | DEAD | 返回提示文字而非视频流: the content is not available in your area | 34ms |
| CCTV+ 1 (600p) [Not 24/7] | 央视 | SUSPECT | 变体: 分片 HTTP 404 | 649ms |
| 广东体育 | 广东 | SUSPECT | 返回网页而非视频流 | 562ms |
| 广东珠江 | 广东 | SUSPECT | 返回网页而非视频流 | 24ms |
| HOY78 | 香港 | SUSPECT | 返回网页而非视频流 | 97ms |
| TVB星河 | 香港 | SUSPECT | 变体: 分片请求失败 ReadTimeout | 268ms |
| TVB星河 | 香港 | SUSPECT | 变体: 分片请求失败 ReadTimeout | 93ms |
| VIUTV | 香港 | SUSPECT | 变体: 分片请求失败 ReadTimeout | 65ms |
| ViuTV | 香港 | SUSPECT | 变体: 分片请求失败 ReadTimeout | 278ms |
| ViuTV | 香港 | SUSPECT | 变体: 分片请求失败 ReadTimeout | 282ms |
| 澳门体育 | 香港 | SUSPECT | 返回网页而非视频流 | 56ms |
| 澳门综艺 | 香港 | SUSPECT | 返回网页而非视频流 | 36ms |
| 翡翠台4K | 香港 | SUSPECT | 返回网页而非视频流 | 42ms |

## 清单整理

可用 160 条 → 去重合并后写进 `valid.m3u` 的 **81 条**。另有 35 条不进清单（付费频道 / 名字撞关键词的误采内容）。

被剔除的内容：

- `CCTV+ 2 (600p) [Not 24/7]`
- `CCTV-Billiards (1080p)`
- `CCTV-Culture of Quality SD (1080p)`
- `CCTV-Golf & Tennis (1080p)`
- `CCTV-Health (1080p)`
- `CCTV-Nostalgia Theater (1080p)`
- `CCTV-Storm Football (1080p)`
- `CCTV-Storm Music (1080p)`
- `CCTV-Storm Theater (1080p)`
- `CCTV-The First Theater (1080p)`
- `CCTV-Weapon & Technology (1080p)`
- `CCTV-Women's Fashion SD (1080p)`
- `CCTV-World Geography SD (1080p)`
- `CCTV中学生`
- `CCTV怀旧剧场`
- `CCTV文化精品`
- `CCTV第一剧场`
- `CGTN记录`
- `Dongguan Comprehensive News Channel`
- `Guangzhou TV`
- `Shenzhen Satellite TV (2160p)`
- `广东-汕头市小公园`
- `梅州二套`
- `HOY Infotainment (1080p) [Geo-blocked]`
- `Hong Kong International Business Channel (1080p) [Geo-blocked]`
- `Phoenix Ⓖ`
- `RTHK TV 31 (1080p) [Geo-blocked]`
- `RTHK TV 32 (1080p) [Geo-blocked]`
- `RTHK TV 33 (1080p) [Geo-blocked]`
- `RTHK TV 34 (1080p) [Geo-blocked]`
- `RTHK TV 35 (1080p) [Geo-blocked]`
- `Right Now TV (720p)`
- `TVBS新闻台`
- `华丽翡翠台`
- `特种兵之火凤凰`

台号规则：每个频道一个固定编号，不随本轮测通情况移动。某个台本轮没测通时台号留空，后面的台不会顶上来。央视组按显示顺序连续编号（CCTV-5 是 5、CCTV-5+ 是 6、CCTV-6 是 7），这样不管播放器按文件顺序还是按 tvg-chno 排，次序都一样。

本轮央视 1-17 中未测通、台号留空的有 **1 个**：CCTV-16

另有 2 个台按用户要求「不管通不通都要在清单里」，但本轮一条都没测通，名字后面标了「（本期未测通）」：CCTV-5+ 体育赛事、CCTV-5 体育


## 最快的 10 条

| 频道 | 延迟 | 分辨率 |
|---|---|---|
| DD Sports | 11ms | 1920x1080 |
| beIN SPORTS XTRA | 13ms | 1920x1080 |
| CCTV-9 纪录 | 14ms | 1920x1080 |
| 澳视澳门 | 17ms | - |
| NBC Sports NOW | 20ms | 1920x1080 |
| 凤凰卫视香港台 | 26ms | - |
| 凤凰卫视资讯台 | 33ms | - |
| TyC Sports | 54ms | 1920x1080 |
| 无线新闻台 | 85ms | - |
| TVB Plus | 94ms | 1920x1080 |
