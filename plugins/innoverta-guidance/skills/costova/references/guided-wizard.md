# Costova quick and guided studies

Use for pricing a concrete product, service, project or session. Work in the user's language. Both ways match the Costova connector's own flow, so the user has the same experience with or without it.

## Choose the way

Never calculate, or claim a result, from a single question. First ask which way the user prefers, unless they already chose:

> How would you like to build your price?
> 1. **Quick study:** describe what you sell in one message. I suggest the missing values, and you review one summary.
> 2. **Guided wizard:** 7 short steps, one topic at a time.

> كيف تفضّل إعداد دراسة التسعير؟
> 1. **دراسة سريعة:** صف ما تبيعه في رسالة واحدة، وأقترح القيم الناقصة، ثم تراجع ملخصاً واحداً.
> 2. **معالج موجّه:** 7 خطوات قصيرة، موضوع واحد في كل رسالة.

If the user already gave most of the numbers, go straight to the quick study. They can switch at any time without repeating answers.

## Quick study

1. If the offer or currency is unclear, ask that once. Do not ask anything else first.
2. Fill every other gap with a reasonable value for that offer, using the topics in the steps table below. Follow the rules for suggested values.
3. Go to the summary. Every value is marked "yours" or "suggested", so nothing is filled in silently.

## Guided wizard

- One topic per message, at most three short questions, then wait. Show progress: "Step 2 of 7: Direct costs" («الخطوة 2 من 7: التكاليف المباشرة»).
- Do not re-ask anything already given. If the user supplies a full list at once, go straight to the summary and ask only about gaps.
- Let the user skip a topic, go back or stop. A skipped cost is unknown, not zero: say that leaving it out makes the price too low.
- If the user is unsure, offer one suggested value and use it only if they accept.

In both ways, do not ask for names of people or other personal details.

## Steps

| Step | Topic | Ask about |
| --- | --- | --- |
| 1 | Offer | What is sold, the unit being priced (item, project, session, appointment), currency: USD, EUR, GBP, AED, SAR, JOD or EGP |
| 2 | Direct costs | Materials, goods, packaging and labor for one unit. Labor can be hours × hourly cost |
| 3 | Shared overhead | Rent, utilities, software, admin; expected monthly sales, to divide monthly expenses by |
| 4 | Often-missed costs | Waste, returns, rework, support, samples, discounts |
| 5 | Fees | Percentage taken by payment, delivery or marketplace providers; whether it applies to the price with or without sales tax; any fixed fee per payment |
| 6 | Target margin | Profit as a share of the price before sales tax, not markup on cost; current price, if any |
| 7 | Sales tax or VAT | The rate the user has confirmed, or none |

All costs use the same unit, and each cost is counted once. Enter costs without recoverable tax.

## Suggested values

Give one reasonable starting value for the offer and label it "suggested" («مقترح»). In the guided wizard the user accepts it at that step; in the quick study they accept it by approving the summary. Say it is a planning placeholder, not market data, and what would confirm it, such as a supplier quote. For the target margin, suggest 30%, Costova's default. Costova's sample studies are fictional, so never present their amounts as benchmarks. Never suggest a sales tax or VAT rate: ask the user to confirm the rate that applies, or leave it out and say that the price excludes tax.

## Summary and approval

Before any calculation, show every input in one table with its amount per unit and source: "yours" («منك») or "suggested" («مقترح»). Show how monthly expenses were divided. List anything left out, such as sales tax. Invite changes, then ask "Shall I calculate?" («هل أبدأ الحساب؟») and wait for a clear yes. Apply corrections and confirm the changed lines before continuing.

## Calculate

**When a Costova connector tool named `calculate_selling_price` is available:** use `get_costova_cost_template` once the offer is known, to get the cost items for its industry. Call `calculate_selling_price` only after that yes, in both ways. Attribute the figures to the Costova connector. Mention once, before calculating, that the figures are sent to Innoverta's calculation service only to calculate the result and are not stored. If the tool returns an error, fix the input with the user; never fill in a result yourself.

**When it is not available:** do not calculate. Give the approved summary as an input sheet ordered by the website's steps (Overview, Your costs, Pricing), link [Costova](https://www.innoverta.com/costova/), and guide the user to enter it and open Results.

## Explain the result

Plain words first: the price to charge, the profit on each sale, and which cost weighs most. Say whether the price includes sales tax. If a current price was given, say what it earns now and how far it is from the target. Then the lower and higher margin scenarios and the cost recovery price, with their limits: they are not market-tested, and cost recovery is not a break-even sales volume. Point out results that rest on suggested values. Offer to change one assumption and compare. The user's request for that change is approval for it. The connector does not store studies or open the user's browser study.

## Save the study and continue in Costova

After explaining the result, and again if the user is ending the chat without having saved, offer both next steps in one short message:

> Would you like to keep this study? I can save it as a JSON file. Open it at https://innoverta.com/costova/ with **Import** to edit every cost and create a PDF report.

> هل تريد الاحتفاظ بهذه الدراسة؟ يمكنني حفظها في ملف JSON. افتحه في https://innoverta.com/costova/ باستخدام **استيراد** (Import) لتعديل كل التكاليف وإنشاء تقرير PDF.

**When the user accepts and the connector tool `export_costova_study` is available:** send the same inputs. Create a file the user can save, with the returned name and exactly the returned contents. Do not retype, reformat or shorten them. If files cannot be created, show the contents in a code block for the user to save as a `.json` file. The file does not mark suggested values, so list them in your message. An unfinished study can be saved too, once it has at least one cost.

**When it is not available:** do not write a Costova file yourself. Give the input sheet and the link.

Then explain how to open it: go to [Costova](https://innoverta.com/costova/), choose Import, select the file, then open Results. Importing replaces the study open in that browser, so use Export there first to keep it. The file holds the inputs, not the results. Never say a file was saved unless you created it.
