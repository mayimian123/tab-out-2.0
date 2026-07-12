# Tab Out 2.0 ☁️

> A calmer new tab for people who keep too many tabs open.

![Tab Out 2.0 dashboard](./docs/tab-out-cover.png)

I am terrible at closing tabs. Tab Out 2.0 turns that habit into a quieter new-tab page: open tabs are grouped by domain, today's tasks stay beside them, and anything worth revisiting can be saved for later.

Built on [Zara Zhang's original Tab Out](https://github.com/zarazhangrui/tab-out), this version adds the small things I wanted in daily use—search, a to-do list, customizable shortcuts, light/dark themes, and live updates without page flashes.

[中文介绍](#中文介绍) · [Install](#install) · [What's different](#whats-different-from-the-original)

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

## 中文介绍

> 给舍不得关标签页的人，一个温柔一点的新标签页。

我总是舍不得关浏览器标签，最后每个窗口都挤得满满当当。Tab Out 2.0 把这些标签按网站整理好，也把今天的待办和想稍后再看的内容放在旁边。它没有彻底治好我的“标签囤积症”，只是让我每次打开浏览器时，都能更安静地看清自己正在做什么。

这是在 [Zara Zhang 的原版 Tab Out](https://github.com/zarazhangrui/tab-out) 基础上的二次开发。我保留了最喜欢的标签整理体验，并加入待办清单、稍后再看、实时搜索、自定义快捷入口、深浅主题、个性问候和无闪烁自动更新。

### 安装方法

1. 下载或克隆本仓库。
2. 打开 `chrome://extensions`，开启右上角的**开发者模式**。
3. 点击**加载已解压的扩展程序**，选择 `extension/` 文件夹。
4. 打开一个新标签页。

无需构建，无需 npm，所有个人数据保存在浏览器本地。

## Credits

Original extension by [Zara Zhang](https://github.com/zarazhangrui/tab-out). Tab Out 2.0 is a personal fork shaped around my own daily browsing habits.
