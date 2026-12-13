# Elephant Craft Launcher v1.8 Developer Beta

2026-12-13 · Windows x64

## 这次更新了什么

### 下载与筛选

- 点击「下载」后保留左侧的原版游戏入口和五个 Modrinth 分类。选择分类会在下方展开适用的筛选，右侧显示内容。点击同一分类可以从项目详情回到该分类的列表。
- Mod 和整合包支持按 NeoForge、Fabric、Forge 以及游戏版本筛选。光影包、资源包、数据包只显示游戏版本。再次点击已选项可以取消选择。
- 浏览五个分类时无需先指定本地游戏。更改筛选后重新查询列表，忽略已过期的查询结果。安装前仍须核对目标和文件。
- 打开 Mod 详情时，沿用左侧的筛选条件，按发布时间从新到旧排列匹配的文件，默认选中最新一条。没有匹配文件时提示调整条件。若有多个合适的本地目标，优先使用当前选中的兼容游戏。无法确定目标时保留手动选择。
- 发布版本上方并排显示「加载核心」「大版本」「游戏版本」。例如选择 1.21 可以缩小到 1.21 系列，再指定 1.21.1 或 1.21.11。修改条件会清除之前的预览，防止按旧的文件清单确认安装。
- 整合包页面将搜索结果和版本筛选放在上方卡片。新版本名称、本地 .mrpack、预览、确认安装和取消操作放在下方的「安装整合包」卡片。
- 启动器网络请求遵循 Windows 已配置的系统代理。启动参数只用于 ECL 自身，没有写入系统代理配置或游戏 JVM 参数。

### 界面与交互

- 版本管理、Java 环境管理、性能与内存设置、原版游戏和 Modrinth 各下载页面采用固定标题和独立玻璃返回键。说明、操作区和列表随内容滚动，在边缘渐隐。
- 下载、组件查询、扫描、复制等等待状态使用八段圆头指示器。内存用量仍以可读数值和比例条显示。
- 统一结果列表、文本预览、输入框、分页键和筛选项样式。调整窄窗口下的原版游戏配置区宽度，优化加载与连接失败提示。
- 「更多」页显示 `v1.8 Developer Beta`，修正 `ECL Developer` 拼写。Windows 启动程序和安装程序的文件版本为 `1.8.0.0`。

## 源码导航

完整源码在 `ECL-Source.zip`。下表的 Java 文件以 `ECLUI/src/main/java/org/ecl/launcher/` 为起点。

| 模块 | 主要文件 |
| --- | --- |
| 左侧分类、筛选与固定页头 | `EclShell.java`、`EclDownloadFilters.java`、`EclDownloadPane.java` |
| 发布文件匹配、版本分组、自动选择 | `EclReleaseFilters.java`、`ModrinthPane.java`、`ModpackPane.java` |
| 其他资源浏览与目标校验 | `ShaderPane.java`、`ResourcePackPane.java`、`DataPackPane.java` 和 `instance/` 下对应的服务 |
| 原版游戏与配套组件 | `VanillaDownloadPane.java`、`EclGameComponents.java` |
| 玻璃与加载状态 | `EclPanelGlass.java`、`EclActivityIndicator.java`、`EclLaunchControls.java`、`DownloadTargetSupport.java`、`ECLUI/src/main/resources/ecl/ecl.css` |
| 管理页面 | `EclInstanceManager.java`、`EclJavaManager.java`、`EclMemoryManager.java` |
| 版本与打包 | `EclApplication.java`、`ECLUI/build.gradle.kts`、`ECLUI/packaging/windows/`、根目录 `Build-ECL.ps1` |
| 新增的筛选测试 | `ECLUI/src/test/java/org/ecl/launcher/EclReleaseFiltersTest.java` |

## 与 v1.6 发布包的累计差异

以 2026-12-12 的 v1.6 安装 ZIP 内的 `ECL-Source.zip` 为基准，按归档内文件路径和 SHA-256 比较。本版 291 个文件中有 11 个新增、65 个修改、215 个相同，未移除文件。内层 HMCLCore 源码归档按单个文件计算。

`源码差异清单.tsv` 包含 76 条变更，列出变更类型、完整相对路径及两个版本的摘要。该比较也涵盖上个发布包之后已完成的导航栏回弹、玻璃控件、内存滑块、独立副本与原版游戏安装等调整。

## 验证记录

- 在现有 Windows x64 安装上用本次 Setup 从 v1.6 更新，核对安装登记及全部 295 个程序文件。使用源码包内的构建脚本复编后，JAR 内 390 个文件的内容与发布版逐项匹配。
- 在隔离的临时配置中用已安装的界面组件验证了下载页。五个 Modrinth 分类各返回 20 个结果。Fabric API 在 1.21.4 下预选 0.119.4，在 1.21.1 下预选 0.116.19。整合包也返回了对应版本。以上在线结果会随项目更新而变化。
- 检查了版本管理、Java 环境管理和性能页的固定页头，以及 960 × 640 窗口的原版游戏布局，核对了「更多」页版本号和拼写。
- 运行 126 项针对性自动化测试，125 项通过，0 项失败，1 项因测试环境无法创建符号链接而中止。该项为 `logicalVersionAliasBlocksConfirmationWithoutChangingIndex`。
- 没有向用户的游戏或存档写入模组，也没有实装整合包或启动 Minecraft。未在独立的全新系统上测试首次安装。

## 文件校验

| 文件 | SHA-256 |
| --- | --- |
| `Elephant Craft Launcher v1.8 Developer Beta Setup.exe` | `F1D8F7378CE70E6E12BA5D2E763E7020398A753D9CAE1EBA0FC28F207751A618` |
| `ECL-Source.zip` | `8AD6ED341A66EF5A4E2C3C5A4E0FE96F28289BE872572C3A6F21BDAAB0E4D818` |
| `lib/ECLUI-glass.jar` | `391A576AE9FFBD7E546333FE1C2307C3C81471C5FA5991441E6E33271B63A343` |
