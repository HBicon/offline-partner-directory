# 下一步

更新时间：2026-12-14

## 下一任务

- 使用方验收页面内容、品牌表达和入口是否满足实际运营场景。
- 湖北 vivo 入口恢复后，将其数据状态从 `attention` 改为 `live` 并重新部署。

## 验收标准

- 可通过公开地址访问：https://hbicon.github.io/offline-partner-directory/
- 19 个合作方均可检索；已配置 AppID 可复制。
- 桌面和手机端均无水平溢出，页面关键操作无控制台错误。
- 异常入口不可误点，并清楚展示恢复提示。

## 相关文件

- `site/index.html`：页面样式、数据与交互
- `site/assets/partners/`：合作方入口视觉
- `.github/workflows/pages.yml`：生产部署工作流
- `README.md`：本地预览与部署说明

## 验证命令

```bash
python3 -m http.server 4173 --directory site
python3 work/verify_production.py
gh run list --repo HBicon/offline-partner-directory --limit 5
```
