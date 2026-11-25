# Maintenance and troubleshooting / 维护与故障排查

## Before changing anything / 变更前

- Keep a working SSH session open, verify the host key through a trusted source, and review the IPv4 and IPv6 firewall rules separately.
- Record the active service state and the intended rollback. Review every AI-suggested command using your own authorized account and scope.
- 保留一个已连接的 SSH 会话，通过可信来源核对主机密钥，分别检查 IPv4 和 IPv6 防火墙规则。记录服务现状和回退路径。

## Is the issue access, the service, or traffic? / 分辨问题出在哪里

| Symptom / 症状 | Initial checks / 优先检查 |
| --- | --- |
| SSH times out / SSH 超时 | Confirm instance state, intended static address, Lightsail inbound rules and the host firewall. 依次确认实例、地址、云防火墙和主机防火墙。 |
| SSH connects but service is unavailable / SSH 正常、服务不可用 | Check the intended service name with `systemctl status UNIT`, use `journalctl -u UNIT -n 50` for recent errors, and inspect listeners with `ss -lnt`. 核对单元状态、最近日志和监听端口。 |
| Transfer looks high / 流量偏高 | Compare Lightsail Network In/Out with local interface accounting and confirm the applicable region/plan transfer rules. 对照云监控、本机网卡计数和对应地区套餐的流量规则。 |

Historical Ubuntu 24.04 examples were written for one small instance. Verify current image, tool version, pricing and allowances against official documentation before provisioning. 历史记录里的版本和费用以使用时的官方说明为准。

- [AWS Lightsail pricing](https://aws.amazon.com/lightsail/pricing/)
- [Lightsail instance firewall](https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-firewall-and-port-mappings-in-amazon-lightsail.html)
- [Lightsail resource metrics](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-resource-health-metrics.html)
- [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
