# Tab Out

**管好你的标签页。**

Tab Out 是一个 Chrome 扩展，用一个仪表盘替换你的新标签页，展示所有打开的标签页。标签页按域名分组，首页类页面（Gmail、X、LinkedIn 等）会被单独归为一组。关闭标签页时有舒适的音效和彩纸特效。

无需服务器。无需账号。无需外部 API 调用。只是一个 Chrome 扩展。

[English](./README.md) | 中文

---

## 用编程 Agent 安装

把这个仓库地址发给你的编程 Agent（Claude Code、Codex 等），然后说 **"安装这个"**：

```
https://github.com/zarazhangrui/tab-out
```

Agent 会引导你完成安装，大约 1 分钟。

---

## 功能

- **一目了然** 所有标签页按域名分组，以卡片网格展示
- **首页分组** 将 Gmail 收件箱、X 首页、YouTube、LinkedIn、GitHub 首页归为一组
- **关闭标签有仪式感** 音效 + 彩纸爆炸特效
- **重复检测** 自动标记相同页面被打开多次的情况，一键清理
- **点击跳转** 点击任意标签标题直接跳转，支持跨窗口
- **稍后阅读** 关闭前将标签保存到清单中，随时恢复
- **归档管理** 已完成的保存项自动归档，支持搜索、恢复和删除
- **Localhost 分组** 端口号显示在标签标题旁，方便区分不同项目
- **可展开分组** 每组默认显示前 8 个标签，点击 "+N more" 展开更多
- **100% 本地** 你的数据永远不会离开你的电脑
- **纯 Chrome 扩展** 无需服务器、Node.js、npm，加载扩展即可使用

---

## 手动安装

**1. 克隆仓库**

```bash
git clone https://github.com/zarazhangrui/tab-out.git
```

**2. 加载 Chrome 扩展**

1. 打开 Chrome，进入 `chrome://extensions`
2. 开启右上角的 **开发者模式**
3. 点击 **加载已解压的扩展程序**
4. 选择克隆仓库中的 `extension/` 文件夹

**3. 打开新标签页**

你会看到 Tab Out。

---

## 工作原理

```
打开新标签页
  -> Tab Out 展示按域名分组的所有标签页
  -> 首页类页面（Gmail、X 等）在顶部单独成组
  -> 点击任意标签标题跳转到该标签
  -> 关闭不需要的分组（音效 + 彩纸）
  -> 关闭前可以把标签保存到"稍后阅读"清单
  -> 已读标签自动归档，支持恢复到浏览器
```

一切都在 Chrome 扩展内运行。没有外部服务器，没有 API 调用，没有数据发送到任何地方。保存的标签存储在 `chrome.storage.local` 中。

---

## 技术栈

| 模块 | 实现方式 |
|------|---------|
| 扩展 | Chrome Manifest V3 |
| 存储 | chrome.storage.local |
| 音效 | Web Audio API（合成生成，无音频文件） |
| 动画 | CSS transitions + JS 彩纸粒子 |

---

## 更新日志

### v1.1.0

- **归档项删除** 归档（Archive）中的条目现在可以单独删除
- **恢复到浏览器** "稍后阅读"和"归档"中的条目都可以一键恢复为打开的标签页
- **恢复后自动刷新** 恢复标签后仪表盘自动刷新，即时反映变化

### v1.0.0

- 新标签页仪表盘，按域名分组展示所有标签页
- 首页类页面单独分组（Gmail、X、YouTube、LinkedIn、GitHub）
- 关闭标签音效 + 彩纸爆炸特效
- 重复标签检测与一键清理
- 跨窗口点击跳转
- 稍后阅读清单（支持勾选归档、搜索归档）
- Localhost 按端口分组
- 自定义分组与个人配置（`config.local.js`）
- Bento 卡片布局
- 100% 本地运行，纯 Chrome 扩展

---

## 原始仓库

Fork 自 [zarazhangrui/tab-out](https://github.com/zarazhangrui/tab-out)

---

## 许可证

MIT

---

由 [Zara](https://x.com/zarazhangrui) 构建
