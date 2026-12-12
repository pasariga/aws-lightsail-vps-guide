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

## Performance audit / 性能审计

### TCP congestion control / TCP 拥塞控制（2026-10）

先测量，再修改，每次只改变一个变量。测试记录保留了两组 CUBIC → BBR → CUBIC 对照，而不是只比较单次测速。

| 场景 | CUBIC | BBR | 恢复 CUBIC |
| --- | ---: | ---: | ---: |
| 夜间 10 MB 平均吞吐（MB/s） | 0.032 | 0.780 | 0.054 |
| 夜间 50 MB 平均吞吐（MB/s） | 0.022 | 1.498 | 0.033 |
| 上午 10 MB 平均吞吐（MB/s） | 0.716 | 2.354 | 1.614 |
| 上午 50 MB 平均吞吐（MB/s） | 0.334 | 5.881 | 0.286 |

每次下载最多 45 秒，平均速度包含超时后的部分下载。上午 BBR 的两次 50 MB 下载约 8.5 秒完成，但 TCP 建连均值约 283 → 280 ms，首次连接及 P95 并未稳定改善，1 MB 小文件在该组测试中反而略慢。

因此本实例保留 BBR，队列调度仍为原来的 mq + fq_codel。没有继续调整 MTU、mux 或其他网络参数；回滚路径经过验证。测试时 CPU、内存和网卡指标未显示资源饱和。这只是该实例、该测试路径和时段的结果，不是通用调优模板。

BBR improved sustained throughput in this particular test, not physical round-trip latency. Keep the baseline and rollback path; do not assume that a larger instance or more tuning will fix a network-path bottleneck.

### Client-side DNS audit / 客户端 DNS 审计（2026-12-12）

后续一次审计发现，原有客户端在地理 IP 分类前进行的 DNS 解析增加了部分 AI 服务的首次连接耗时。调整客户端后，六个端点的分流前本地 DNS 查询记录由 12 降至 0，TLS 就绪平均耗时由 578 ms 降至 325 ms，P95 由 1128 ms 降至 376 ms；国内样本仍为 14/14 直连。服务端未作任何变更。

详情与验证范围见 [客户端配置](05-client-config.md)。这些小样本仅说明受控测试中的改善；手机实测、长连接和切网恢复仍待验收。

### Incident diagnosis / 故障诊断

| 现象 | 优先核对 |
| --- | --- |
| 整机疑似重启 | 核对系统启动时间、上一轮启动日志、Lightsail 历史状态检查和 CloudTrail。 |
| CPU / 内存是否不足 | 比较故障窗口内的资源、OOM 记录和 CPU 突发容量，不以套餐大小直接推断原因。 |
| 服务在线但速度变慢 | 比较客户端到实例与实例自身出站的表现，记录延迟、重传、吞吐及失败率。 |
| 单设备无法联网 | 对比同一网络上的其他设备、国内服务与客户端实际连接记录；核对系统代理、DNS 和 TUN。 |
| HTTPS 证书异常 | 保留错误时间与可安全取得的证书验证结果，核对目标、证书链和实际请求路径；不要忽略证书警告。 |

Lightsail 的系统状态检查与实例状态检查提供不同层面的故障线索。2026 年 9 月曾遇到整机非正常中断，历史系统状态检查也出现失败；这比单纯的客户端断线更支持基础设施侧异常，但没有足够证据确认具体宿主机故障。后续的客户端证书问题不能直接归因于这次事件。

### Lightweight monitoring / 轻量监控

- 区分日志文本中的 ERROR/WARN 与 journald 优先级，避免因过滤方式不同而漏计。
- 记录 timeout、握手失败、连接结束和 TCP 重传等聚合计数。日志条目数不等于独立故障次数，重传增量没有适当分母时也不能解释为重传率。
- 监控只保存时间、状态、资源与性能统计；不额外记录用户访问域名、URL、认证参数或通信内容，不新增公网监控入口。
- 对比同一时间窗口的多个指标，保留原始基线与采样限制。没有数据支持时，不自动修改生产配置。

See also / 参考：[Lightsail instance health metrics](https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-instance-health-metrics-in-amazon-lightsail.html).
