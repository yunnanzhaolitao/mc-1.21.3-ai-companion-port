# Minecraft 1.21.3 Fabric AI Companion Compatibility Patch

《言出法随》（Numen）1.21.3 Fabric 非官方源码兼容补丁。

## 原项目与出处 / Upstream and attribution

- **原作者 / Original author:** Dwinovo（及原项目贡献者）
- **原项目 / Upstream:** [Dwinovo/minecraft-numen](https://github.com/Dwinovo/minecraft-numen)
- **移植基准 / Base revision:** [v0.1.6-1.21.4-beta](https://github.com/Dwinovo/minecraft-numen/tree/v0.1.6-1.21.4-beta), commit `497e10cae07753befe26469063df5894d7c5406c`
- **贡献 / Contribution:** Minecraft 1.21.3 Fabric 兼容性修改，由 yunnanzhaolitao 使用 Codex 辅助完成。

本仓库发布的是 LGPL-3.0 源码补丁，属于社区移植，原项目及其官方版本由 Dwinovo 维护。

## 兼容环境

| 项目 | 版本 |
| --- | --- |
| Minecraft | Java Edition 1.21.3 |
| Fabric Loader | 0.18.1 或以上 |
| Fabric API | 0.114.1+1.21.3 |
| Java | 21 |

## 修改内容

- 适配 1.21.3 的玩家网络协议和客户端贴图边缘采样。
- 适配合成配方及结构生成接口。
- 更新 Fabric API、NeoForm、Litematica、MaLiLib 的目标版本依赖。
- 调整 GameTest 夹具与 Fabric 模组的 Minecraft 版本约束。

## 从源代码构建

准备 Git 和 JDK 21。下载本仓库中的 `compatibility.patch`，克隆上述基准版本并应用补丁。

```sh
git clone --depth 1 --branch v0.1.6-1.21.4-beta https://github.com/Dwinovo/minecraft-numen.git
cd minecraft-numen
git apply /path/to/compatibility.patch
```

使用原项目的 Fabric 数据生成任务生成语言文件及物品标签，再使用 `remapJar` 构建模组。以下为 Gradle Wrapper 的 Windows 用法，其他平台使用 `./gradlew`。

```powershell
.\gradlew.bat :numen-api:fabric:runDatagen
.\gradlew.bat :plugins:minecraft:fabric:runDatagen
.\gradlew.bat :numen-api:fabric:remapJar
```

构建产物位于 `numen-api/fabric/build/libs/`。需要安装对应版本的 Fabric API。模型服务与 API Key 配置参照[原项目文档](https://github.com/Dwinovo/minecraft-numen#快速开始)。

## 测试结果

在 Minecraft 1.21.3、Fabric Loader 0.18.1、Java 21 下完成构建，运行原项目默认 Fabric GameTest 测试集。

```text
444 GAME TESTS COMPLETE IN 52.19 s
All 444 required tests passed :)
BUILD SUCCESSFUL
```

服务端游戏逻辑测试通过，实际客户端界面与外部 AI API 对话尚未联调。测试时使用同基准官方发行包中的生成语言及物品标签文件（后者在 1.21.3 中仍有效），并通过镜像及 Mojang 版本元数据解决构建依赖下载故障。

## 许可证 / License

补丁遵循原项目的 [LGPL-3.0](LICENSE)。完整 GPL-3.0 文本见 [COPYING](COPYING)。原项目的版权及署名归原作者与贡献者所有。

原项目美术、图标、品牌等资源受[独立资源许可](https://github.com/Dwinovo/minecraft-numen/blob/v0.1.6-1.21.4-beta/licenses/ASSETS.txt)保护。此仓库提供代码差异，不分发包含这些资源的修改版模组 JAR。公开分发相关美术资源需要取得原权利人的许可。
