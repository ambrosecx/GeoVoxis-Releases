![问舆 GeoVoxis · 对话式 GIS 工作台](images/geovoxis.png)

**用中文提问，在电脑上分析表格和地图。** 想知道公园入口附近有哪些学校？导入数据，确认图层和距离，问舆就能列出名单，点开每一条还能核对原始记录。

**Windows 11 x64**　·　v0.17.6 RC1 公开预发布　·　中文离线常规版

<a href="https://github.com/ambrosecx/GeoVoxis-Releases/releases/download/v0.17.6-rc1/GeoVoxis-0.17.6-Windows-x64.zip"><img src="images/download-windows.svg" width="288" alt="下载 Windows 11 x64 安装包 ZIP（52.5 MiB）"></a> <a href="https://ambrosecx.github.io/GeoVoxis-Releases/"><img src="images/watch.svg" width="190" alt="在线观看 67 秒演示"></a>

[安装包 ZIP](https://github.com/ambrosecx/GeoVoxis-Releases/releases/download/v0.17.6-rc1/GeoVoxis-0.17.6-Windows-x64.zip)　·　[校验表](https://github.com/ambrosecx/GeoVoxis-Releases/releases/download/v0.17.6-rc1/SHA256SUMS.txt)　·　**[安装步骤与备份](DOWNLOAD.md)**　·　[系统要求](RELEASE-NOTES.md)　·　[发布页](https://github.com/ambrosecx/GeoVoxis-Releases/releases/tag/v0.17.6-rc1)

请用上面的链接下载。**Code → Download ZIP** 和 **Source code** 只含展示资料，里面没有安装程序。

> **安装前请留意**　中国内地个人非商业用途和学校教学可免费使用。问舆自有程序和安装程序均未签名，尚未完成 Windows 11 全流程实装验证。请先备份资料。若系统拦截，请暂停安装并保留安全设置。

## 从 500 米扩大到 800 米，哪所学校新进入范围？

[![播放 67 秒中文演示，比较三所模拟学校到最近公园入口的直线距离](media/cover.png)](https://ambrosecx.github.io/GeoVoxis-Releases/)

**[在线播放 · 67 秒](https://ambrosecx.github.io/GeoVoxis-Releases/)**　·　[下载 MP4（22.7 MiB）](https://raw.githubusercontent.com/ambrosecx/GeoVoxis-Releases/v0.17.6-rc1/media/demo.mp4)　·　[中文字幕（SRT）](https://raw.githubusercontent.com/ambrosecx/GeoVoxis-Releases/v0.17.6-rc1/media/demo.zh-CN.srt)　·　[跟着图文做一遍](#practice)

新增的是 **东岸中学**，它距最近入口 650 米。把上限调到 800 米后，名单从 1 所增加到 2 所。西岸小学距入口 400 米，两次都入选。湖畔小学距入口 900 米，两次都在范围外。这里算的是直线距离，实际步行还要考虑道路、河流和围墙。

<a name="practice"></a>

## 用自带练习试一试

打开「工程」，选择解压目录里的 `练习/10-学校与公园入口.geovoxis`。示例使用虚构数据，无需底图、地点库或服务密钥。下面是 RC1 离线练习的实际界面，点击图片可以放大。

**1　用中文提问。** 确认已选中 3 所学校，进入「Chat 咨询」，输入下面这句话，点击「提问」。

> 只算选中学校到最近公园入口的直线距离，先看500米

**2　核对后计算。** 点「去 Work 核对」，确认参照点层为「公园入口（模拟）」，输入范围为「手动选中」，直线阈值为 500 米。点「确认计算距离」，应得到 1 所学校。

[<img src="images/question.png" width="48%" alt="第 1 步，Chat 咨询生成最近直线距离草稿">](images/question.png) [<img src="images/check.png" width="48%" alt="第 2 步，在 Work 作业核对参照点层、选区和 500 米阈值">](images/check.png)

**3　对比并导出。** 点「编辑本次条件」。如果没看到对照基准，先点「增加一档对照」。保留基准 500 米，将直线阈值改为 800 米，重新计算。点「查看结果地图」，选择新增的东岸中学，展开「查看原行全部字段」，可以回查第 2 行。

[![距离对比结果由 1 所增加到 2 所，右侧可回查 3 条原始记录](images/distance.png)](images/distance.png)

**想保留明细？** 返回结果，点「导出距离明细」保存 CSV。普通另存工程会保留原始表和选区，这次临时计算的距离明细要单独导出。

## 换成自己的数据

- **已有表格或矢量图层**　直接导入，核对坐标系和字段，即可在本机分析、绘图和导出。
- **需要按地名查找**　本版没有预装真实地点库。可自行导入受支持的离线资料，详见[可用数据与版本限制](RELEASE-NOTES.md)。
- **想用中文提问**　支持的问法由本地规则识别。本版未接入在线模型、在线底图或在线地点查询。

<details>
<summary>计算方式、系统组件和地点资料</summary>

- 距离按 WGS84 椭球计算，包含距离上限。同一所学校即使靠近多个入口也只计一次。比较名单前会核对两次的输入数据和距离条件。
- 需要 Windows 11 x64、WebView2 Evergreen x64 120 或更高版本、Visual C++ v14 x64 14.52 或更高版本。若首次安装缺少组件，请按[安装步骤](DOWNLOAD.md)从微软获取。
- 可用自备的受支持地区 `.osm.pbf` 原件生成本机索引，也可沿用已登记的 17 个历史 `.gvp` 包。本版不提供地区下载，不含独立影像验证版。

</details>

## 遇到问题

先看[常见问题](SUPPORT.md)。普通使用问题可以到 [GitHub Issues](https://github.com/ambrosecx/GeoVoxis-Releases/issues) 反馈。请用模拟数据描述操作，勿公开个人信息、真实工程、密钥、日志或漏洞细节。敏感问题请看[安全说明](SECURITY.md)。

---

**Ambrosex**　·　问舆自有程序闭源　·　免费使用范围仅限中国内地个人非商业用途和学校教学

[使用许可](EULA.md)　·　[隐私说明](PRIVACY.md)　·　[第三方许可](THIRD-PARTY-NOTICES.md)　·　[版本说明](RELEASE-NOTES.md)
