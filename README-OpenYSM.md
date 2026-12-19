# OpenYSM 1.21.3 Fabric compatibility patch

OpenYSM-Updated 的非官方 1.21.3 Fabric 移植，适配《言出法随》（Numen）AI 伙伴的 YSM 模型显示及同步。

## 原项目与出处 / Upstream and attribution

- OpenYSM 开发组及原项目贡献者，Copyright (c) 2026 OpenYSM。
- 原项目：[IzumiiKonata/OpenYSM-Updated](https://github.com/IzumiiKonata/OpenYSM-Updated)。
- 移植基准：[eac8b4f70824b582b8419d0ff942f559d409cb2c](https://github.com/IzumiiKonata/OpenYSM-Updated/tree/eac8b4f70824b582b8419d0ff942f559d409cb2c)，原基准为 Minecraft 1.21.4 Fabric。
- 1.21.3 兼容性修改由 yunnanzhaolitao 使用 Codex 辅助完成。

源代码补丁沿用 MIT License（见 `LICENSE-OpenYSM.txt`）。原项目自带模型资源的授权另见原项目 README，本分支发布源代码补丁，不分发第三方模型或含模型资源的二进制包。

## 构建 / Build

要求 JDK 21、Minecraft 1.21.3、Fabric Loader 0.18.1 或以上、Fabric API 0.114.1+1.21.3。使用 Git 克隆原项目，并应用本目录的补丁：

```sh
git clone https://github.com/IzumiiKonata/OpenYSM-Updated.git
cd OpenYSM-Updated
git checkout eac8b4f70824b582b8419d0ff942f559d409cb2c
git apply /path/to/openysm-1.21.3.patch
```

使用 Gradle 9.7.1 和 JDK 21 构建：

```sh
gradle :fabric:remapJar
```

产物位于 `fabric/build/libs/openysm-fabric-2.6.5.3.jar`。安装到 Minecraft 1.21.3 Fabric 的 `mods` 目录。

## AI 伙伴使用方法

1. 将自己的 `.ysm` 模型放到 `config/yes_steve_model/custom`。
2. 在允许指令的世界进入 Numen 伙伴名单（G），召唤伙伴并填写名称。
3. 使用如下命令（将 `Companion` 和 `YourModel.ysm` 替换为实际名称）：

```mcfunction
/ysm model set Companion "YourModel.ysm" -
```

默认 F8 打开 OpenYSM 模型菜单，避免与 Numen 的 Y 键冲突。若在游戏运行时添加模型，使用 `/ysm model reload`。

## 验证

- 成功编译并生成 Fabric JAR。
- 在 1.21.3 Fabric 0.20.1 的测试世界，加载 Numen、Sodium 0.6.5、Iris 1.8.1 等现有模组，确认 AI 伙伴可以显示用户自己的 `.ysm` 模型。
- 保存退出并重新启动游戏后，伙伴模型依然正常显示。修复了保存模型在登录和开始追踪实体时的同步。