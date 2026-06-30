# Osaurus

| 维度 | 内容 |
|------|------|
| **用途** | 原生 macOS AI Agent 框架 — 直接读取 macOS 无障碍节点树操作 App，无需视觉模型。支持本地/云端模型、沙箱执行、MCP、隐私过滤 |
| **标签** | macOS Agent | Swift | Accessibility | AI代理 | 桌面自动化 |
| **技术栈** | Swift | Apple Silicon | MLX | Containerization(vsock) | MCP |
| **内部版本** | V1-20260701 |
| **关联** | upstream: `https://github.com/osaurus-ai/osaurus.git` | fork: `https://github.com/weikejia123/osaurus.git` |

## 目录结构

```
osaurus/
├── App/           # macOS App 层（UI, Agent Loop, Sandbox Manager）
├── Packages/      # Swift Packages 核心模块
├── sandbox/       # Linux VM 沙箱（Alpine + vsock 桥接）
├── docs/          # 项目文档
├── scripts/       # 构建/测试/部署脚本
└── my-docs/       # 我的分析文档
```

## 关键特性

- 原生 Swift 实现，不依赖 Electron/Python/CLI
- 直接操作 macOS Accessibility API（无障礙节点树）
- 不抢占鼠标光标（后台运行）
- 沙箱代码执行（Apple Containerization + vsock）
- 完整 MCP 支持（Server + Client 双向）
- 三层隐私过滤（端侧分类器 + 正则 + post-scrub）
- 加密身份体系（secp256k1 + X25519 端到端加密通道）
