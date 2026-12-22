# Innoverta Skills for Claude

![Innoverta](plugins/innoverta-guidance/.claude-plugin/icon.png)

Practical English and Arabic business guidance for Claude, built around Innoverta's free web tools. Ask Claude about a business plan, an opportunity, financing, valuation, ownership or pricing, and it will help you prepare your inputs and guide you through the right Innoverta tool. The plugin includes the Innoverta connector, so Claude can run quick or step-by-step OppNext, Costova, Planova, Finova, ValuEngine, Caply and Portova studies right in the chat after you approve the inputs. Afterwards you can save a file and open it in the matching web tool.

## What's included

One plugin, **innoverta-guidance**, with the **Innoverta** connector (`https://mcp.innoverta.com/mcp`, no sign-in) and twelve skills:

| Skill | Helps with | Live tool |
|---|---|---|
| innoverta-advisor | Choosing the right tool or framework for a business decision | [innoverta.com](https://www.innoverta.com/) |
| planova | Quick or step-by-step feasibility studies (1–5 years) and business plans | [Planova](https://www.innoverta.com/planova/) |
| oppnext | Quick or step-by-step search for business ideas: models to investigate, connected businesses, comparison and tests | [OppNext](https://www.innoverta.com/oppnext/) |
| finova | Quick or step-by-step comparison of loans, equity, revenue-based and asset-based finance, and grants | [Finova](https://www.innoverta.com/finova/) |
| value-engine | Quick or step-by-step estimate of what an existing SME is worth | [ValuEngine](https://www.innoverta.com/ve/) |
| caply | Quick or step-by-step ownership plans: cap table, option pool, vesting and round dilution | [Caply](https://www.innoverta.com/caply/) |
| assetfirst | Owner dependence and transition readiness | [AssetFirst](https://www.innoverta.com/assetfirst/) |
| portova | Quick or step-by-step personal and family wealth plans: goals, emergency cash, concentration and investment checks | [Portova](https://www.innoverta.com/portova/) |
| costova | Quick or step-by-step pricing of a product or service from its costs | [Costova](https://www.innoverta.com/costova/) |
| asset-first-entrepreneur | The Asset-First Entrepreneur framework | [AFE](https://www.innoverta.com/afe/) |
| market-first-graduate | The Market-First Graduate framework for student ventures | [MFG](https://www.innoverta.com/MFG/) |
| innoverta-save-resume | Saving progress as JSON and resuming later; Planova JSON drafts | — |

## Install in Claude Code

```
/plugin marketplace add Innoverta/innoverta-skills
/plugin install innoverta-guidance@innoverta-skills
```

On Claude Code 2.1.275 or later, one step does both: `/plugin install innoverta-guidance --marketplace Innoverta/innoverta-skills`.

Start a new session and try `/innoverta-guidance:innoverta-advisor`, or just ask a business question.

## Use in the Claude app (claude.ai, desktop, mobile)

Skills need a Claude plan with skills enabled (Settings → Capabilities).

1. Download the zip for each skill you want from the [latest release](https://github.com/Innoverta/innoverta-skills/releases/latest). Don't unzip it. Start with [innoverta-advisor.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/innoverta-advisor.zip). All skills: [asset-first-entrepreneur.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/asset-first-entrepreneur.zip), [assetfirst.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/assetfirst.zip), [caply.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/caply.zip), [costova.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/costova.zip), [finova.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/finova.zip), [innoverta-advisor.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/innoverta-advisor.zip), [innoverta-save-resume.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/innoverta-save-resume.zip), [market-first-graduate.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/market-first-graduate.zip), [oppnext.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/oppnext.zip), [planova.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/planova.zip), [portova.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/portova.zip), [value-engine.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/value-engine.zip).
2. In Claude, open **Settings → Capabilities → Skills**, choose **Upload skill**, and upload each zip.

Where your plan offers plugin uploads, you can instead upload [innoverta-guidance-plugin.zip](https://github.com/Innoverta/innoverta-skills/releases/latest/download/innoverta-guidance-plugin.zip) as a plugin.

## Try it

- "Quick Planova study for a small café."
- "Guide me through a Planova study, step by step."
- "Quick Costova study: what should I charge for a latte?"
- "Quick ValuEngine valuation of my bakery."
- "Quick Finova study: how should I fund a second branch?"
- "Quick Caply study: how much do we keep if we raise 1 million?"
- "Quick Portova plan: can my family fund our goals?"
- "Quick OppNext study: which business ideas should I investigate?"
- "I want a five-year business plan for a manufacturing company."
- "I have AED 300,000 and want to explore business opportunities."
- "Help me understand the assumptions behind my SME valuation."
- "أريد معرفة الأداة المناسبة لتمويل توسعة مشروعي."

## Privacy

The plugin includes one remote connector, Innoverta (`https://mcp.innoverta.com/mcp`, no sign-in). When you approve a study summary, Claude sends only those inputs to Innoverta's calculation service, hosted on Cloudflare, which does not store or log them. Nothing is sent before you approve, and nothing is read from your browser storage. Leave out personal details such as names. Privacy policy: [innoverta.com/support/#privacy](https://innoverta.com/support/#privacy). You can also add the connector on its own: [innoverta.com/connect](https://innoverta.com/connect/). Estimates do not guarantee funding, business success, legal compliance or a sale price.

## License

See [LICENSE](LICENSE). Contact: [contact@innoverta.com](mailto:contact@innoverta.com) · [innoverta.com](https://www.innoverta.com/)
