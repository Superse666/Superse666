<img src="https://cdn.jsdelivr.net/gh/Superse666/Superse666@main/assets/mark-s.webp" alt="Superse666" width="68" height="68" align="right" />

### Hi, I'm Superse666

华北电力大学网络空间安全本科在读，平时折腾安全工具、后端系统，也顺手写点解决日常痛点的小插件。

写代码比较在意真实边界和细节——比如 URL 扫描器不能自己先被 SSRF 打穿，写 SQL 时切输入法不该打断正在敲的拼音。

<p>
  <samp>
    <a href="https://github.com/Superse666?tab=repositories">repositories</a> &nbsp;·&nbsp;
    <a href="https://github.com/Superse666/phishprobe/releases/tag/v0.1.0">phishprobe v0.1.0</a> &nbsp;·&nbsp;
    <a href="mailto:superse666@outlook.com">superse666@outlook.com</a>
  </samp>
</p>

---

#### Open Source

<p>
  <a href="https://github.com/Superse666/phishprobe"><img src="https://cdn.jsdelivr.net/gh/Superse666/Superse666@main/assets/icons/phishprobe.webp" alt="phishprobe" width="56" height="50" align="left" /></a>
  <strong><a href="https://github.com/Superse666/phishprobe">phishprobe</a></strong> &nbsp;<code>Rust</code><br />
  <sub>单文件异步 URL 威胁体检与中文反钓鱼工具。用 tokio + rustls 补全了抗 SSRF 的 DNS 全记录校验、IP Pinning 与逐跳重检，内置高校和常见品牌规则库，并带一个 stdio MCP Server。</sub>
</p>

<p>
  <a href="https://github.com/Superse666/datagrip-ime-switcher"><img src="https://cdn.jsdelivr.net/gh/Superse666/Superse666@main/assets/icons/datagrip-ime-switcher.webp" alt="datagrip-ime-switcher" width="56" height="50" align="left" /></a>
  <strong><a href="https://github.com/Superse666/datagrip-ime-switcher">datagrip-ime-switcher</a></strong> &nbsp;<code>Kotlin</code><br />
  <sub>DataGrip / JetBrains 的 SQL 输入法自动切换插件。为了解决 Windows 下写 SQL 频繁手切中英文的痛点，手写了一套兼容多方言的词法状态机：进字符串或注释切中文，出来切英文且不打断拼音组词。</sub>
</p>

#### Other Things I've Built

- **驿站台** <sup>Private</sup> — React 19 + FastAPI + MySQL 8 重构的社区快递驿站运营与审计平台，重点折腾了 Fernet + HMAC 密文检索、SHA-256 防篡改审计链和百万级流水表慢查优化。
- **RISC-V 无人车视觉与导航** — 在 SpacemiT K1 + ROS2 Humble 上调通了抗地砖反光的红绿灯检测、单目测距和 Nav2 行为树降噪（第 21 届全国智能汽车竞赛省二等奖）。
- **Side Projects** <sup>Private</sup> — 偶尔写点小游戏换换脑子：Godot 4 转盘守城 Roguelite（lucky-cast）和 H5 消除（crispy-tile）。

#### Toolbox

- **常用语言**：Rust、Python、Kotlin、TypeScript，也写 C++ 和 Java
- **平时在用**：Tokio / rustls、FastAPI、React、MySQL 8、Linux、Docker、ROS2、OpenCV
- **近期关注**：安全工具工程化、高并发与数据库调优、AI Agent 安全边界

---

<sub>平时也打 CTF（第六届“长城杯”安全卫士）。如果你对这些项目感兴趣，或有安全研发 / 后端实习机会，欢迎邮件联系 <a href="mailto:superse666@outlook.com">superse666@outlook.com</a>。</sub>
