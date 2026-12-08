# ABB PPT 综合模版技能包

显示名称：**abb ppt综合模版**；调用标识：`$artifact-template-abb`。

## 下载完整技能

请打开本仓库的 [Releases](https://github.com/Zhengq-mark/abb-ppt-skills/releases)，下载最新版本的完整安装 ZIP。技能需要模板、字体及图片资源，GitHub 自动生成的 Source code 压缩包不包含这些完整资源。

## 包含内容

- 46页ABB参考PPT、封面预览、独立结束页和原始ABB logo。
- 27个ABB Desktop/Office字体，以及完整原始字体包。
- 版式索引、字体规范、已确认经验和基于反馈维护经验的流程。
- 文件校验清单、安装说明与Git LFS配置。

## 安装到 Codex

1. 下载并解压 Release 中的完整安装 ZIP。
2. 找到 `abb-ppt-skills/skills/artifact-template-abb` 文件夹。
3. 将该文件夹整体复制到 `~/.codex/skills/`，Windows 通常为 `%USERPROFILE%\.codex\skills\`。
4. 已有同名技能时先备份，再决定是否替换。
5. 在后续消息中调用 `$artifact-template-abb`；列表未刷新时重新打开 Codex。

最终路径应为 `~/.codex/skills/artifact-template-abb/SKILL.md`。

## 使用示例

```text
使用 $artifact-template-abb，依据附件制作10页ABB客户方案PPT。
受众为酒店业主，突出实际问题、解决方案和有证据支持的节能价值。
使用ABB专用中文字体，结尾计入10页。
```

## 环境要求

需要 Codex 的 Presentations 能力以及PPTX编辑、导出和渲染工具。包内包含字体文件，但不代表已经在新机器安装；制作前需检查编辑器和渲染器是否加载对应字体。模板中的历史年份、联系人和收益数字不是新项目事实。

## 资源与维护

完整安装包保留原始PPT、图片和字体，不新增开源许可证，也不授予ABB商标、字体或案例素材的再分发权。持续维护只在当前使用者授权时执行，不存在后台监听。

本仓库以 Release 附件分发约289 MB的完整技能，避免网页单文件大小限制。本地原技能未改动。
