---
summary: "配对、运营商范围、角色上限和一网关即一信任域边界"
title: "身份和角色"
read_when:
  - "您正在配置网关角色、范围或身份识别前门"
  - "您需要知道 OpenClaw 如何限制一个人可以达到的范围"
  - "您正在评估 OpenClaw 的多租户使用"
---

经过设备验证的控制平面客户端提供签名身份并通过 [pairing](/gateway/pairing)。重新连接更广泛的设备范围需要批准。其他准入路径包括经过验证的前门和配置的本地或共享秘密访问。将 DM 策略设置为 [pairing](/channels/pairing) 时，未知发件人将获得配对代码，而不是代理。身份感知前门（[Tailscale](/gateway/tailscale)、[可信代理](/gateway/trusted-proxy-auth)、[Cloudflare Access](/gateway/cloudflare-access)）将经过验证的身份映射到范围。

Required [operator scopes](/gateway/operator-scopes#scope-levels) are derived per request from the actual parameters before dispatch, and methods with no scope classification are denied rather than allowed. Write and admin operations require their corresponding scopes. [`gateway.roles`](/gateway/operator-scopes) assigns named person-level roles: visibility into other people's sessions, an agent allow-list, and a scope ceiling that is intersected with whatever connection auth granted, never added to it. Profiles without a valid assignment receive the configured default role; configure that role as deny-all for a hardened deployment. Omitting `gateway.roles` leaves the role boundary disabled. [Multi-user sessions](/concepts/multi-user) record an immutable creator, an assignable owner, and a bounded participant history, and verified GitHub identity can flow through to `Co-authored-by` trailers and PR-linked session transcripts ([user model](/concepts/user-model)).

我们的 [ 安全文档 ](/gateway/security) 定义了范围：一个网关就是一个信任域。角色组织已经相互信任的人之间的协作。对于相互不信任的租户，最好在单独的 OS 用户或主机下运行具有自己的状态和凭据的单独网关。请参阅 [ 安全信任模型](/gateway/security/trust-model)。
