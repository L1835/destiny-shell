# 命定 · 沉浸外壳（Destiny Shell）

专为 SillyTavern《命定之诗》打造的独立古魔法书沉浸前端（PC / 横屏平板适配）。提供暗曜与暖羊皮双主题、小说式分页阅读、159 地标阿斯塔利亚交互地图（含天象昼夜动效与烛光氛围）及彩绘冒险手账，支持酒馆助手单文件脚本即装即用。

An immersive open-grimoire frontend shell for SillyTavern's *Poem of Destiny* (designed for PC & landscape tablets). Features dark & warm grimoire themes, paginated reading, an interactive Astaria map with 159 landmarks, dynamic weather/candlelight FX, and an illustrated adventure journal—packaged as a drop-in Tavern Helper script.

---

## 安装与使用（一键导入版）

1. 确保已安装并启用 **SillyTavern 1.19+** 与 **酒馆助手（JS-Slash-Runner）**。
2. 从社区帖子附件或本仓库下载脚本文件：[`dist/命定沉浸外壳-v1.37.json`](dist/%E5%91%BD%E5%AE%9A%E6%B2%89%E6%B5%B8%E5%A4%96%E5%A3%B3-v1.37.json)。
3. 在酒馆内打开 **扩展 → 酒馆助手 → 脚本库 → 导入脚本**，选择刚下载的 `.json` 文件并确保已启用。
4. 刷新酒馆页面后，点击聊天输入框左侧的魔法棒图标（**扩展程序**），在弹出菜单里点击 **「命定沉浸外壳」** 即可进入（进入后可在右上角齿轮 **设置 → 入口按钮** 中自由开关「扩展菜单」与「快捷栏」入口，至少保留一个）。

> **资源加载说明**：脚本只需导入这一个 `.json` 文件，无需手动下载图片；运行时默认优先读取本地资源，若本地不存在会自动通过 jsDelivr 多镜像节点从本仓库拉取 29 个 WebP 美术素材（约 2.21 MB）。

---

## 主要特性

- **双主题古魔法书布局**：支持「暗曜古书」与「暖褐古书」一键切换，专为 PC 与横屏平板设计。
- **小说式分页阅读**：仅展示正文楼层，支持底部分页跳转、双击回最新、字号缩放、上下边界渐隐与三档烛光动效（火苗跳动 / 柔和呼吸 / 关）。
- **阿斯塔利亚交互地图**：内置 159 个官方地标分级显隐、时间×天气组合 Canvas 动效、蓝宝石水晶定位棋子，支持 PC 滚轮缩放与平板双指捏合缩放，设置内可切换「高清 / 省电」地图画质。
- **彩绘冒险手账**：集成信息（圆形徽章头像、五维彩绘铭牌、自由属性点分配）、行囊（7 档品质色条与搜索）、命定（NPC 好感条与契约标记）、任务与新闻报刊，关闭外壳自动休眠零后台空转。

---

## 致谢与声明

- 本项目为《命定之诗》第三方社区免费前端扩展，禁止任何形式的商业倒卖。
- 阿斯塔利亚大陆地图及世界观设定版权归《命定之诗》原作者所有，本项目仅作免费学习与交流使用。
