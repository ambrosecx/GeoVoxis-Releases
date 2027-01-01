# 下载与安装问舆

**Windows 11 x64 · v0.17.6 RC1 · 中文离线常规版**

**[下载安装包 ZIP（52.5 MiB）](https://github.com/ambrosecx/GeoVoxis-Releases/releases/download/v0.17.6-rc1/GeoVoxis-0.17.6-Windows-x64.zip)**

[下载 SHA-256 校验表](https://github.com/ambrosecx/GeoVoxis-Releases/releases/download/v0.17.6-rc1/SHA256SUMS.txt)　·　[查看本次发布](https://github.com/ambrosecx/GeoVoxis-Releases/releases/tag/v0.17.6-rc1)

> **这是公开预发布版。** 问舆自有程序和安装程序未作 Windows 数字签名，安装、升级及卸载尚未完成全流程实机验证。请先备份资料。若 Windows 拦截或提示风险，请停止安装，保留系统安全设置。

中国内地的个人非商业用途和学校教学可免费使用。请先阅读[许可协议](EULA.md)和[隐私说明](PRIVACY.md)。

## 1　确认下载的是安装包

点击上方「下载安装包 ZIP」，保存到空文件夹，保留原文件名。按第 2 步校验只需要 ZIP。若想用校验表核对，可将它另存到同一文件夹。

- `GeoVoxis-0.17.6-Windows-x64.zip`　安装包
- `SHA256SUMS.txt`　可选，记录安装包校验值的文本文件

**不要点 Code → Download ZIP 或 Source code。** 这些压缩包只含展示资料，没有安装程序。

## 2　解压前校验

在文件资源管理器中打开存放 ZIP 的文件夹，点击上方地址栏，输入 `powershell` 后按回车。复制下面一行，粘贴到打开的窗口并按回车。它只读取 ZIP，与本页的 RC1 校验值比对，无需管理员权限。

```powershell
(Get-FileHash -LiteralPath '.\GeoVoxis-0.17.6-Windows-x64.zip' -Algorithm SHA256 -ErrorAction Stop).Hash -eq '3947990dced5bd30278d67b45034e2073916cf94224de906718f3368d1842e1f'
```

- **显示 `True`**　文件与本版一致，继续第 3 步。校验无法确认发布者身份。
- **显示 `False` 或报错**　请停止安装。检查文件夹、下载是否完成、文件名是否多了 `(1)` 或重复扩展名。请从本版发布页重新下载到空文件夹，重新校验。

<details>
<summary>也可以用下载的 SHA256SUMS.txt 校验两个文件是否匹配</summary>

在同一 PowerShell 窗口运行以下命令。看到 **安装包与校验表一致** 才继续。报错时按上面的失败说明处理。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $name = 'GeoVoxis-0.17.6-Windows-x64.zip'
    $rows = @(Get-Content -LiteralPath '.\SHA256SUMS.txt' -Encoding UTF8)
    $pattern = '^[0-9a-fA-F]{64} [ *]' + [regex]::Escape($name) + '$'
    $line = @($rows -cmatch $pattern)
    if ($line.Count -ne 1) { throw '校验表中缺少本版记录或内容重复。请停止安装。' }
    $file = Get-Item -LiteralPath $name
    $sha = [System.Security.Cryptography.SHA256]::Create()
    try {
        $stream = $file.OpenRead()
        try {
            $hash = [System.BitConverter]::ToString($sha.ComputeHash($stream)).Replace('-', '')
        } finally {
            $stream.Dispose()
        }
    } finally {
        $sha.Dispose()
    }
    if ($hash -ne $line[0].Substring(0, 64)) { throw '校验失败。请停止安装。' }
    Write-Output '安装包与校验表一致'
}
```

</details>

## 3　完整解压，运行安装向导

已安装过问舆？请先把工程和恢复副本另存到安装目录以外，核对备份能打开。保管好原始资料、导出成果、地点原件和原安装套件，再退出问舆。

1. 右键 ZIP，选择「全部解压」。打开解压后的文件夹，先读 `先读我.txt`。保留「练习」「离线指南」和「GEOS」文件夹。
2. 双击解压后的 `Setup.exe`，等向导检查电脑。核对操作是安装、升级还是修复。若与预期不符，请退出。
3. 看到「运行环境预检通过」后，阅读许可、隐私说明和第三方条款，确认同意后再继续。

### 如果提示缺少运行库

问舆可离线使用。首次安装若缺少组件，可能需要联网或管理员协助。按向导提示，只补装缺少或版本过低的组件。

- **VC++ x64**　从微软下载 [Visual C++ v14 x64](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist?view=msvc-170)，需要 14.52 或更高版本。
- **WebView2**　从微软下载 [WebView2 Evergreen x64](https://developer.microsoft.com/zh-cn/microsoft-edge/webview2/)，需要 120 或更高版本。

补装后回到向导，点击 **「重新检测」**。若电脑由学校或单位管理，请联系管理员。不要从第三方网站单独下载 DLL。

<details>
<summary>已装过问舆？查看升级、修复和回退限制</summary>

- **升级**　只在同类型常规版之间操作。从 0.16 系列升级仅支持完整的 0.16.5 pack3 b 常规版。请先处理上次未完成的维护。安装器提示不兼容或文件异常时，保留原件并停止操作。
- **修复**　若当前已装 v0.17.6，再次运行同版安装器会进入修复流程。即使两个套件来自不同批次，修复也可能替换当前程序文件。**无法用「回退」直接恢复到另一个 v0.17.6 批次。**
- **回退**　只有安装器识别出受支持的较早版本并显示「回退」时，才可选择同类型、同批次的上一版原安装件。回退只处理程序，不能恢复先前的工程内容或凭据。请用备份副本核对旧版能否打开工程。

</details>

## 4　打开第一个练习

[观看 67 秒演示](https://ambrosecx.github.io/GeoVoxis-Releases/)　·　[对照截图操作](https://github.com/ambrosecx/GeoVoxis-Releases#practice)

在问舆「工程」中打开解压目录下的 `练习/10-学校与公园入口.geovoxis`。按 `先读我.txt` 操作，无需底图、地点库或服务密钥。

最近直线距离上限为 500 米时应有 1 所学校，调到 800 米后应有 2 所。新增的东岸中学距入口 650 米。要保留这次结果，请点击「导出距离明细」保存 CSV，普通另存工程不会保留这次临时作业的明细。

[回到首页](README.md)　·　[完整系统要求](RELEASE-NOTES.md)　·　[常见问题](SUPPORT.md)　·　[安全提醒](SECURITY.md)
