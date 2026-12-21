# BPLOT · AutoCAD 图纸批量打印插件

对标「M-批打印」核心功能的 AutoCAD 批量打印插件，运行于 **AutoCAD 2020 / 2018（x64）**，单 DLL 加载，无需安装运行库。

本仓库只提供**发行版下载与使用说明**，不包含源码。

**开发者：Lch　联系邮箱：xshonex@qq.com**

## 下载

| 平台 | 地址 |
| --- | --- |
| GitHub Releases | https://github.com/xshonex/bplot/releases |
| Gitee Releases | https://gitee.com/xshonex/bplot/releases |

按 CAD 版本下载对应压缩包：

- `BPlot-v1.0.0-AutoCAD2020.zip`（AutoCAD 2020 及同代 R23.1）
- `BPlot-v1.0.0-AutoCAD2018.zip`（AutoCAD 2018 及同代 R22.0）

Release 页面同时提供 `SHA256.txt`，下载后可核对文件完整性。

## 安装（4 步）

1. 把压缩包解压到任意固定目录，例如 `D:\BPlot`（不要放桌面或临时目录）。
2. 双击 `scripts\安装.bat`，看到 `[OK]` 后按任意键关闭。
3. 打开 AutoCAD，命令行输入 `NETLOAD`，选择 `D:\BPlot\plugin\acad2020\BPlot.dll`（2018 版选 `acad2018`）。
4. 菜单栏出现「BP-批量打印」后，点一次「安装自动加载」，以后启动 CAD 自动加载。

卸载：双击 `scripts\卸载.bat`。程序文件删除，`data` 目录（图框库与打印设置）保留。

**数据目录**：`D:\BPlot\data`，AutoCAD 2020 与 2018 共用一份；整个文件夹拷到别的电脑即可原样迁移。
插件放在无写权限的目录（如 `Program Files`）时，自动回退 `%APPDATA%\BPlot`。

## 功能

- 单张打印：框选外框输出 PDF，或选择系统打印机直接出图
- 批打到文件·通用型：PLINE 矩形 / 散线闭合矩形 / 图块外框识别，自动排除空白矩形
- 批打到文件·图框型：图框库块名匹配，提取图号/版次/图名/日期等属性，按规则命名
- 批打印到打印机：独立入口，支持份数与表格内逐框选纸张，不生成中间文件
- 图框信息库管理：录入、表格编辑、导入导出，覆盖 A0~A4 与加长图幅
- 图纸目录生成、PDF 合并、JPG/PNG 光栅导出、批量拆图、重名自动编号
- 菜单栏「BP-批量打印」与 Ribbon 选项卡双入口

详细操作见 [docs/操作指南.md](docs/操作指南.md)。

## 常见问题

**直接打印比先出 PDF 偏浅？** 两条路径共用同一份打印设置与 CTB，差异在输出设备：PDF 由阅读器按 1200dpi 以上矢量输出，直接打印由打印机驱动按自身光栅分辨率（常见 600dpi）栅格化，0.13mm 以下细线不足一个像素会被稀释。请先用 AutoCAD 原生 `PLOT` 命令对照，再调高打印机 PC3 分辨率，三步都做完仍偏浅才反馈给作者。

**打印出的图纸没有按预期命名？** 检查图框库中该图框块的「文件命名规则」是否留空（留空则跟随打印设置里的全局规则）。

**问题反馈** 请附：CAD 版本、操作步骤、插件 `data` 目录下的日志文件，以及命令行输出。

## 许可与署名

本项目基于 MIT 协议开源项目 [batchPrintZWCAD](https://github.com/Edwardhehe/batchPrintZWCAD)（作者 lihao / 爱德华hehe）改造，按 MIT 协议保留原作者版权与署名，详见 [LICENSE](LICENSE) 与 [LICENSE-batchPrintZWCAD.txt](LICENSE-batchPrintZWCAD.txt)。功能对标仅指功能层面，未使用任何第三方商业软件的代码与素材。

## 版本历史

### v1.0.0

首个发行版：单张打印、通用型/图框型批打到文件、批打印到打印机、图框信息库、图纸目录、PDF 合并、光栅导出、批量拆图；AutoCAD 2020 与 2018 双版本。
