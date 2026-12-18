# 部署记录（XIANGYUNTIAN/aggregator）

- 上游：https://github.com/wzdnzd/aggregator
- 部署方式：GitHub Actions（免费额度）
- 输出 Gist：https://gist.github.com/XIANGYUNTIAN/6f2ff6a7735e5581590e18d76b25acae
- 配置 Secrets：GIST_PAT（gist/repo 权限令牌）、GIST_LINK（XIANGYUNTIAN/<gist_id>）

## 工作流定时计划（UTC，仓库 TZ=Asia/Shanghai 仅影响日志时间）
- Collect：每周一 00:00 UTC（北京时间 08:00），全量收集机场并推送
- Refresh：每 2 小时，仅刷新已有订阅
- Process：每天 03:05、11:05 UTC（北京时间 11:05、19:05），需额外配置 SUBSCRIBE_CONF 与 PUSH_TOKEN
- Checkin：每天 02:45 UTC
- Delete：每周日 00:00 UTC，清理 30 天前的工作流运行记录

## 合规声明
本项目上游声明仅用于学习爬虫技术，请勿用于违法用途。