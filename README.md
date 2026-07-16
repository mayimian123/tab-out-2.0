# Tab Out 2.0 ☁️

<a id="english"></a>

> A calmer new tab for people who keep too many tabs open.

![Tab Out 2.0 dashboard](./docs/tab-out-cover.png)

I am terrible at closing tabs. Tab Out 2.0 turns that habit into a quieter new-tab page: open tabs are grouped by domain, today's tasks stay beside them, and anything worth revisiting can be saved for later.

Built on [Zara Zhang's original Tab Out](https://github.com/zarazhangrui/tab-out), this version adds the small things I wanted in daily use—search, a to-do list, customizable shortcuts, light/dark themes, and live updates without page flashes.

[English](#english) · [中文](#中文) · [Install](#install) · [What's different](#whats-different-from-the-original)

## The small things that make it useful

### See the mess clearly

All open tabs are grouped by domain and sorted by tab count. Duplicate tabs are marked, localhost ports stay visible, and an entire group can be closed in one click.

### Keep today beside the browser

The left column holds a lightweight to-do list and a separate “saved for later” area for links you want to revisit. Completed items can be restored, and old archived links clean themselves up after 30 days.

![To-do list](./docs/todo.png)

### Find anything without breaking your flow

Search all open tabs from the header. Press `/` to focus and `Esc` to clear.

![Tab search](./docs/search.png)

### Make the new tab feel like yours

Personalize the greeting and focus note, then add and reorder the shortcuts you actually use. Everything persists across sessions.

| Personal greeting | Personal settings |
|---|---|
| ![Personal greeting](./docs/greeting.png) | ![Personal settings](./docs/personal-settings.png) |

![Custom homepages](./docs/homepages.png)

## Install

1. Clone or download this repository.
2. Open `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the `extension/` folder.
5. Open a new tab.

No build step. No npm. Pure Chrome Manifest V3.

## What's different from the original?

| Area | Original Tab Out | Tab Out 2.0 |
|---|---|---|
| Layout | Open tabs | To-do + saved links + open tabs |
| Themes | Light | Light and dark |
| Quick links | Fixed | Customizable and reorderable |
| Tab updates | Manual refresh | Live updates without page flash |
| Search | — | Real-time search with `/` and `Esc` |
| Personalization | — | Name, note and persistent settings |
| Closing feedback | Sound and confetti | Quieter, calmer interaction |

## Privacy

Your tabs, tasks and saved links stay in `chrome.storage.local`; nothing is sent to a server. Shortcut icons are the only external request and are loaded through Google's favicon service.

## Credits

Original extension by [Zara Zhang](https://github.com/zarazhangrui/tab-out). Tab Out 2.0 is a personal fork shaped around my own daily browsing habits.

---

<a id="中文"></a>

## 中文

> 给总是开着太多标签页的人，一个更平静的新标签页。

![Tab Out 2.0 仪表盘](./docs/tab-out-cover.png)

我真的很不擅长关闭标签页。Tab Out 2.0 把这个习惯变成一个更安静的新标签页：按网站归类打开的标签，把今天的待办放在旁边，并将值得回看的内容保存到稍后阅读。

这个版本基于 [Zara Zhang 的原版 Tab Out](https://github.com/zarazhangrui/tab-out) 开发，加入了我在日常使用中想要的小功能——搜索、待办清单、自定义快捷入口、浅色/深色主题，以及不会导致页面闪烁的实时更新。

## 让它真正实用的细节

### 看清标签页的混乱

所有打开的标签页都会按网站分组，并依照标签数量排序。重复标签会被标记，localhost 端口会继续显示，也可以一键关闭整个分组。

### 把今天要做的事放在浏览器旁边

左侧栏包含轻量待办清单，以及独立的“稍后再看”区域，用来保存值得回看的链接。已完成事项可以恢复，超过 30 天的旧归档链接会自动清理。

![待办清单](./docs/todo.png)

### 不打断当前节奏，快速找到任何标签

从顶部搜索所有已打开的标签页。按 `/` 聚焦搜索框，按 `Esc` 清空。

![标签搜索](./docs/search.png)

### 让新标签页更像你自己的空间

自定义问候语和专注提示，再添加并重新排列你真正会用的快捷入口。所有设置都会跨会话保留。

| 个性化问候 | 个性化设置 |
|---|---|
| ![个性化问候](./docs/greeting.png) | ![个性化设置](./docs/personal-settings.png) |

![自定义主页](./docs/homepages.png)

## 安装

1. 克隆或下载本仓库。
2. 打开 `chrome://extensions`。
3. 开启**开发者模式**。
4. 点击**加载已解压的扩展程序**，选择 `extension/` 文件夹。
5. 打开一个新标签页。

无需构建，无需 npm，完全基于 Chrome Manifest V3。

## 与原版有什么不同？

| 方面 | 原版 Tab Out | Tab Out 2.0 |
|---|---|---|
| 布局 | 打开的标签页 | 待办 + 已保存链接 + 打开的标签页 |
| 主题 | 浅色 | 浅色和深色 |
| 快捷链接 | 固定 | 可自定义和重新排序 |
| 标签更新 | 手动刷新 | 实时更新，无页面闪烁 |
| 搜索 | — | 支持 `/` 和 `Esc` 的实时搜索 |
| 个性化 | — | 名称、提示和持久化设置 |
| 关闭反馈 | 声音和庆祝彩纸 | 更安静、更平和的交互 |

## 隐私

你的标签页、任务和已保存链接都保存在 `chrome.storage.local` 中，不会发送到服务器。快捷入口图标是唯一的外部请求，通过 Google 的 favicon 服务加载。

## 致谢

原版扩展由 [Zara Zhang](https://github.com/zarazhangrui/tab-out) 创作。Tab Out 2.0 是一个根据我自己的日常浏览习惯调整而成的个人分支。
