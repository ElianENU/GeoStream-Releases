# GeoStream — Public Downloads

**GeoStream** is a high-concurrency GNSS high-precision positioning platform. It supports **NTRIP** and **custom protocol** client access. Core components include an **LB load balancer** and **Caster** differential correction sources.

**GeoStream** 是一套支持高并发的 GNSS 高精度定位服务系统，支持 **NTRIP / 自定义协议** 接入服务，组件包括 **LB 负载均衡** 和 **Caster 差分播发源**。

---

## Download / 下载

| Platform | Package |
|----------|---------|
| Windows x64 (amd64) | See **[Releases](https://github.com/ElianENU/GeoStream-Releases/releases)** |

Each release ships a self-contained ZIP (`GeoStream-<version>-windows-amd64.zip`): `ntrip-lb.exe`, admin UI (`web/dist`), config template, and deployment docs. No Go, Node.js, or database install is required on the target machine.

每次发布为独立 ZIP 交付包，含 `ntrip-lb.exe`、管理控制台静态资源、配置模板与部署文档；目标机无需安装 Go、Node.js 或数据库。

**Quick start (after unzip):**

1. Copy `configs\config.example.json` → `configs\config.prod.json` and edit.
2. Set admin credentials: `$env:NTRIP_LB_ADMIN_USER` / `$env:NTRIP_LB_ADMIN_PASS`
3. Run `.\scripts\run.ps1 -Action Install` then `-Action Start`

详细步骤见 ZIP 内 `docs\USER-GUIDE.zh-CN.md` 与 `docs\USER-GUIDE.en.md`。

---

## Trial / 试用

For evaluation licenses and trial deployment support, please contact:

如需试用授权或部署支持，请联系：

| | |
|---|---|
| **Email** | [elian.liu.polyu@gmail.com](mailto:elian.liu.polyu@gmail.com) |
| **Tel** | +86-15201359699 |

---

## Notes / 说明

- This repository contains **release packages only** — no application source code.
- 本仓库仅发布**交付安装包**，不含业务源代码。
- Software licensing (offline Ed25519 activation) is configured after install; see the user guide in the ZIP.
- 软件授权（离线 Ed25519 激活）在安装后配置，详见交付包内用户指南。
