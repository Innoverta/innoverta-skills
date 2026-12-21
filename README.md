# Innoverta Skills for Claude

![Innoverta](plugins/innoverta-guidance/innoverta-icon.png)

Practical English and Arabic business guidance for Claude, built around Innoverta's free web tools. Ask Claude about a business plan, an opportunity, financing, valuation, ownership or pricing, and it will help you prepare your inputs and guide you through the right Innoverta tool. The calculations themselves run on the Innoverta websites, not inside Claude.

## What's included

One plugin, **innoverta-guidance**, with twelve skills:

| Skill | Helps with | Live tool |
|---|---|---|
| innoverta-advisor | Choosing the right tool or framework for a business decision | [innoverta.com](https://www.innoverta.com/) |
| planova | Business plans and one-to-five-year feasibility projections | [Planova](https://www.innoverta.com/planova/) |
| oppnext | Discovering and comparing business opportunities | [OppNext](https://www.innoverta.com/oppnext/) |
| finova | Comparing debt, equity, revenue-based, asset-based finance and grants | [Finova](https://www.innoverta.com/finova/) |
| value-engine | Estimating the value of an existing SME | [ValuEngine](https://www.innoverta.com/ve/) |
| caply | Cap tables, ESOP, vesting and round dilution | [Caply](https://www.innoverta.com/caply/) |
| assetfirst | Owner dependence and transition readiness | [AssetFirst](https://www.innoverta.com/assetfirst/) |
| portova | Personal or family wealth and portfolio planning | [Portova](https://www.innoverta.com/portova/) |
| costova | Pricing a product or service from its costs | [Costova](https://www.innoverta.com/costova/) |
| asset-first-entrepreneur | The Asset-First Entrepreneur framework | [AFE](https://www.innoverta.com/afe/) |
| market-first-graduate | The Market-First Graduate framework for student ventures | [MFG](https://www.innoverta.com/MFG/) |
| innoverta-save-resume | Saving progress as JSON and resuming later; Planova JSON drafts | — |

## Install in Claude Code

```
/plugin marketplace add Innoverta/innoverta-skills
/plugin install innoverta-guidance@innoverta-skills
```

Start a new session and try `/innoverta-guidance:innoverta-advisor`, or just ask a business question.

## Use in the Claude app (claude.ai, desktop, mobile)

Skills need a Claude plan with skills enabled (Settings → Capabilities).

1. Download this repository (**Code → Download ZIP**) and unzip it.
2. Pick the skill folders you want from `plugins/innoverta-guidance/skills/` (for example `innoverta-advisor` and `planova`).
3. Zip each skill folder on its own, so the zip contains the folder with its `SKILL.md` inside.
4. In Claude, open **Settings → Capabilities → Skills**, choose **Upload skill**, and upload each zip.

Where your plan offers plugin uploads, you can instead zip the whole `plugins/innoverta-guidance` folder and upload it as a plugin.

## Try it

- "I want a five-year business plan for a manufacturing company."
- "I have AED 300,000 and want to explore business opportunities."
- "Help me understand the assumptions behind my SME valuation."
- "أريد معرفة الأداة المناسبة لتمويل توسعة مشروعي."

## Privacy

These skills are instructions only. They include no server, send nothing to Innoverta, and don't read your browser storage. One optional offline Python helper checks JSON files you choose. Estimates do not guarantee funding, business success, legal compliance or a sale price.

## License

See [LICENSE](LICENSE). Contact: [contact@innoverta.com](mailto:contact@innoverta.com) · [innoverta.com](https://www.innoverta.com/)
