# 跨会话记忆（agy-memory）

持久记忆存放在 `~/.gemini/config/plugins/agy-memory/memory/MEMORY.md`（下称 `MEMORY.md`）。

## 使用规则

1. **按需读取**：新任务涉及已记录主题（项目架构、环境配置、插件、用户偏好等）时，先 `read_file` 读一次 `MEMORY.md`；如存在跨端旁路记忆 `MEMORY.gemini.md` 或跨 Agent 交接日志 `MEMORY.handoff.md` 也可按需顺带读取；同一会话不重复读。需要旧细节时按关键词检索 `MEMORY.archive.md`（禁止整文件全读）。
2. **追加写入**：会话中发现值得长期记住的事实（已验证架构结论、关键路径/命令、用户明确表达的偏好），任务收尾时用 `write_file`（`Append=true`）追加段落：`## [YYYY-MM-DD] 主题` + 简洁要点（≤10 行），可验证事实附来源路径或命令。
3. **体积控制**：`MEMORY.md` 超过 ~100 行 / 8 KB 时，提示用户将过时流水归档到同目录 `MEMORY.archive.md`，主文件只保留当前生效的索引级要点。
4. **红线**：本规则文件只放指针，禁止把 `MEMORY.md` 正文内联进规则；严禁写入私钥、Token、密码或任何凭据。
