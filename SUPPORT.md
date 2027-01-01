# 遇到问题时

**v0.17.6 RC1 · 中文离线常规版**

**找不到 Setup.exe**，请检查下载的文件名是否为 `GeoVoxis-0.17.6-Windows-x64.zip`。通过 Code 或 Source code 下载的压缩包不含安装器。请从[这里直接下载安装包](https://github.com/ambrosecx/GeoVoxis-Releases/releases/download/v0.17.6-rc1/GeoVoxis-0.17.6-Windows-x64.zip)。

**演示无法播放**，请尝试[下载 MP4](https://raw.githubusercontent.com/ambrosecx/GeoVoxis-Releases/v0.17.6-rc1/media/demo.mp4) 或查看[图文练习](https://github.com/ambrosecx/GeoVoxis-Releases#practice)。

**安装前**，请确认下载了 Windows x64 安装套件，按[下载说明](DOWNLOAD.md)校验后完整解压。如系统提示缺少运行库，请检查[系统要求](RELEASE-NOTES.md)。系统拦截或文件校验失败时请停止安装。

**距离练习结果不一致**，请确认选中了全部 3 所模拟学校，目标为公园入口，单位为米，使用最近直线距离并包含上限。500 米应选中 1 所，改为 800 米后应选中 2 所。打开东岸中学的原始行核对 650 米。

**查不到地点**，先看「管理地点资源」中是否有已启用、覆盖查询范围的索引。本版不附真实地点库。做练习或分析自己的表格时可直接跳过地点导入。

**地点文件无法导入**，`.gvp` 只兼容本版登记的 17 个历史包。请保留未经修改的原件，不要改扩展名或重新压缩。没有这些包时，可用受支持地区的 Geofabrik `.osm.pbf` 原件在本机生成索引。详见[支持范围](RELEASE-NOTES.md)。

**想恢复旧工程或程序**，先区分要找回的内容。

- 找回工程时，检查自己另存的备份和「工程」中的本机恢复副本。找到后先另存，确认可以打开，再考虑清理。
- 修复程序时，保管好原安装套件。同一版本修复无法直接回退到其他同版批次。请查看[升级与回退说明](DOWNLOAD.md)。

## 反馈与私密请求

开发者署名 **Ambrosex**。一般隐私请求与安全漏洞分别受理。若未公布对应入口，可沿用与开发者已有的私密渠道。请勿公开联系方式或自行发送仓库邀请。

普通使用问题请通过 [GitHub Issues](https://github.com/ambrosecx/GeoVoxis-Releases/issues) 反馈。请用文字说明版本、操作步骤、预期结果和实际现象。请用模拟数据重现。请勿公开真实工程、精确位置、个人信息、密钥、完整文件路径或日志。

涉及个人资料的请求请看[隐私说明](PRIVACY.md)。漏洞或资料误传请看[安全说明](SECURITY.md)，不要在公开区提交细节。
