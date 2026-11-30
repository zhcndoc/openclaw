---
summary: "OpenClaw 官方支持、安全分享诊断信息，以及缺陷和安全问题的报告渠道"
read_when:
  - 你需要配置 OpenClaw，或遇到了文档未解决的问题
  - 你想了解如何寻求支持或报告缺陷
  - 你正在准备分享诊断信息
title: "获取支持"
---

访问 [community.openclaw.ai](https://community.openclaw.ai/) 获取 OpenClaw 官方支持。

## <a id="start-with-self-service-help"></a> 先查阅自助指南

- 安装和初始设置请参阅[入门](/start/getting-started)。
- 根据症状诊断问题请参阅[故障排查](/help/troubleshooting)。
- 常见设置和运维问题请参阅[常见问题](/help/faq)。
- 连接和服务问题请参阅 [Gateway 故障排查](/gateway/troubleshooting)。

如果这些指南未能解决问题，请在应用中选择 **Support** 或 **Get support**，也可访问上方的支持网站。Discord 仍用于社交和贡献者协作。官方支持通过上述入口提供。

## <a id="what-to-include"></a> 提供哪些信息

描述你想完成的操作、实际结果、预期结果，以及复现问题所需的最少步骤。请附上 OpenClaw 版本、操作系统、安装方式和相关错误信息。

可用以下命令获取诊断信息。

```bash
openclaw status --all
openclaw gateway status --deep
```

[OpenClaw triage](/cli/triage) 可以生成诊断结果和支持归档。发布前请检查所有诊断信息、截图和归档，移除凭据、令牌、私密消息及其他个人信息。请勿发布完整配置或状态目录。

## <a id="bugs-and-security-reports"></a> 报告缺陷和安全问题

- 如遇到**可复现的产品缺陷或文档错误**，请在 [GitHub 议题选择页](https://github.com/openclaw/openclaw/issues/new/choose)选择合适的模板，附上复现步骤和相关证据。设置问题请在支持网站提出。
- 如发现**安全漏洞**，请按 [SECURITY.md](https://github.com/openclaw/openclaw/blob/main/SECURITY.md) 的说明私下报告。请勿在公开支持主题或 GitHub 议题中发布漏洞细节。
