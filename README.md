# Five · 多端课程考勤 / 签到管理系统（项目展示）

> **Five** 是一套自主设计开发、**即将上线微信小程序**的多端协同系统：
> **微信小程序（Taro）+ React Web 管理端 + Go 后端 + Android 原生壳**，对接课程平台完成考勤/签到的聚合管理与执行。
>
> 📌 本仓库为**项目展示**：包含架构、技术栈、功能与工程难点说明。
> **源码为闭源商业项目，未公开**；如需评估代码可应面试方要求提供**私有仓库只读访问**，小程序上线后另提供**体验入口**。

---

## 项目规模

| 端 | 技术 | 代码量（约） |
|---|---|---|
| **Go 后端** | Go 1.25 · Gin · GORM · PostgreSQL/SQLite · JWT | **6,900 行** |
| **React Web 管理端** | React 19 · TypeScript · Vite 8 · TailwindCSS 4 · Zustand 5 | **8,400 行** |
| **微信小程序** | Taro 4 · React 18 · TypeScript | **4,200 行** |
| **Android 壳** | Kotlin · Jetpack Compose · WebView · CameraX | — |
| | | **合计 ≈ 1.95 万行** |

> 一人独立完成从后端、Web、小程序到 Android 的全部四端设计与开发。

---

## 系统架构

```mermaid
flowchart TB
  subgraph 客户端
    MP["微信小程序<br/>Taro + React"]
    WEB["React Web 管理端<br/>React 19 + Vite"]
    AND["Android 壳<br/>Compose + WebView + CameraX"]
  end
  subgraph 服务端
    API["Go 后端 (Gin)<br/>鉴权 / 业务 / 并发执行"]
    DB[("PostgreSQL")]
    PLAT["课程平台接口对接层"]
  end
  MP --> API
  WEB --> API
  AND --> API
  API --> DB
  API --> PLAT
```

---

## 核心能力

- **多端协同**：小程序 / Web / Android 共用一套 Go 后端，统一鉴权与数据。
- **多种签到方式**：普通、二维码、手势、位置（地图选点）、拍照、签到码，统一流程编排。
- **并发执行 + 重试**：批量签到任务先做状态预检过滤，再并发执行，内置失败重试与进度可视化、可中断。
- **课程平台接口对接**：完成鉴权、加密签名、设备标识、验证码处理等接口适配（工程量集中在此层）。
- **权限模型**：普通用户 / 管理员两级权限；管理员白名单（单条/批量导入/删除）。
- **Android 原生增强**：WebView 容器 + CameraX/ML Kit 原生扫码，通过 JS Bridge 与 Web 页面通信，提升扫码稳定性与机型兼容性。
- **地图能力**：百度地图选点，位置签到提交经纬度与地点描述。

---

## 工程难点 / 亮点

1. **四端一致性**：同一套后端契约（统一返回结构 `{code,message,data}`、JWT 鉴权）服务三类前端 + 一个原生壳，接口设计文档化（API 文档约 490 行）。
2. **第三方平台接口适配**：对接课程平台时处理鉴权流程、加密签名、设备标识与验证码，是后端工程量最大、最考验调试能力的部分。
3. **并发任务编排**：使用 `golang.org/x/sync` 控制批量执行并发度，配合预检过滤与失败重试，保证批量操作的可靠性与可观测性（进度/可中断）。
4. **凭据安全**：用户平台凭据加密存储（`credential_secret`），JWT 签名密钥与凭据密钥分离，配置项区分 dev/prod。
5. **跨端扫码方案**：Web 端 `html5-qrcode`，Android 端走原生 CameraX + ML Kit，通过 JS Bridge 桥接，解决浏览器扫码在部分机型不稳定的问题。

---

## 技术栈明细

**Go 后端**：Gin（HTTP）、GORM（ORM，PostgreSQL + SQLite 双驱动）、golang-jwt/v5（鉴权）、golang.org/x/crypto（加密）、golang.org/x/sync（并发控制）、yaml 配置。分层为 `handler / service / middleware / model / dto`。

**React Web**：React 19 + TypeScript + Vite 8；TailwindCSS 4 样式；Zustand 5 多账号状态管理；React Router 7 路由 + 路由守卫；Axios 统一请求/鉴权拦截；Framer Motion 动效；html5-qrcode 扫码；下拉刷新等移动端交互。

**微信小程序**：Taro 4 + React 18 + TypeScript，多页面（签到 / 课程 / 账号 / 绑定 / 分享 等）+ 校园工具组件（手势锁、位置选点、倒计时等）。

**Android**：Kotlin + Jetpack Compose，WebView 容器化 + CameraX/ML Kit 原生扫码 + JavaScript Bridge。

---

## 截图 / 演示

> 截图与小程序体验二维码将在上线后补充于此（当前处于域名备案阶段）。

`docs/screenshots/` 预留存放界面截图。

---

## 关于源码

本项目为**个人闭源商业产品**，源码不公开。这样做是为了保护即将商用上线的实现细节；
如面试需要评估工程质量，可提供**私有仓库的只读访问**，或就架构与实现细节进行技术交流。

—— 开发者：吴浩（GitHub [@Yb-555](https://github.com/Yb-555)）
