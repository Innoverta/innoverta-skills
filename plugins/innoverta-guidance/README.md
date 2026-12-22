# Innoverta Guidance for Claude

![Innoverta](.claude-plugin/icon.png)

Plan a business with Innoverta's seven tools inside Claude, in English or Arabic. Claude helps you choose a tool, collects your figures, and, after you approve a summary, sends them to Innoverta's calculation service to calculate your study. It then creates a study file you can download and open in the matching Innoverta web tool. Start with **Innoverta Advisor**, or ask directly about planning, opportunities, financing, valuation, ownership, capability, personal wealth or pricing. The plugin contains eight tool skills, two framework skills, the Advisor and a JSON save/resume skill (twelve skills in total).

## What this plugin does

- **Asks and suggests:** asks for your figures in a quick study or a step-by-step wizard, and marks any value it suggests.
- **Sends:** after you approve a summary, sends those figures to Innoverta's calculation service at mcp.innoverta.com, run by Innoverta on Cloudflare. That covers OppNext, Costova, Planova, Finova, ValuEngine, Caply and Portova. Nothing is sent before you approve. Innoverta does not store or log what it receives. Some lookups, such as business models, cost templates and starting assumptions, are fetched from the same service without your figures.
- **Calculates:** prices, projections, financing comparisons, valuations, ownership, wealth-plan checks and opportunity scores.
- **Creates files** for you to download: a study file for each tool, a progress file to resume later, a Planova draft, and business-plan documents.
- **Reads** files you attach, such as a saved progress file or a tool backup.
- **Does not** change or delete anything outside your conversation, spend money, place trades, create accounts, read your browser's saved studies, or run code on your computer. AssetFirst and the two frameworks send nothing.

Tools: Planova, OppNext, Finova, ValuEngine (Value Engine), Caply, AssetFirst, Portova and Costova. Frameworks: The Asset-First Entrepreneur and The Market-First Graduate. Official website: [Innoverta](https://www.innoverta.com/).

## Use it

Ask a business question in your own words, and Claude picks the relevant skill. You can also choose a skill by name, such as Innoverta Advisor or Planova. For example:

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

For a request to prepare a business plan document, the assistant drafts an editable document using the host’s available Docs/artifact capability, with an honest file/in-chat fallback if unavailable. Missing information remains marked for confirmation. It asks follow-up questions after a useful draft rather than forcing an interview. Claude also helps prepare inputs and can guide you through the same steps on the website. With the included Innoverta connector, Claude calculates OppNext, Costova, Planova, Finova, ValuEngine, Caply and Portova studies in chat after you approve the inputs; you can also enter data and run calculations on the website. You can share selected results for explanation. Navigation evidence dates from November 3, 2026; ask about a changed screen instead of assuming a missing menu exists.

## Save JSON and resume

Ask “Save our progress as JSON” to download a `.innoverta-session.json` file, then attach it to a later conversation to continue. Ask “Prepare a Planova JSON draft” for a separate `.planova.json` file based on agreed inputs and a native backup or acknowledged blank template. Unknown information stays explicit; file-format checks are not financial calculations.

For Planova: download the native draft, back up your current study, use **Load JSON**, review inputs/defaults, then **Refresh results**. Use **Save JSON** in Planova after later edits. A conversation progress file cannot be imported into Planova, and native files for other tools are not prepared here. The Innoverta connector prepares native files for Costova, ValuEngine, Finova, Caply, Portova and OppNext.

## Data and execution

This plugin contains Markdown guidance, JSON schemas/templates, a logo and one remote MCP connector: **Innoverta** at `https://mcp.innoverta.com/mcp` (no sign-in). It has no scripts or local executable code. The connector's tools receive the figures Claude sends, calculate, and return results and study files. They read nothing from your device or browser. When you approve a summary, Claude sends only those inputs to Innoverta's calculation service, hosted on Cloudflare, which does not store or log them, and returns the result. Nothing is sent before you approve. Leave out personal details such as names. Privacy policy: [innoverta.com/support/#privacy](https://innoverta.com/support/#privacy). Setup help: [innoverta.com/connect](https://innoverta.com/connect/). It does not retrieve studies from browser storage or operate the financial models inside Claude. Claude handles information you choose to share under your Claude account's terms and settings. Visiting the external websites has their own privacy behavior; browser-side business processing does not mean network-free operation. Public Innoverta tools require no account or payment; Claude plugin access depends on your Claude plan and organization settings.

Explanation, user assumptions, teaching examples and attributed application results must remain distinct. Estimates do not guarantee funding, business success, legal compliance or an achievable sale price.

## Get the plugin

Add it from the Claude directory. Other ways to get it are described on the [Innoverta skills page on GitHub](https://github.com/Innoverta/innoverta-skills).

Version 0.10.4. Use is governed by the bundled [LICENSE](LICENSE). Contact: [contact@innoverta.com](mailto:contact@innoverta.com).
