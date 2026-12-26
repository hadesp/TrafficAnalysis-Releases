# TrafficAnalysis 流量分析

适用于支持 LuCI 的 iStoreOS / OpenWrt 路由器。提供设备网速、应用和网站流量统计、代理报表、限速及定时管控。

## 安装

1. 在 [最新正式版](https://github.com/hadesp/TrafficAnalysis-Releases/releases/latest) 下载对应架构的通用 `.run` 和 `SHA256.txt`。Intel / AMD 64 位选 x86_64，AArch64 选 ARM64。
2. 核对 SHA-256 后，在 iStore 手动安装页面上传 `.run`。安装器自动选择 opkg 或 apk。
3. 从「网络 → 流量分析」进入。可在「采集与维护」手动检查新版。

已安装旧测试版的用户请先导出重要数据，再手动安装一次对应架构的正式版。安装期间采集服务会短暂停止。
