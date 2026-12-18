<div align="center">

<img src="./assets/logo.svg" width="76" height="76" alt="agy-memory Logo" />

# agy-memory

**Antigravity 轻量级跨会话持久记忆插件 —— 极简指针规则 + 只追加 `MEMORY.md` 事实库 + 自动归档与跨 Agent 交接**

*零依赖 · 极低上下文开销（规则仅 ~10 行）· 与 Gemini Local Master Hub 共享记忆互通 · 严防记忆膨胀*

<p>
  <a href="https://wool.softsky.site/?sort=new"><img src="https://img.shields.io/badge/SoftSky%20%E5%85%A8%E7%90%83%E7%BE%8A%E6%AF%9B%E7%BD%91-19200%2B%20%E5%85%8D%E8%B4%B9%20AI%2F%E4%BA%91%E8%B5%84%E6%BA%90-ff6b00?style=flat-square&logo=cloudflare&logoColor=white" alt="SoftSky 全球 AI & 云全免费资源雷达" /></a>
  <a href="https://www.npmjs.com/package/agy-memory"><img src="https://img.shields.io/npm/v/agy-memory?style=flat-square&logo=npm&label=npm&color=007ec6" alt="npm" /></a>
  <a href="https://github.com/441777523/agy-memory/releases"><img src="https://img.shields.io/github/v/release/441777523/agy-memory?style=flat-square&color=8b5cf6" alt="Release" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/441777523/agy-memory?style=flat-square&color=16a34a" alt="License" /></a>
  <img src="https://img.shields.io/badge/QQ%E4%BA%A4%E6%B5%81%E7%BE%A4-1103202551-12B7F5?style=flat-square&logo=tencentqq&logoColor=white" alt="QQ 交流群 1103202551" />
</p>

<p>
  <strong>中文</strong> · <a href="./README_EN.md">English</a> · <a href="./CHANGELOG.md">更新日志</a>
</p>

</div>

---

> [!TIP]
> ### 🔥 站长力荐 · 全球免费 AI & 云资源雷达：[**https://wool.softsky.site/?sort=new**](https://wool.softsky.site/?sort=new)
> 实时聚合全球 **19,200+** 条有效免费 AI 大模型 API、免绑卡额度、免费生图生视频、永久免费 VPS / GPU、纯净住宅 IP 与域名资源，每 10 分钟自动巡检去重！👉 立即白嫖：[**wool.softsky.site**](https://wool.softsky.site/?sort=new) ｜ 开源雷达仓：[**441777523/softsky-ai-free-radar**](https://github.com/441777523/softsky-ai-free-radar)

## 设计理念

很多记忆方案把几千行历史硬塞进系统提示词，既烧 Token 又拖慢首字响应。**`agy-memory`** 采用**指针分层架构**：

1. **规则层极简（`rules/AGENTS.md`）**：仅保留 4 条精简指针规则，几乎不占常驻上下文。
2. **热记忆层（`memory/MEMORY.md`）**：按需读取一次、任务收尾只追加（`Append=true`），始终控制在 `≤ 100 行 / 8 KB` 索引级要点。
3. **冷归档层（`memory/MEMORY.archive.md`）**：超限流水归档至此，仅按关键词搜索，严禁整文件全读。
4. **跨端协同层（可选）**：天然支持与 **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)** 的 `MEMORY.gemini.md` 与 `MEMORY.handoff.md` 互通，让 Antigravity 与本地 Gemini Desktop / 其他 Agent 共享工作现场。

---

## 快速安装

```bash
git clone https://github.com/441777523/agy-memory.git
agy plugin install ./agy-memory
```

安装后复制模板初始化你自己的记忆文件（`.gitignore` 已默认忽略个人记忆文件，防止误推）：

```bash
cp ~/.gemini/config/plugins/agy-memory/memory/MEMORY.example.md ~/.gemini/config/plugins/agy-memory/memory/MEMORY.md
```

---

## 相关生态插件

- **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)**：让网页/桌面/手机端 Gemini 直接操控本地电脑（53 工具）
- **[agy-ask-gemini](https://github.com/441777523/agy-ask-gemini)**：Antigravity 反向派单插件 —— 把重活甩给本地 Gemini Desktop 省额度
- **[agy-quota-guard](https://github.com/441777523/agy-quota-guard)**：Antigravity 调用前零扣费额度保护插件

交流 QQ 群：`1103202551` · License: [MIT](./LICENSE)
