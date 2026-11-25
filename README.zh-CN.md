[English](README.md) · [简体中文](README.zh-CN.md)

# AWS Lightsail VPS 实践指南

**从创建 Linux 实例，到能独立检查服务、定位故障。**

面向第一次使用 Lightsail 的读者。按顺序了解云防火墙、SSH 密钥、systemd、流量监控，以及怎样在执行前审查 AI Agent 给出的变更计划。

## 阅读路线

| 步骤 | 学到什么 |
| --- | --- |
| [01 · Lightsail 与静态 IP](docs/01-lightsail.md) | 选择实例，理解云防火墙。 |
| [02 · Windows SSH](docs/02-ssh.md) | 核验主机密钥，配置密钥认证。 |
| [03 · AI 辅助运维](docs/03-ai-server-setup.md) | 把操作拆成检查、变更和回退。 |
| [04 · 历史服务配置](docs/04-sing-box-reality.md) · [客户端记录](docs/05-client-config.md) | 理解记录中的服务和客户端方案。 |
| [05 · 流量统计](docs/06-traffic.md) · [维护与故障排查](docs/maintenance.md) | 看懂网络计数并排查异常。 |

## 网络与服务

```mermaid
flowchart TD
  C[Authorized client] --> F[Lightsail instance firewall]
  F --> U[Ubuntu host firewall]
  U --> S[SSH for administration]
  U --> V[Application service]
  V --> D[systemd status and logs]
  F --> M[Lightsail network metrics]
  U --> L[Host traffic counters]
```

## 范围与复用

跟随教程需要自己的云账号、实例和合法 SSH 访问。示例使用占位符，私钥、UUID、Reality 私密参数和完整节点链接不应进入公开文档。本轮没有配置服务器、创建付费资源或执行实际连通测试；教程存在也不能证明原实例的当前状态。

历史保留了初始资料和中文指南完成记录。这是历史实践资料，不是承诺持续维护的发行项目。复用前应查阅 AWS、sing-box 和客户端的当前官方文档。

## 署名与许可

本仓库记录 pasariga 的个人实践与 AI 辅助工作流，相关平台和工具仍属于各自作者。当前没有仓库级许可证文件，本 README 不新增许可，也不替代上游软件条款。

如果发现步骤和实际界面不符，欢迎[提 Issue](https://github.com/pasariga/aws-lightsail-vps-guide/issues/new)。如果这份指南帮你跑通了流程，欢迎 Star。
