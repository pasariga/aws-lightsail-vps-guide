# 05. Shadowrocket 与 FlClash / Mihomo

服务端正常运行后，我让 AI 读取 `/etc/sing-box/config.json` 的真实参数，再生成客户端配置。这里有一个很重要的限制：只读取现有 UUID 和 Reality Key，不重新生成，否则已经运行的节点会被直接改坏。

## Shadowrocket

Shadowrocket 可以导入 VLESS 分享链接。公开文档里不放完整链接，只记录它需要的字段：

- Server：`YOUR_SERVER_IP`
- Port：`443`
- UUID：`YOUR_UUID`
- Flow：`xtls-rprx-vision`
- Security：Reality
- SNI：`YOUR_SNI`
- Reality Public Key：`YOUR_REALITY_PUBLIC_KEY`
- Short ID：`YOUR_SHORT_ID`
- Fingerprint：`chrome`

实际分享链接由 AI 根据服务器当前配置生成。我只在自己的客户端文件中保存，不提交 Git。

## FlClash / Mihomo

Mihomo 兼容配置可以写成下面的结构：

```yaml
proxies:
  - name: AWS-Tokyo
    type: vless
    server: YOUR_SERVER_IP
    port: 443
    uuid: YOUR_UUID
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: YOUR_SNI
    reality-opts:
      public-key: YOUR_REALITY_PUBLIC_KEY
      short-id: YOUR_SHORT_ID
    client-fingerprint: chrome
```

Reality Private Key 只留在服务端，绝对不能写进 Shadowrocket 或 Mihomo 配置。

## 导入和验证

Shadowrocket 这边，把 AI 生成的私有分享链接复制到设备中导入，选择 `AWS-Tokyo` 节点并使用规则模式。链接只保存在自己的客户端资料里，不放进仓库或截图。

FlClash 这边，把生成的 YAML 保存为本地配置并导入，选择 `AWS-Tokyo`，模式设为 Rule。需要接管更多 Windows 应用流量时再开启 TUN / 虚拟网卡，不必为了测试节点先改系统代理以外的设置。

我先测试节点本身能否连接，再分别打开一个应走代理的服务和一个应直连的国内服务。两边都符合预期后，才继续增加白名单规则。

## 分流配置的演进

最早采用的是海外服务白名单：指定服务使用代理，其余流量直连。后来为了简化维护，改为局域网及中国大陆 IP 直连，其余流量交给默认代理组。这两种方案是不同阶段的实践记录，并不是同一份配置。

仅按 IP 地理分类并不总能准确识别应用的连接路径。域名在进入 GEOIP 判断时可能先触发 DNS 解析，给首次连接增加额外等待；国内应用也可能使用不同地区的 CDN。因此我在更新客户端时，同时检查域名分类、IP 分类、DNS 策略和实际规则命中情况，而不是只看出口 IP。

### 2026-12-12：DNS 与首次连接优化

这次把指定 AI / Google 服务的域名匹配放在需要解析目标 IP 的地理分类规则之前，保留原有国内分流、Fake-IP 与国内 DoH 策略。未修改服务器或节点认证参数。

Windows 上使用 Mihomo v1.19.33 进行同内核对照，记录如下：

| 指标 | 原配置 | 新配置 |
| --- | ---: | ---: |
| 6 个 AI / Google 端点触发的本地分流 DNS 查询记录 | 12 | 0 |
| TLS 就绪平均耗时 | 578 ms | 325 ms |
| TLS 就绪 P95 | 1128 ms | 376 ms |
| 国内测试样本命中 DIRECT | 14/14 | 14/14 |

新配置通过内核配置检查。上述结果来自固定的小样本测试，不代表全部网站、任意网络环境或 AI 回复生成速度都能获得同等提升。Windows 实际日常使用配置在本次审计时尚未切换。

Windows 和 Android 共用 Mihomo 兼容 YAML；iOS 使用 Shadowrocket 原生分流配置，继续使用已导入的节点。两个客户端的配置格式不同，不能直接互换。

### 导入新版与回退

- 先备份现有配置，新配置以独立文件导入，不覆盖唯一可用的版本。
- FlClash 在 Rule 模式下选择正确的代理组；Windows 使用 TUN 时保留原来有效的系统代理设置。
- Shadowrocket 保留现有节点，导入对应格式的规则文件，在全局路由中选择“配置”。
- 分别测试国内服务和已指定的外部服务，核对客户端连接记录中的实际规则命中、DNS 和出口，而不是只检查一个 IP 查询网页。
- 若出现问题，切回原配置。不要为了客户端兼容性问题重新生成服务端密钥。

### 目前的验证边界

Windows 已完成上述受控对照，Android 微信兼容性、iOS 导入效果、Wi-Fi / 蜂窝切换、锁屏恢复以及 ChatGPT 登录后的 WebSocket 和回复续传仍需实际设备验证。此前偶发的异常证书提示也没有确认根因。

遇到证书信任错误时，不要跳过 TLS 验证。也不要因为网页显示某个国家的出口 IP，就认为所有应用请求均经过同一条路径。

公开仓库仅保留脱敏说明，不提供个人使用中的完整配置、分享链接或认证参数。

参考：[Mihomo 路由规则](https://wiki.metacubex.one/en/config/rules/) · [Mihomo DNS](https://wiki.metacubex.one/en/config/dns/)
