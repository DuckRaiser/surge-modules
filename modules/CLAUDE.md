# modules/

> L2 | Parent: ../CLAUDE.md

## 成员清单

- `home-soft-router-suspend.sgmodule`：家庭软路由自动挂起模块，按 `ROUTER:{{{router_ip}}} suspend=true` 匹配软路由网关，默认 `192.168.100.1`
- `tailscale-coexist.sgmodule`：Tailscale 与 Surge 增强模式共存模块，排除 `100.64.0.0/10` 路由并直连 UDP `3478/41641` 与 `*.ts.net`，官网/控制面/DERP 走参数化策略组 `{{{proxy_group}}}`，默认 `Proxies`

[PROTOCOL]: 变更时更新此头部，然后检查 CLAUDE.md
