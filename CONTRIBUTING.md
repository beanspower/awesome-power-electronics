# 参与贡献 / Contributing Guide

感谢你为 **Awesome Power Electronics** 贡献资源！无论是新增优秀开源项目、AI 工具、数据集，还是修正分类、补充说明或清理死链，都非常欢迎。

## 收录标准 / Inclusion Criteria

推荐的资源建议尽量满足以下条件：

1. **相关性**：属于电力电子、开关电源、数字控制、磁性元件、电机驱动、光储/BMS 或 AI × 电力电子 / AI4EDA 范畴。
2. **可访问 & 开源优先**：公开可访问、无强制付费墙；硬件项目优先收录附带原理图/PCB/BOM/固件或仿真文件的仓库。
3. **非空壳 / 有维护价值**：文档清晰、有实际代码/模型/硬件设计，避免纯宣传页或长期无内容的占位仓库。
4. **说明真实客观**：简要描述核心价值、适用场景和工具链，避免夸张营销措辞。

## 条目格式 / Entry Format

每个 Pull Request 建议同时更新 `README.md` 与 `README_EN.md`（若仅提交中文，维护者也可协助补充英文）：

```markdown
- **[owner/repo](https://github.com/owner/repo)** ![Stars](https://img.shields.io/github/stars/owner/repo?style=flat-square&label=Stars)
  - `标签1` `标签2` `工具/平台` | 一句话说明核心价值、拓扑/规格以及是否含 PCB / 源码 / 仿真。
```

> 说明：如果是 GitHub **Organization** 主页（无具体仓库名），可省略 Stars 徽章，避免徽章失效。

## 提交流程 / How to Contribute

1. Fork 本仓库并创建新分支。
2. 按上述格式在对应板块中添加条目（尽量放到最合适的子分类）。
3. 提交 PR，简述新增资源的亮点以及你是否实际使用/验证过。
4. 若不方便改 Markdown，也可直接提交 [资源推荐 Issue](.github/ISSUE_TEMPLATE/submit-resource.yml)。
