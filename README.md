# muse-tools

一组单文件纯前端小工具：无需安装、无需后端，打开页面就能用。每个工具都放在 `tools/` 下的独立子目录中，方便后续继续添加新工具。
访问地址：https://wutaoll.github.io/muse-tools/

## 当前工具

| 工具 | 路径 | 说明 |
| --- | --- | --- |
| 极简手机提词器 | [`tools/teleprompter/`](tools/teleprompter/) | 粘贴稿子即可滚动提词，支持调字号、滚速、镜像模式和自定义倒计时，适配手机与电脑浏览器 |
| 口播稿时长估算 | [`tools/script-duration/`](tools/script-duration/) | 粘贴稿子即可估算慢速、正常、快速三种语速的口播时长，并按目标时长提示需要删减或补充的字数，支持一键复制去空行后的稿子 |

## 访问方式

- **在线访问**：本仓库配置了 GitHub Pages 自动部署，推送到 `main` 分支后会自动发布。部署完成后，可在仓库的 **Settings → Pages** 中查看访问地址；工具导航首页即为站点根路径，各工具位于其 `tools/` 子路径下。
- **本地访问**：克隆或下载本仓库后，直接用浏览器打开根目录的 `index.html` 即可进入工具导航首页，再点进对应工具；也可以直接打开某个工具目录下的 `index.html`。

## 目录结构

```text
.
├── index.html                  # 工具导航首页
├── tools/
│   ├── teleprompter/
│   │   └── index.html          # 极简手机提词器（单文件）
│   └── script-duration/
│       └── index.html          # 口播稿时长估算（单文件）
└── .github/
    └── workflows/
        └── pages.yml           # 推送到 main 后自动部署到 GitHub Pages
```

## 添加新工具

1. 在 `tools/` 下新建一个子目录，放入该工具的 `index.html`（保持单文件纯前端）。
2. 在根目录 `index.html` 中复制一张工具卡片，改好链接、标题和简介。
3. 在本 README 的「当前工具」表格中补一行。
4. 推送到 `main` 分支，GitHub Pages 会自动重新部署。

## 说明

- 所有工具均为纯前端实现，不依赖任何后端服务或第三方资源。
- 工具中的设置与内容只保存在使用者自己的浏览器本地（localStorage），不会上传到任何服务器。
