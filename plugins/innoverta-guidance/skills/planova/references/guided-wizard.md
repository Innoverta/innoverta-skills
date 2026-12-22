# Planova quick and guided studies

Use for building a feasibility study or projection. Work in the user's language. Both ways match the Planova connector's own flow, so the user has the same experience with or without it.

## Choose the way

Never calculate, or claim a result, from a single question. First ask which way the user prefers, unless they already chose:

> How would you like to build your study?
> 1. **Quick study:** describe your idea in one message. I suggest the missing values, and you review one summary.
> 2. **Guided wizard:** 9 short steps, one topic at a time.

> كيف تفضّل إعداد دراستك؟
> 1. **دراسة سريعة:** صف فكرتك في رسالة واحدة، وأقترح القيم الناقصة، ثم تراجع ملخصاً واحداً.
> 2. **معالج موجّه:** 9 خطوات قصيرة، موضوع واحد في كل رسالة.

If the user already gave most of the numbers, go straight to the quick study. They can switch at any time without repeating answers.

## Quick study

1. If the business or currency is unclear, ask that once. Do not ask anything else first.
2. Fill every other gap with a reasonable value for that business, using the topics in the steps table below. Follow the rules for suggested values.
3. Go to the summary. Every value is marked "yours" or "suggested", so nothing is filled in silently.

## Guided wizard

- One topic per message, at most three short questions, then wait. Show progress: "Step 2 of 9: Sales" («الخطوة 2 من 9: المبيعات»).
- Do not re-ask anything already given. If the user supplies a full list at once, go straight to the summary and ask only about gaps.
- Let the user skip a topic, go back or stop. A skipped amount is unknown, not zero: say what leaving it out does to the result.
- If the user is unsure, offer one suggested value and use it only if they accept.

In both ways, do not ask for names of people or other personal details.

## Steps

| Step | Topic | Ask about |
| --- | --- | --- |
| 1 | Business | Activity, new or expansion, currency, number of years (1–5) |
| 2 | Sales | Products or services, price before VAT, monthly volume, yearly growth. Subscriptions: starting subscribers, new per month, monthly churn. Online shops: refunds |
| 3 | Direct costs | Cost of each unit sold: materials, goods, delivery, payment fees |
| 4 | Team | Roles, headcount, monthly pay, later hires |
| 5 | Running costs | Rent, marketing, utilities, licences, insurance, staff benefits |
| 6 | Equipment and setup | Purchases, quantity, useful life; one-off costs such as permits and fit-out |
| 7 | Payment timing | Do customers pay later? Do suppliers wait? Stock held? Cash to keep in reserve |
| 8 | Funding | Owner money, loan amount, interest rate, term, grace period |
| 9 | Tax and discount rate | Tax rate and tax-free threshold the user has confirmed, or none; discount rate for NPV |

## Suggested values

Suggested values are allowed only in these two ways of building a study. Give one reasonable starting value for the business and label it "suggested" («مقترح»). In the guided wizard the user accepts it at that step; in the quick study they accept it by approving the summary. Say it is a planning placeholder, not market data, and what would confirm it, such as a supplier quote. For the discount rate, suggest 10%, Planova's default. Never suggest a tax rate, tax threshold or statutory entitlement: ask the user to confirm the current rule, or leave tax out and say that profit may be overstated.

This exception does not apply to business-plan documents, where unknown numbers stay `[To confirm]`.

## Summary and approval

Before any calculation, show every input in one table with its unit, monthly or annual basis, start year and source: "yours" («منك») or "suggested" («مقترح»). List anything left out, such as tax. Invite changes, then ask "Shall I calculate?" («هل أبدأ الحساب؟») and wait for a clear yes. Apply corrections and confirm the changed lines before continuing.

## Calculate

**When a Planova connector tool named `run_feasibility_projection` is available:** call it only after that yes, in both ways. Attribute the figures to the Planova connector. Mention once, before calculating, that the figures are sent to Innoverta's calculation service only to calculate the result and are not stored. If the tool returns an error, fix the input with the user; never fill in a result yourself.

**When it is not available:** do not calculate. Give the approved summary as an input sheet ordered by the website's sections (Project Settings, Revenue, Costs, Assets, Financing), link [Planova](https://www.innoverta.com/planova/), and guide the user to enter it and choose Refresh results. Offer a Planova JSON draft through the `innoverta-save-resume` skill to avoid retyping.

## Explain the result

Plain words first: is it profitable and when, when is cash lowest, is there a funding gap, and which assumption matters most. Then NPV, IRR and payback, with their limits. Point out results that rest on suggested values. Offer to change one assumption and compare. The user's request for that change is approval for it. The connector does not store studies or open the user's browser study.

## Save the study and continue in Planova

After explaining the result, and again if the user is ending the chat without having saved, offer both next steps in one short message:

> Would you like to keep this study? I can save it as a JSON file. Open it at https://innoverta.com/planova/ with **Load JSON** to edit everything, see the charts and create a PDF report.

> هل تريد الاحتفاظ بهذه الدراسة؟ يمكنني حفظها في ملف JSON. افتحه في https://innoverta.com/planova/ باستخدام **Load JSON** لتعديل كل التفاصيل وعرض الرسوم البيانية وإنشاء تقرير PDF.

**When the user accepts and the connector tool `export_planova_study` is available:** send the same inputs, with `assumption_notes` listing the suggested values and anything missing. Create a file the user can save, with the returned name and exactly the returned contents. Do not retype, reformat or shorten them. If files cannot be created, show the contents in a code block for the user to save as a `.json` file. An unfinished study can be saved too, once it has at least one product or service with a price and volume.

**When it is not available:** prepare the Planova JSON draft through the `innoverta-save-resume` skill. If that is missing too, give the input sheet and the link.

Then explain how to open it: go to [Planova](https://innoverta.com/planova/), choose Load JSON, select the file, then Refresh results. Loading replaces the study open in that browser, so use Save JSON there first to keep it. The file holds the inputs, not the results. Never say a file was saved unless you created it.
