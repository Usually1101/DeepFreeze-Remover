# 贡献者

本项目是「人 + AI」协作的产物，分工如下。

## 维护者

**Usually1101** — [@Usually1101](https://github.com/Usually1101)

- 提出需求与验收标准
- 方案取舍（例如放弃内核级方案、坚持"不读密码"的边界）
- 在真实/模拟环境上验收
- 仓库、发布与版本管理

## 代码实现

**DeepSeek Harness**（AI 编程助手）

- 全部脚本（`DFRemover.ps1`、`Offline\*`、`Build-Release.ps1`、`tests\*`）的编写与重构
- 测试用例设计、仿真环境搭建、端到端验证
- 文档撰写（README / 使用说明 / 卸载思路对比 / DeepThaw 评估 / 发布流程）

> **关于 Contributors 统计**：GitHub 的贡献者列表由**提交邮箱**自动归集，
> 没有"手动添加贡献者"的接口。AI 没有 GitHub 账号，因此不会出现在仓库右侧的
> Contributors 图表里。署名通过以下方式体现：
>
> 1. 本文件与 [NOTICE.md](NOTICE.md) 的角色声明；
> 2. 相关提交信息中的 `Co-authored-by:` trailer；
> 3. README 的「代码来源与致谢」一节。

## 提交署名约定

- 代码提交由维护者账号署名：`Usually1101 <Usually1101@users.noreply.github.com>`；
- AI 参与实现的提交，在提交信息末尾加：

  ```
  Co-authored-by: DeepSeek Harness <noreply@deepseek.com>
  ```

  该行会显示在提交详情里（灰色、无链接——因为没有对应账号），
  属于 GitHub 认可的共同作者写法。

## 参考与致谢

第三方思路与事实来源（**均未复制代码**）见 [NOTICE.md](NOTICE.md)：

- 吾爱破解《冰点还原纯手工卸载》—— 组件清单与"先摘登记再删文件"的顺序经验
- [TimBlack422/DeepThaw](https://github.com/TimBlack422/DeepThaw) —— 内核级方案（评估后未采用）
- Faronics 官方知识库 —— 无后门密码 / 企业版 OTP / 试用版时钟法
