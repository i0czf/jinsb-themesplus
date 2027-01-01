# i0czf Themes+（jinsb 源）

给 jinsb 用的「全透立体遮罩增强」脚本插件：在图标上叠加“全透立体遮罩”主题的玻璃特效层，并在图标下方加一层透明、贴边的柔和投影。

- 默认阴影参数：不透明度 **35%**、模糊 **2pt**
- 叠加图与 10 档模糊阴影图已内嵌在脚本里，不依赖主题文件夹
- 不改动原生 Themes，也不改动 AppData
- 适用于原版 AppData IPA，以及最新上游 jinsb

## 添加源

jinsb → **源（Sources）** → 右上角 `+` → 填入：

```
https://raw.githubusercontent.com/i0czf/jinsb-themesplus/main/repo.json
```

添加后在源里找到 **全透立体遮罩增强** → **获取/安装**，然后在 **插件（Tweaks）** 页的来源分类里确认它已开启。

## 设置

安装后插件的设置项：

- 玻璃特效叠层：开/关
- 图标阴影：开/关
- 阴影不透明度（%）：默认 35
- 阴影模糊（pt）：默认 2

修改后自动刷新所有可见图标；插件关闭时会移除它添加的叠加层和阴影。

## 说明

叠加图来自用户提供的“全透立体遮罩”主题（`AnemoneEffects/iPhoneOverlay@3x.png`），版权归主题作者所有，这里仅用于兼容该主题的显示效果。

本仓库只包含主题增强脚本。**全功能 AppData 2.7.5.2 不在此源中**：它是编译进 jinsb IPA 的原生代码，jinsb 的 Sources 只能安装 JS 脚本，不能分发原生 AppData。需要完整 AppData 2.7.5.2 时请使用带原生 AppData 的 IPA；本插件可以直接安装到那个 IPA 里，也可以安装到最新上游 jinsb。
