# Surge Modules

自用 Surge 远程模块集合，托管于 GitHub 供 Surge（iOS / macOS）直接订阅安装。

## 模块列表

### 1. Home Soft-Router Auto-Suspend

- **文件**：`modules/home-soft-router-suspend.sgmodule`
- **功能**：
  1. 当设备接入指定软路由网关（默认 `192.168.100.1`）时自动 **挂起 Surge（`suspend=true`）**，将 DNS 与代理完全交还家中 OpenWrt / OpenClash，避免双层代理、海外 DoH 导致的国内 CDN 漂移及 `block-quic` 误杀。
  2. 出门切换至蜂窝网络或其他 Wi-Fi 时自动恢复 Surge 规则模式。
- **远程安装链接（GitHub Raw）**：

```text
https://raw.githubusercontent.com/DuckRaiser/surge-modules/main/modules/home-soft-router-suspend.sgmodule
```

### 2. Tailscale Coexist

- **文件**：`modules/tailscale-coexist.sgmodule`
- **功能**：
  1. 将 Tailscale 虚拟网段（`100.64.0.0/10`）从 Surge 增强模式（VIF）路由与系统代理中排除，并为 `*.ts.net`、`*.tailscale.com`、`*.tailscale.io`、`*.tailscale.net` 强制返回真实 IP，消除 Fake-IP 冲突。
  2. 分层分流：`100.64.0.0/10`、`fd7a:115c:a1e0::/48`、`*.ts.net` 与 UDP `41641`（WireGuard）/ `3478`（STUN）强制直连保国内 P2P 打洞；`tailscale.com` / `tailscale.io` / `tailscale.net`（官网、下载、控制面、TCP DERP）走参数化策略组 `proxy_group`（默认 `Proxies`）防国内阻断。
  3. 与 `home-soft-router-suspend.sgmodule` 零冲突正交互补：在家接入软路由时 Surge 自动挂起，离家恢复 Surge 规则模式时由本模块无缝接棒。
- **远程安装链接（GitHub Raw）**：

```text
https://raw.githubusercontent.com/DuckRaiser/surge-modules/main/modules/tailscale-coexist.sgmodule
```

## Surge 导入步骤

1. 在 Surge（iOS / macOS）进入 **模块 → 安装新模块 → 从 URL 安装**，粘贴上方 Raw 链接。
2. 启用模块后，按需点击该模块的 **参数** 调整：
   - `Home Soft-Router Auto-Suspend`：`router_ip`（默认 `192.168.100.1`）
   - `Tailscale Coexist`：`proxy_group`（默认 `Proxies`，须与当前主配置策略组名一致）
3. 将 Surge 出站模式保持在 **规则模式**（以后回家/出门自动切换，无需手动点「直接连接」或「停止」）。

## 注意事项

- **触发时机**：`suspend=true` 在网络切换时生效。首次在家中 Wi-Fi 下启用模块后，开关一次手机 Wi-Fi（或切一次 5G 再回 Wi-Fi）即可看到 Surge 进入挂起态。
- **兼容性**：切勿在主配置中同时启用 `include-all-networks=true`（或依赖它的 `include-apns`），否则 Surge 挂起后 iOS 会阻断流量。
- **Tailscale DNS 约定**：启用 `Tailscale Coexist` 时，请在 Tailscale 客户端取消勾选 **Use Tailscale DNS settings**，避免 Tailscale 与 Surge/OpenClash 争抢系统 DNS 接管权。
