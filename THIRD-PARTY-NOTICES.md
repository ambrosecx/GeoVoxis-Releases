# 第三方许可与自备数据

**问舆 GeoVoxis v0.17.6 · Windows 11 x64 中文离线常规版**

问舆自有程序与第三方材料分别授权。[用户许可协议](EULA.md)中针对问舆自有部分的使用范围不缩减其他许可授予你的权利。安装套件中的 `离线指南` 和 `GEOS` 目录保留组件说明及许可材料。下文便于查阅，完整条件见各组件随附文本。

## 软件组件

| 部分 | 许可说明 |
|---|---|
| 界面与空间分析 | JSTS 2.12.1 采用 EDL 1.0 选项。pako 的 MIT 许可与相关 zlib 模块声明分别保留 |
| 地点与几何计算 | 使用 osmium、libosmium 等组件。GEOS 3.14.1 动态库按 GNU LGPL 2.1 提供 |
| 运行环境 | Windows 版 Python 所含 Microsoft 代码的附加条件见 `离线指南/Windows-Python-LICENSE.txt`。WebView2 SDK 与系统运行时各自适用相应条款。Visual C++ 运行库由系统提供，套件不另附其安装程序 |

安装套件中的 **GEOS** 目录含对应源码压缩包、构建材料、`替换说明.txt` 和许可。其他组件可先查 `离线指南/第三方声明.txt`。可以按 GNU LGPL 2.1 为自用修改与库链接的作品，改用接口兼容的库、重新组合，并为调试这些修改进行必要的逆向工程。请先核对替换库来源。

源码压缩包内的 `build.py` 和 `check.py` 由 Ambrosex 按 GNU LGPL 第 2.1 版（LGPL-2.1-only）授权，许可原文见 `licenses/COPYING`。提及第三方名称仅用于说明来源。

## 用户自行导入的资料

本版只附模拟练习，不提供真实地点数据库、地图瓦片或在线影像。可用的地区原件和历史地点包范围见[版本说明](RELEASE-NOTES.md)。自行导入离线包、原始数据或图层时，请核对来源、日期、许可、署名与公开使用条件。代表点可能偏离入口，检索结果可能重复、过时或有遗漏。

如果使用 OpenStreetMap 数据，署名可写作 **© OpenStreetMap contributors**，同时注明 ODbL 1.0。印刷品请印出可读的完整网址。

- 数据来源与署名说明 <https://www.openstreetmap.org/copyright>
- 数据库许可 <https://opendatacommons.org/licenses/odbl/1-0/>

公开使用衍生数据库或由此制作的成果时，请核对许可第 4 节的署名、相同方式共享和可机读资料提供要求。软件许可不代替数据授权。未满 13 周岁请勿访问 OpenStreetMap 基金会的在线服务。
