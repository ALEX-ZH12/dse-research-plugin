# dse-research-plugin

面向干旱煤矿区生态修复与耐盐 DSE（dark septate endophyte，深色有隔内生真菌）研究的 Agent 插件合集，兼容 [Agent Plugins 1.0.0](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json) 规范，可在 ChatGPT 桌面端（dot）与 Codex CLI 中安装使用。

## 安装

### ChatGPT 桌面端（个人市场）

将本仓库克隆到用户主目录，并让 `~/.agents/plugins/marketplace.json` 指向：

```json
{
  "name": "personal-plugins",
  "plugins": [
    {
      "name": "dse-research-plugin",
      "source": { "source": "local", "path": "./.codex/plugins/dse-research-plugin" },
      "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" }
    }
  ]
}
```

重启 ChatGPT 桌面端 → 插件目录 → My Local Plugins → 安装。

### Codex CLI

```bash
git clone https://github.com/ALEX-ZH12/dse-research-plugin ~/.codex/plugins/dse-research-plugin
```

## 技能清单（13 个）

| 技能 | 用途 | 来源 | 许可 |
|---|---|---|---|
| **dse-research-suite** | 主路由：DSE 证据边界护栏 + 兵团人才项目申报/评审口径（应用·成果转化） | 本仓库原创 | 见下方许可说明 |
| **deep-research** | 自足式深度调研：澄清边界 → 多源检索 → 逐条核验 → 四段式报告 | 本仓库原创 | 见下方许可说明 |
| **endnote-for-word** | Word + EndNote CWYW 自动化（COM 桥，本机 PowerShell） | [felimet/endnote-for-word](https://github.com/felimet/endnote-for-word)（已内置完整脚本与 LICENSE） | MIT |
| **meta-pipe** | 系统综述/Meta 分析 11 阶段管线驱动（PICO → RoB 2 → R 成对/网状 → Quarto → PRISMA 2020 → GRADE/CINeMA），需本机 `D:\Software\Apps\meta-pipe` | 本仓库原创 | 见下方许可说明 |
| deslop | 英文去 AI 味写作 | [stephenturner/skill-deslop](https://github.com/stephenturner/skill-deslop) | MIT |
| anti-defensive-writing | 论文写作全流程阻断"防御性写作" | SkillHub 社区技能 | 未声明（见下） |
| slr-prisma | PRISMA 2020 系统综述流程 | SkillHub 社区技能 | MIT |
| check-citations | CrossRef/Semantic Scholar/OpenAlex 引文核验，识别 AI 幻觉文献 | [PHY041/claude-skill-citation-checker](https://github.com/PHY041/claude-skill-citation-checker) | MIT（README 内声明） |
| openalex | OpenAlex CLI 文献检索与引文追踪 | [shiquda/openalex-skill](https://github.com/shiquda/openalex-skill) | MIT |
| ssci-polish | SSCI 论文润色 | SkillHub 社区技能 | 未声明（见下） |
| biorender-mechanism-figures | 生物医学机制示意图（出版级） | SkillHub 社区技能 | 未声明（见下） |
| academic-figures | 从 JSON/CSV/Excel 一键生成学术图表（48 种图型） | SkillHub 社区技能 | MIT |
| peer-review-zh | 中文检查清单式稿件/基金评审 | SkillHub 社区技能（slug: peer-review） | 未声明（见下） |

## 本机依赖

以下技能在 ChatGPT dot 内仅提供流程指导（dot 无本机执行通道）；在 Codex CLI / 本机模式下可全功能运行：

- **endnote-for-word**：需要 EndNote 2025（CWYW 已注册）+ Word（COM）。桥脚本位于 `scripts/endnote-word.ps1`，用 PowerShell 调用（Bash 直接调 pwsh 会被安全策略拦截）。
- **meta-pipe**：需要本机 `D:\Software\Apps\meta-pipe` 管线（R/Quarto/GRADE 工具链）。

## 许可说明

- 本仓库原创技能（dse-research-suite、deep-research、meta-pipe）：MIT。
- 第三方技能保留其原始许可与归属；上表标注"未声明"的 4 个 SkillHub 技能，其原始发布渠道未附许可文件，按技能市场惯例收录使用，权利归各自作者。若原作者要求移除，请联系仓库所有者。
- `scripts/` 内 EndNote 桥接脚本沿用 [felimet/endnote-for-word](https://github.com/felimet/endnote-for-word) 的 MIT 许可（LICENSE 文件已随附）。

## 引用

如果你在研究中使用了本插件的证据边界护栏或申报口径，欢迎引用仓库地址：

```
https://github.com/ALEX-ZH12/dse-research-plugin
```
