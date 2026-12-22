# Innoverta Guidance for Claude

![Innoverta](.claude-plugin/icon.png)

Use Innoverta's independent business tools with practical English and Arabic guidance. Start with **Innoverta Advisor** to choose a tool, or ask directly about planning, opportunities, financing, valuation, ownership, capability, personal portfolios or sale-level costs. The plugin contains eight tool skills, two framework skills, the Advisor and a JSON save/resume skill (twelve skills total).

Tools: Planova, OppNext, Finova, ValuEngine (Value Engine), Caply, AssetFirst, Portova and Costova. Frameworks: The Asset-First Entrepreneur and The Market-First Graduate. Official website: [Innoverta](https://www.innoverta.com/).

## Use it

In Claude chat, type `/` or use `+` to select an installed skill. In Claude Code, start a fresh session and try `/innoverta-guidance:innoverta-advisor` or `/innoverta-guidance:planova`. A relevant business question can also trigger a skill automatically. For example:

- “I want a five-year business plan for a manufacturing company.”
- “I have AED 300,000 and want to explore business opportunities.”
- “Help me understand the assumptions behind my SME valuation.”
- “أريد معرفة الأداة المناسبة لتمويل توسعة مشروعي.”

For a feasibility study, choose a **Quick study** (describe your idea once and get suggested values for the gaps) or the **Guided wizard** (nine short steps). Both show a summary with suggested values marked, and wait for your approval before any calculation. After the results, you can save the study as a JSON file and open it in Planova with **Load JSON** for editing, charts and a PDF report. Try “Quick Planova study for my café” or “دراسة سريعة في Planova لمقهى”.

To price a product or service, Costova offers the same choice: a **Quick study** or a **Guided wizard** (seven short steps), one summary to approve, and a JSON file that Costova opens with **Import**. Try “Quick Costova study for a latte” or “دراسة تسعير سريعة في Costova لكوب لاتيه”.

To estimate what an existing business is worth, ValuEngine offers a **Quick study** or a **Guided wizard** (eight short steps). You give the past figures, suggested assumptions are marked, and nothing is calculated before you approve the summary. Open the saved JSON file in ValuEngine with **Load JSON**. Try “Quick ValuEngine valuation of my bakery” or “تقييم سريع لشركتي في ValuEngine”.

To compare ways to fund a business, Finova offers a **Quick study** or a **Guided wizard** (eight short steps). You give the business figures, suggested loan terms are marked, and nothing is calculated before you approve the summary. Open the saved JSON file in Finova with **Load JSON**. Try “Quick Finova study for a second branch” or “دراسة تمويل سريعة في Finova لافتتاح فرع ثانٍ”.

To plan who owns your company, Caply offers a **Quick study** or a **Guided wizard** (seven short steps). It covers the cap table, option pool, vesting, hiring and one priced round. Suggested values are marked, and nothing is calculated before you approve the summary. SAFE and convertible-note conversion is not supported. Open the saved JSON file in Caply with **Load JSON**. Try “Quick Caply study for a 1 million raise” or “دراسة ملكية سريعة في Caply قبل جولة التمويل”.

To check a personal or family wealth plan, Portova offers a **Quick plan** or a **Guided wizard** (seven short steps). It covers monthly money, emergency cash, goals, concentration and one proposed investment. Suggested values are marked, and nothing is calculated before you approve the summary. It uses no growth, inflation or live prices, and it does not recommend investments. Open the saved JSON file in Portova with **Import backup**. Try “Quick Portova plan for my family” or “خطة سريعة لعائلتي في Portova”.

To find and compare business ideas, OppNext offers a **Quick study** or a **Guided wizard** (eight short steps). It covers business models to investigate, connected businesses, your own ratings and the tests to run next. Suggested values are marked, and nothing is scored before you approve the summary. It holds no local demand or cost data and does not rank local markets. Open the saved JSON file in OppNext with **Import JSON**. Try “Quick OppNext study for coffee and repairs in Amman” or “دراسة سريعة في OppNext لأفكار مشاريع”.

For a request to prepare a business plan document, the assistant drafts an editable document using the host’s available Docs/artifact capability, with an honest file/in-chat fallback if unavailable. Missing information remains marked for confirmation. It asks follow-up questions after a useful draft rather than forcing an interview. The assistant also helps prepare inputs and guides you to the verified website workflow. With the included Innoverta connector, Claude calculates OppNext, Costova, Planova, Finova, ValuEngine, Caply and Portova studies in chat after you approve the inputs; you can also enter data and run calculations on the website. You can share selected results for explanation. Navigation evidence dates from November 3, 2026; ask about a changed screen instead of assuming a missing menu exists.

## Save JSON and resume

Ask “Save our progress as JSON” to download a `.innoverta-session.json` file, then attach it to a later conversation to continue. Ask “Prepare a Planova JSON draft” for a separate `.planova.json` file based on agreed inputs and a native backup or acknowledged blank template. Unknown information stays explicit; file-format checks are not financial calculations.

For Planova: download the native draft, back up your current study, use **Load JSON**, review inputs/defaults, then **Refresh results**. Use **Save JSON** in Planova after later edits. A conversation progress file cannot be imported into Planova, and native files for other tools are not prepared here. The Innoverta connector prepares native files for Costova, ValuEngine, Finova, Caply, Portova and OppNext.

## Data and execution

This plugin contains Markdown guidance, JSON schemas/templates, a logo and one remote MCP connector: **Innoverta** at `https://mcp.innoverta.com/mcp` (no sign-in, declared in `.mcp.json`). It has no scripts or local executable code. The connector's tools only calculate or prepare files; they read nothing from your device or browser. When you approve a summary, Claude sends only those inputs to Innoverta's calculation service, hosted on Cloudflare, which does not store or log them, and returns the result. Nothing is sent before you approve. Leave out personal details such as names. Privacy policy: [innoverta.com/support/#privacy](https://innoverta.com/support/#privacy). Setup help: [innoverta.com/connect](https://innoverta.com/connect/). It does not retrieve studies from browser storage or operate the financial models inside Claude. Claude handles information you choose to share under your Claude account's terms and settings. Visiting the external websites has their own privacy behavior; browser-side business processing does not mean network-free operation. Public Innoverta tools require no account or payment; Claude plugin access depends on your Claude plan and organization settings.

Explanation, user assumptions, teaching examples and attributed application results must remain distinct. Estimates do not guarantee funding, business success, legal compliance or an achievable sale price.

## Install

In Claude Code, run:

```
/plugin marketplace add Innoverta/innoverta-skills
/plugin install innoverta-guidance@innoverta-skills
```

On Claude Code 2.1.275 or later you can do both in one step:

```
/plugin install innoverta-guidance --marketplace Innoverta/innoverta-skills
```

Start a new session and try `/innoverta-guidance:innoverta-advisor`, or just ask a business question. For the Claude app (claude.ai, desktop, mobile), download the ready-made skill zips from the [latest release](https://github.com/Innoverta/innoverta-skills/releases/latest) and upload them in **Settings → Capabilities → Skills**. Full instructions: [github.com/Innoverta/innoverta-skills](https://github.com/Innoverta/innoverta-skills).

Version 0.10.1. Use is governed by the bundled [LICENSE](LICENSE). Contact: [contact@innoverta.com](mailto:contact@innoverta.com).
