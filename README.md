# RE:NEW 线下焕新合作方入口

一个可直接部署的静态合作方入口页，集中展示 19 个合作方的网页入口、主题标识、代码分支和微信小程序 AppID。

## 本地预览

```bash
python3 -m http.server 4173 --directory site
```

打开 <http://127.0.0.1:4173/>。

## 功能

- 按名称、主题标识、分支或 AppID 即时检索
- 按小程序接入、仅网页入口和 Partners 新架构筛选
- 查看合作方完整配置
- 复制单项 AppID、全部 AppID 或当前筛选结果
- 桌面、平板和手机端响应式布局
- 键盘快捷检索：`/` 或 `Command/Ctrl + K`

## 资料与异常

数据来自 `offline-honor三方项目资料.md`，页面资料版本为 2026.12.14。

湖北 vivo 的配置网页入口目前返回 HTTP 404，因此页面标记为“入口待恢复”。其原有地址和 AppID 仍保留在详情中。

## 部署

`.github/workflows/pages.yml` 会把 `site/` 目录发布到 GitHub Pages。推送到 `main` 分支或手动触发工作流即可更新生产页面。
