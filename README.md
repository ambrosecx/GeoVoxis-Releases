![问舆 GeoVoxis · 对话式 GIS 工作台](images/geovoxis.png)

**从一句中文提问，到一份能逐行核对的空间分析结果。** 在问舆中导入表格或矢量图层，核对分析条件，再在本机计算距离、对比名单、绘制专题图。

**v0.17.6 RC1 · 公开预发布**　·　Windows 11 x64　·　中文离线常规版　·　自有程序闭源

**[下载 Windows x64 安装包（52.5 MiB）](https://github.com/ambrosecx/GeoVoxis-Releases/releases/download/v0.17.6-rc1/GeoVoxis-0.17.6-Windows-x64.zip)**　·　[SHA-256 校验表](https://github.com/ambrosecx/GeoVoxis-Releases/releases/download/v0.17.6-rc1/SHA256SUMS.txt)　·　[查看完整发布说明](https://github.com/ambrosecx/GeoVoxis-Releases/releases/tag/v0.17.6-rc1)

> **安装前请留意**　本版免费使用范围仅限中国内地的个人非商业用途和学校教学。问舆自有程序及安装程序未作 Windows 数字签名。安装、升级和卸载尚未在干净的 Windows 11 系统中完整验证。请先备份资料。如遇系统拦截，请保留安全设置并暂停安装。

<a href="DOWNLOAD.md"><img src="images/windows-guide.png" width="264" alt="查看 Windows 版下载与安装说明"></a>

[观看 67 秒演示](media/demo.mp4?raw=true)　·　[中文字幕](media/demo.zh-CN.srt)　·　[下载与校验](DOWNLOAD.md)　·　[系统要求](RELEASE-NOTES.md)

## 把距离上限从 500 米调到 800 米，会多选中哪所学校？

[![点击观看公园入口距离对比演示。模拟学校距入口分别为 400、650 和 900 米](media/cover.png)](media/demo.mp4?raw=true)

在这组模拟数据里，**东岸中学**距离最近的公园入口 650 米。把上限从 500 米调到 800 米，范围内的学校从 1 所增加到 2 所。点开新增记录，可以回到表格第 2 行查看原始字段。

| 模拟学校 | 最近入口距离 | 500 米以内 | 800 米以内 |
|---|---:|:---:|:---:|
| 西岸小学 | 400 米 | ✓ | ✓ |
| **东岸中学** | **650 米** | — | **新增** |
| 湖畔小学 | 900 米 | — | — |

这里比较的是直线距离。实际步行还会受道路、河流和围墙影响。所有学校和入口均为虚构，演示未使用真实底图。

<details>
<summary><strong>跟着演示做一遍</strong>　·　使用套件里的模拟工程</summary>

1. 在问舆中打开 `练习/10-学校与公园入口.geovoxis`，确认选中了 3 所学校。
2. 进入「Chat 咨询」，输入下面这句话，点击「提问」。

   > 只算选中学校到最近公园入口的直线距离，先看500米

3. 点「去 Work 核对」，确认输入范围、参照点层和 500 米阈值，点「确认计算距离」。
4. 点「编辑本次条件」。若未显示对照基准，先点「增加一档对照」。保留基准 500 米，将直线阈值改为 800 米，重新计算。
5. 点「查看结果地图」，选中东岸中学，展开「查看原行全部字段」。返回结果，点击「导出距离明细」保存 CSV。普通另存工程会保留原始表和选区，本次临时作业的距离明细请单独保存。

</details>

## 问舆如何得到这个结果

| 环节 | 实现 |
|---|---|
| 理解问题 | 本地规则将支持的中文问法转成作业草稿。可以先检查参与计算的记录、目标图层和阈值，再确认执行 |
| 计算距离 | 按 WGS84 椭球计算点间距离，包含距离上限。同一所学校即使靠近多个入口也只计一次 |
| 核对变化 | 比较两份名单前先核对原始行和距离条件。如果换了输入数据，问舆会停止比较 |
| 显示与导出 | React 和 TypeScript 构建交互界面，MapLibre GL JS 绘制本地图层。结果可定位到原始记录，也可导出表格、图表和地图 |

## 使用自己的数据

- **已经有表格或矢量图层**　直接导入，检查坐标系和字段。做距离练习、分析或绘图都不要求安装地点库。
- **需要按地名检索**　本版不附真实地点库。可以用自备的受支持地区 `.osm.pbf` 原件生成本机索引。另支持已登记的 17 个历史 `.gvp` 离线包，详见[版本说明](RELEASE-NOTES.md)。
- **用中文提问**　上面的演示使用本地规则识别问题。本版不提供在线模型、在线底图、在线地点查询或地区下载，也不含独立影像验证版。

## 安装与反馈

1. 核对 [系统要求](RELEASE-NOTES.md)，包括 Windows 11 x64、WebView2 Evergreen x64 120 或更高版本、Visual C++ v14 x64 14.52 或更高版本。
2. 从 [RC1 发布页](https://github.com/ambrosecx/GeoVoxis-Releases/releases/tag/v0.17.6-rc1) 下载上述 ZIP 和校验表，按[安装与备份说明](DOWNLOAD.md)核对摘要。请勿将 GitHub 自动生成的 Source code 压缩包当作安装套件。
3. 将套件完整解压到空文件夹，先看《先读我.txt》，再运行 `Setup.exe`。安装前请阅读[许可协议](EULA.md)与[隐私说明](PRIVACY.md)。

一般使用问题可通过 [GitHub Issues](https://github.com/ambrosecx/GeoVoxis-Releases/issues) 提交。请使用模拟数据描述重现步骤。公开区请勿提交个人信息、真实工程、密钥、日志或漏洞细节。涉及私密资料请先看[反馈指引](SUPPORT.md)和[安全说明](SECURITY.md)。

---

**Ambrosex**　·　面向中国内地　·　问舆自有程序闭源，第三方组件按各自许可使用

[使用许可](EULA.md)　·　[隐私说明](PRIVACY.md)　·　[第三方许可](THIRD-PARTY-NOTICES.md)　·　[问题反馈](SUPPORT.md)　·　[安全说明](SECURITY.md)
