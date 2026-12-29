<img src="https://cdn.jsdelivr.net/gh/Superse666/Superse666@main/assets/mark-s.webp" alt="Superse666" width="56" height="56" align="right" />

# Superse666

**华北电力大学 · 计算机系 · 网络空间安全（本科，2024 – 2028）**

专注安全工具研发、高并发后端系统与边缘感知工程，关注协议安全边界、数据一致性及可复现的工程性能调优。

- **GitHub**：[github.com/Superse666](https://github.com/Superse666) · **Release**：[链盾 · phishprobe v0.3.0](https://github.com/Superse666/phishprobe/releases/tag/v0.3.0) · **Email**：[16632804610@163.com](mailto:16632804610@163.com)

---

## 核心工程项目

<table>
  <thead>
    <tr>
      <th align="left" width="22%">项目</th>
      <th align="left" width="16%">技术栈 / 属性</th>
      <th align="left" width="38%">核心技术实现</th>
      <th align="left" width="24%">关键验证结果</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/Superse666/phishprobe"><strong>链盾 · phishprobe</strong></a></td>
      <td>Rust / Kotlin<br /><sub>Public · v0.3.0</sub></td>
      <td>跨平台异步 URL 安全体检、中文/高校反钓鱼与 OWASP 2025 被动周边审计引擎；落地全 DNS 校验与 IP Pinning 抗 SSRF、IPv6 隧道拦截、原生 <code>rustls</code> X.509 审计、三端桌面工作台、Android JNI APK 及带不可信数据清洗的 <code>stdio</code> MCP Server</td>
      <td><a href="https://github.com/Superse666/phishprobe/releases/tag/v0.3.0">Win / Linux / macOS / Android 全平台发布</a>；四端 CI 全绿；65 项自动化测试、内置 76 条回归基准 SSRF <strong>13/13</strong></td>
    </tr>
    <tr>
      <td><a href="https://github.com/Superse666/datagrip-ime-switcher"><strong>SQL 智切输入法 · datagrip-ime-switcher</strong></a></td>
      <td>Kotlin<br /><sub>Public</sub></td>
      <td>DataGrip / IntelliJ SQL 编辑器中英文输入法自动切换插件；手写多方言 SQL 词法状态机，支持 120ms 边界防抖、拼音组词态保护与后台异步非阻塞切换</td>
      <td>覆盖主流 SQL 引号与注释边界用例；GitHub Actions 自动单测与发版</td>
    </tr>
    <tr>
      <td><strong>驿站台 v2.0</strong><br /><sub>kuaidi-station-pro</sub></td>
      <td>React&nbsp;19 / FastAPI / MySQL&nbsp;8<br /><sub>Private</sub></td>
      <td>社区快递驿站全栈运营与安全审计平台；17 张规范化表设计，落地 Fernet + HMAC 密文索引、SHA-256 串签审计链、RBAC 权限隔离与原子发号机制</td>
      <td>101 万+ 流水实测点查 <strong>363ms → 0.45ms</strong>（807×）；主包体积压缩 68.7%</td>
    </tr>
    <tr>
      <td><strong>RISC-V 无人车视觉与导航</strong></td>
      <td>C++ / Python / ROS2<br /><sub>Competition</sub></td>
      <td>基于 SpacemiT K1 与 ROS2 Humble 的自主导航系统；落地过曝白芯优先的抗反光红绿灯检测、单目节距测距、行为树降噪调优与 5 轮真机回归排障</td>
      <td>第 21 届智能汽车竞赛 <strong>省级二等奖</strong>；单次运行日志由 3.3&nbsp;MB 降至数十 KB</td>
    </tr>
  </tbody>
</table>

<details>
<summary>其他个人工程实验（Private）</summary>

- **幸运掷阵 · lucky-cast**：基于 Godot 4.4 / GDScript 开发的转盘召唤守城 Roguelite 原型，实践回合状态机与资源数据驱动架构。
- **脆皮美食叠叠消 · crispy-tile**：轻量化 H5 / 微信小游戏消除项目（JavaScript），实践层级遮挡判定与轻量动画管线。
- **网安题解集 · ctf-writeups**：个人 CTF Writeup、复现脚本与解题日志归档。

</details>

---

## 技术栈

<table>
  <thead>
    <tr>
      <th align="left" width="16%">方向</th>
      <th align="left" width="84%">技术与工程实践</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>安全与系统</strong></td>
      <td>Rust（Tokio / rustls）、抗 SSRF 与 DNS Rebinding、X.509 证书链审计、密码学工程（Fernet / HMAC / SHA-256 哈希链）、Linux</td>
    </tr>
    <tr>
      <td><strong>后端与数据</strong></td>
      <td>Python（FastAPI）、Java、Kotlin、MySQL 8.0（事务锁、原子发号、<code>EXPLAIN ANALYZE</code> 索引调优）、Docker Compose</td>
    </tr>
    <tr>
      <td><strong>前端与工程</strong></td>
      <td>TypeScript、React 19、Vite、路由懒加载与分包优化、GitHub Actions CI/CD</td>
    </tr>
    <tr>
      <td><strong>边缘与视觉</strong></td>
      <td>C++、ROS2 Humble / Nav2、OpenCV、RISC-V Linux 算力调度与多传感器联调</td>
    </tr>
  </tbody>
</table>

---

## 竞赛与荣誉

- **2026** · 第 21 届全国大学生智能汽车竞赛（室外赛项三）— **省级二等奖**
- **2026** · 第六届“长城杯”网络安全大赛暨京津冀蒙网络安全技能竞赛 — **“安全卫士”称号**
- **2025** · 第十七届全国大学生数学竞赛 — **省级三等奖**
- **在校期间** · 华北电力大学成绩优秀奖学金 · CET-6

---

## 联系与意向

求职与研究意向：**网络安全研发 / 后端开发 / AI 工程实习**

如有项目交流或实习机会，欢迎邮件联系：[16632804610@163.com](mailto:16632804610@163.com)
