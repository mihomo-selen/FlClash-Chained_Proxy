# FlClash安卓版 - 链式代理配置静态住宅 IP（扩展脚本）

2026年12月23日 · @Selen

## 原理

链式代理让流量先经过机场节点，再从静态住宅 IP 出去，目标网站看到的是住宅 IP。机场节点负责连得通，住宅 IP 负责出口固定。

```
手机 → 机场节点（前置） → 静态住宅 IP（出口） → 目标网站
```

本教程用 FlClash 安卓版的**扩展脚本**实现：节点名自动读取，不用手抄；订阅更新后依然有效；`sites` 模式下机场原有的分组和分流规则保留（`all` 模式保留分组，替换规则）。

脚本与 [Clash Verge Rev 版教程](https://github.com/mihomo-selen/selen)完全相同。区别在于：FlClash 的脚本要在**每个订阅上单独选用**，安卓端通过 VPN 接管流量。

## 准备工作

- [FlClash](https://github.com/chen08209/FlClash/releases) 安卓版。本文菜单名按 v0.9.7 源码整理，旧版本界面和内核不同，请先升级。
- 一个能正常使用的机场订阅
- 一个静态住宅代理（SOCKS5 或 HTTP），记下地址、端口、用户名、密码

请遵守所在地法律，以及代理商和目标网站的服务条款。住宅 IP 不保证账号不被风控。

## 配置步骤

1. 打开「配置」页，添加机场订阅并选中，点启动按钮，先确认能正常上网。
2. 点订阅卡片的菜单，选「扩展」→「前往配置脚本」。
3. 点右上角「添加」→「从零开始」。
4. 删掉编辑器里的默认内容，粘贴下一节的脚本，只改开头的参数。
5. 保存，名称填「住宅IP链式」。
6. 返回「扩展」页，在「扩展脚本」里选中「住宅IP链式」。
7. 出现「立即应用」时点它。
8. 在「仪表盘」把出站模式设为「规则」，停止后重新启动一次。

手机上不方便编辑时，可以在电脑上改好参数，存成 `.js` 文件传到手机，在第 3 步选「通过文件导入」。

换了订阅或新增订阅时，需要对那个订阅重复第 6 步。

另外检查两处，避免覆盖脚本结果：

- 「工具」→「DNS」里不要添加覆写项，否则会盖过脚本里的 DNS 设置。
- 订阅的「扩展」页里不要添加附加规则，它们会排在脚本规则前面。

## 脚本内容

```javascript
// ===== 只需要改这一段 =====
const HOME = {
  name: "住宅IP",
  type: "socks5",          // 或 "http"
  server: "1.2.3.4",
  port: 443,
  username: "你的用户名",
  password: "你的密码",
};
const MODE = "all";        // "all"：国外流量都走住宅；"sites"：只有下面的网站走住宅
const SITES = ["ipinfo.io", "ping0.cc", "example.com"];
const UDP = false;         // 确认代理商支持 SOCKS5 UDP 后再改成 true
// ===== 下面不用改 =====

function main(config) {
  const nodes = (config.proxies || [])
    .map((p) => p.name)
    .filter((n) => n !== HOME.name && !/剩余|到期|过期|官网|流量|套餐/.test(n));
  const providers = Object.keys(config["proxy-providers"] || {});
  if (!nodes.length && !providers.length) return config;

  const front = {
    name: "前置节点",
    type: "url-test",
    proxies: nodes,
    use: providers,
    url: "https://www.gstatic.com/generate_204",
    interval: 300,
    tolerance: 50,
  };
  const exit = { name: "住宅出口", type: "select", proxies: [HOME.name] };

  config.proxies = [
    ...(config.proxies || []),
    { ...HOME, udp: UDP, "dialer-proxy": front.name },
  ];
  config["proxy-groups"] = [exit, front, ...(config["proxy-groups"] || [])];

  if (MODE === "all") {
    config.rules = [
      "GEOSITE,private,DIRECT",
      "GEOIP,private,DIRECT,no-resolve",
      "GEOSITE,cn,DIRECT",
      "GEOIP,CN,DIRECT",
      ...(UDP ? [] : ["NETWORK,UDP,REJECT"]),
      "MATCH,住宅出口",
    ];
  } else {
    const mine = SITES.flatMap((d) => [
      ...(UDP ? [] : [`AND,((NETWORK,UDP),(DOMAIN-SUFFIX,${d})),REJECT`]),
      `DOMAIN-SUFFIX,${d},住宅出口`,
    ]);
    config.rules = [...mine, ...(config.rules || [])];
  }
  config.dns = {
    enable: true,
    ipv6: false,
    "enhanced-mode": "fake-ip",
    "fake-ip-range": "198.18.0.1/16",
    "fake-ip-filter": ["*.lan", "*.local", "+.msftconnecttest.com", "+.msftncsi.com"],
    "respect-rules": true,
    "default-nameserver": ["223.5.5.5", "119.29.29.29"],
    "proxy-server-nameserver": ["https://doh.pub/dns-query", "https://dns.alidns.com/dns-query"],
    nameserver: ["https://1.1.1.1/dns-query", "https://8.8.8.8/dns-query"],
    "nameserver-policy": {
      "geosite:private,cn": ["https://doh.pub/dns-query", "https://dns.alidns.com/dns-query"],
    },
  };
  return config;
}
```

| 模式 | 走住宅 IP 的流量 | 机场原规则 | 适合 |
| --- | --- | --- | --- |
| all | 除国内和局域网外的全部流量 | 被替换 | 要求出口始终一致 |
| sites | 仅 SITES 列出的域名 | 保留 | 节省住宅流量，视频走机场 |

`UDP = false` 时脚本会拒绝相应的 UDP 流量，让浏览器从 QUIC 退回 TCP。游戏和语音通话可能因此受影响。

## 验证与防泄漏

先在「代理」页确认出现了「住宅出口」和「前置节点」两个组，出站模式为「规则」，FlClash 处于启动状态。

1. 浏览器打开 [ipinfo.io](https://ipinfo.io)，显示的应是你的住宅 IP。
2. 打开 [ping0.cc](https://ping0.cc)，核对 IP、归属地和类型。
3. 在「请求」页（底部没有时到「工具」里找）查看链路，目标网站应经过「住宅出口」。

防泄漏设置：

- [ ] 「工具」→「访问控制」：确认需要走住宅 IP 的应用没有被排除在 VPN 之外。
- [ ] 住宅代理不支持 IPv6 时，在「工具」→「网络」里保持 IPv6 关闭。
- [ ] 安卓系统设置里的「私人 DNS」设为关闭，避免它干扰脚本的 DNS 设置。
- [ ] 到 [browserleaks.com/dns](https://browserleaks.com/dns) 检查 DNS。
- [ ] 到 [browserleaks.com/webrtc](https://browserleaks.com/webrtc) 确认没有暴露真实 IP。
- [ ] 分享截图、脚本或备份文件前，删掉代理地址、用户名和密码。

## 常见问题排查

| 现象 | 可能原因 | 处理办法 |
| --- | --- | --- |
| 住宅节点测速超时 | 当前前置节点连不上住宅代理 | 把脚本里 `url-test` 改为 `select`，手动换地区测试 |
| 所有前置节点都超时 | 账号密码、端口或协议填错，或代理商限制来源 IP | 核对后台信息，换 `http` 类型试试，检查白名单（手机网络的 IP 会变化） |
| 出口仍是机场 IP | 流量命中了其他规则，或出站模式不是「规则」 | 看「请求」页的命中规则，确认出站模式、MODE 和 SITES |
| 没有出现新分组 | 脚本没有选用、没有应用或运行报错 | 检查「扩展脚本」是否选中，看报错提示和日志 |
| 某个应用不走代理 | 被访问控制排除 | 检查「访问控制」名单 |
| 速度慢 | 绕路太远 | 前置节点选离住宅 IP 近的地区 |

「前置节点」的自动测速只衡量到机场节点的延迟，不代表它到住宅代理一定通畅。

## 验证范围

脚本在 Node 中用示例数据测试，all/sites、UDP 开/关、SOCKS5/HTTP 共 8 种组合的输出符合预期。菜单路径和覆盖关系依据 [FlClash v0.9.7 源码](https://github.com/chen08209/FlClash)整理。

FlClash 从 v0.9.6 起改用 [Concord 内核](https://github.com/concord-net/concord)，原教程的 mihomo 校验结果不适用。8 种组合已用示例订阅在 v0.9.7 对应的 Concord 源码上完成脚本执行和配置加载，全部通过，无警告。该校验在 Linux 上进行，为适配较旧的编译器调整过构建文件，且不包含 FlClash 应用设置的覆盖。

本方案已在安卓真机上验证。不同机场和住宅代理的情况有差异，请仍按上面的步骤检查出口 IP 和泄漏。

参考：[原教程 imqixia/howtoisp](https://github.com/imqixia/howtoisp) · [Mihomo dialer-proxy 文档](https://wiki.metacubex.one/en/config/proxies/dialer-proxy/) · [Clash Verge Rev 脚本文档](https://www.clashverge.dev/guide/script.html) · [FlClash 项目源码](https://github.com/chen08209/FlClash) · [FlClash v0.9.7 Release](https://github.com/chen08209/FlClash/releases/tag/v0.9.7) · [Concord 内核](https://github.com/chen08209/FlClash)

---

# 🚀 AIR Kxsw
### NETWORK & AI SOLUTIONS

**让网络连接更简单，让 AI 应用触手可及。**

提供代理客户端、稳定机场订阅、纯净 ISP 住宅 IP，以及 Claude、ChatGPT、Sora、Grok 等 AI 应用一站式安装配置服务。

[![Telegram 频道](https://img.shields.io/badge/Telegram-频道公告-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Air_Kxsw)
![免费代理客户端](https://img.shields.io/badge/Proxy-免费客户端-6366F1?style=for-the-badge)
![ISP Residential IP](https://img.shields.io/badge/ISP-Residential%20IP-16A085?style=for-the-badge)
![AI Solutions](https://img.shields.io/badge/AI-One%20Stop%20Service-8B5CF6?style=for-the-badge)

---

## 🌐 OUR SERVICES · 服务项目

| 🌐 网络代理服务 | 🏠 ISP 住宅 IP |
|:---|:---|
| 提供常用网络代理工具及相关服务。 | 提供纯净 ISP 静态住宅 IP 相关服务。 |
| - 🆓 免费代理客户端 | - 🏡 原生 ISP 住宅 IP |
| - ⚡ 稳定机场订阅 | - 📍 日本静态住宅 IP |
| - 🌍 多地区网络线路 | - 🔒 固定 IP 接入 |
| - 🔧 客户端安装与配置 | - 🔗 代理链路搭建 |
| - 🛠️ 节点调试与故障排查 | - 🔍 IP 质量与网络检测 |

| 🤖 AI 应用服务 | ⚙️ 技术支持服务 |
|:---|:---|
| 主流 AI 应用安装、配置及使用指导。 | 从入门安装到进阶环境搭建。 |
| - Claude | - 💻 代理客户端安装 |
| - ChatGPT | - 🔧 机场订阅配置 |
| - Sora | - 🌐 网络环境搭建 |
| - Grok | - 🔗 代理链路优化 |
| - 更多 AI 应用持续更新 | - 🤝 一对一技术支持 |

---

## 📢 CONTACT US · 联系我们

<p align="center">
  欢迎联系 AIR Kxsw，获取服务信息与技术支持。
</p>

<table align="center">
<tr>
<td align="center" width="50%">

**💬 微信联系**

<img src="./assets/wechat-qr.webp" width="110" alt="微信二维码">

<sub>扫码添加 · 一对一咨询</sub>

</td>
<td align="center" width="50%">

**✈️ Telegram 频道**

<a href="https://t.me/Air_Kxsw">
<img src="https://img.shields.io/badge/Join_Telegram-立即加入-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="加入 Telegram 频道">
</a>

<sub>公告 · 更新 · 技术分享</sub>

[https://t.me/Air_Kxsw](https://t.me/Air_Kxsw)

</td>
</tr>
</table>

---

<p align="center">
  <b>AIR Kxsw</b><br>
  NETWORK · RESIDENTIAL IP · AI SOLUTIONS<br>
  <sub>网络代理 · ISP 住宅 IP · AI 应用一站式服务</sub><br>
  <sub>请遵守所在地法律法规及相关平台服务条款。</sub>
</p>

---
