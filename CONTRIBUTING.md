# 参与Codex 的 RDK 硬件插件

1. 从最新 main 建 `feat/主题`、`fix/主题` 或 `docs/主题` 分支。一次提交只解决一件事，使用 `feat:`、`fix:`、`test:` 或 `docs:` 加简短说明，作者和提交者使用 GitHub noreply。
2. `.codex-plugin/` 与 `.agents/plugins/marketplace.json` 保持一致。`.mcp.json` 的硬件 cwd 必须为 `./`，Node 参数保持 `./server/rdk-hardware-mcp.mjs`。CLI 按安装目录解析，参数里写插件根变量会导致已启用但为 0 项。仅 Hook 使用 `${PLUGIN_ROOT}`，拒绝输出 `hookSpecificOutput.permissionDecision=deny`。修改相应接口前先提交能复现问题的最小测试。禁止直接修补生成的单文件。
3. 在隔离环境执行 `npm test` 和 `python3 scripts/audit.py`。扫描只覆盖 Git 已追踪文件，先有选择地暂存新文件。明确记录通过、跳过和未覆盖项，按[开发手册](docs/DEV_MANAGEMENT.md)补充宿主验证。
4. PR 写明目的、接口兼容性、影响范围、脱敏复现、测试输出摘要和回滚步骤。由另一名维护者检查参数默认值、风险审批、打包入口和许可证，CI 通过并解决审查意见后再合并。硬件操作必须单独获准。

严禁提交口令、令牌、私钥、Cookie、配置备份、私有地址、机器路径、私人邮箱、设备标识、现场图片、原始日志或压缩包。只用合成数据。疑似泄露立即停止公开提交，按[安全说明](SECURITY.md)私下处理，先撤销受影响凭据。
