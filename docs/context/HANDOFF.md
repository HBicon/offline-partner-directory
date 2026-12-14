# 会话交接

更新时间：2026-12-14

## 当前目标

交付并发布线下焕新合作方统一入口页。

## 项目现状

- 项目已初始化为 Git 仓库，主分支为 `main`。
- 生产地址：https://hbicon.github.io/offline-partner-directory/
- 源码仓库：https://github.com/HBicon/offline-partner-directory
- GitHub Pages 使用 Actions 工作流发布 `site/` 目录。

## 已完成

- 19 个合作方资料、18 个入口视觉和 1 个异常占位已完成。
- 搜索、筛选、排序、详情、单项复制与批量复制已完成。
- 响应式、键盘访问、减少动效和异常入口状态已完成。
- 本地与生产环境的桌面、手机浏览器验证均通过。

## 关键决策

- 使用原生单页静态实现，数据集中在 `site/index.html`。
- 图片转为本地 WebP，不在运行时热链合作方站点。
- 湖北 vivo 入口 404 时保留配置，但禁止误点并标记“入口待恢复”。

## 未完成事项

- 湖北 vivo 原始网页入口等待维护方恢复部署。
- 等待使用方确认页面视觉、文案和资料口径。

## 下一步

- 验收页面；若有修改，编辑 `site/index.html` 后推送 `main`。
- 湖北 vivo 恢复后更新 `status` 为 `live`，补充专属入口视觉并重新部署。

## 验证命令

```bash
./scripts/context-brief
python3 -m http.server 4173 --directory site
python3 work/verify_production.py
./scripts/context-close
```
