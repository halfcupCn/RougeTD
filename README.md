# RougeTD

简短说明：基于 Unity 的 Roguelike + 塔防（Roguelike TD）原型工程，目标使用 itch.io 免费美术资源开发并最终发布到 Steam。

**开发计划**
- **目标**: 使用 Unity 2022.3.62f2c1 开发一个小型可玩 Roguelike 塔防，支持关卡随机化、可解锁塔与技能、路径规划与波次系统，最终发布至 Steam。
- **里程碑**:
  - **Alpha (可玩原型)**: 基础塔、防御波次、1 种敌人、关卡生成与 UI。
  - **Beta (内容扩展)**: 多种敌人、塔与技能、存档/解锁系统、音效与美术整合。
  - **Release**: 商业化准备、Steam 页面与打包、测试与优化。
- **技术栈**:
  - 引擎: Unity 2022.3.62f2c1 (LTS)
  - 语言: C# 9+（Unity 默认）
  - 版本管理: Git
  - 美术: itch.io 免费资源（遵守授权）
- **协作与工具**:
  - 使用 Git 分支策略：`main`（发布）、`develop`（日常开发）、feature 分支。
  - Issues / Project board（按需）

- **VSCode 配置（建议）**:
  - 推荐扩展：
    - C# (ms-dotnettools.csharp)
    - Unity Tools / Unity Snippets
    - Shader languages support（如需要）
    - GitLens
  - 推荐设置（放在 `.vscode/settings.json`）示例：

```json
{
  "csharp.suppressDotnetRestoreNotification": true,
  "files.exclude": {
    "**/Library": true,
    "**/Temp": true,
    "**/obj": true
  },
  "search.exclude": {
    "**/Library": true,
    "**/Temp": true
  }
}
```

  - 调试：安装 Unity Debugger（Unity 官方或社区扩展），并使用以下 `launch.json` 作为参考以附加到正在运行的 Unity 编辑器：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Attach to Unity",
      "type": "unity",
      "path": null
    }
  ]
}
```

**进度与当前在做的项**
- **总体进度**: 规划阶段完成，开始搭建仓库结构与初始原型。
- **当前重点**:
  - `搭建Unity项目与基本场景`：进行中（初始化项目文件、导入美术占位资源）。
  - `实现基础波次系统与路径`：计划中/准备开始。
  - `VSCode 与 Git 配置`：已列出建议配置。
- **下步计划（短期）**:
  - 完成基础敌人与简单 AI（寻路）
  - 实现塔的放置与基础攻击逻辑
  - 添加关卡随机元素（小型地图拼接或随机障碍）

**项目描述**
- **核心玩法**: 玩家在每一局通过放置塔与使用技能抵御敌人波次，同时关卡元素、敌人组合与宝物道具具有 Roguelike 随机性，鼓励多次游玩与策略调整。
- **特色设想**:
  - 可解锁/升级的塔与被动树
  - 每局开局带有随机 modifiers（如环境效果、敌人类型偏好）
  - 小规模 Deck / 道具系统（每局可以拾取或选择临时技能）
- **资源与授权**:
  - 美术资源来源：itch.io 免费资源（将在资源目录中注明作者与许可）
  - 注意：发布前确认所有第三方素材授权符合 Steam 发布要求。

**如何运行（快速上手）**
- 安装 Unity 2022.3.62f2c1 并打开项目根目录。
- 在编辑器中打开场景 `Assets/Scenes/Main.unity`（如存在）。
- 在 VSCode 中打开项目根目录，安装建议扩展并按上方 `launch.json` 附加调试。

**贡献与联系**
- 欢迎通过 Issues / PR 贡献代码或反馈设计想法。
- 发布前会列出贡献指南与代码规范。

---
（此 README 为初稿，后续会根据开发进度补充细节、示例截图与贡献说明。）
