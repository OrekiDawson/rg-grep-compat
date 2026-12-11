# 项目用途与边界

本仓库维护 Linux GNU grep 兼容调度器。默认 strict 模式必须调用真实 GNU grep；fast 模式不能宣称完全兼容。不修改系统 grep，不自动编辑用户 Shell 配置。

## 任务与验收

每项任务说明目标、范围、验收条件、实际验证和未解决事项。一个 PR 只交付一个可独立验收和回滚的目标。保留上游和 MIT 版权，不提交凭据或生成二进制；发行二进制通过 Release 分发。

## 修改与验证

C 代码修改运行 `make` 和 `make test`，对比 GNU grep 的退出码、stdout 与 stderr。CI 保留真实差分测试。文档修改核对事实和链接，不虚构 Linux 运行结果。结果明确区分 PASS、FAIL、BLOCKED、NOT RUN。

## 协作与发布

提交使用中文说明，例如 `修复：保留 GNU grep 的错误输出`。文本使用 UTF-8、LF；Makefile 保留 Tab。发行使用语义化版本，说明兼容性、已知限制、实际测试及 SHA-256，不覆盖既有 Tag、Release 或资产。Kody 遵循账号现行全局规则与本仓库边界；审查不替代运行验收，不降低安全门禁。

## 用户级约束继承

适用的开发与公开发布约束继承 [.governance/user-rules.md](.governance/user-rules.md)，版本及 SHA-256 见 [.governance/rules.lock.json](.governance/rules.lock.json)。快照只读，公开 CI 直接读取仓内文件，无需访问私人规则源；用户最新指令优先，项目特有边界不得自行放宽用户级约束。
