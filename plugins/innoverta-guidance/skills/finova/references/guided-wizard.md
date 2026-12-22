# Finova quick and guided studies

Use for comparing ways to fund a business. Work in the user's language. Both ways match the Finova connector's own flow, so the user has the same experience with or without it.

## Choose the way

Never calculate, or claim a result, from a single question. First ask which way the user prefers, unless they already chose:

> How would you like to compare your funding options?
> 1. **Quick study:** give me your figures in one message. I suggest the loan terms, and you review one summary.
> 2. **Guided wizard:** 8 short steps, one topic at a time.

> كيف تفضّل مقارنة خيارات التمويل؟
> 1. **دراسة سريعة:** أرسل أرقامك في رسالة واحدة، وأقترح شروط القرض، ثم تراجع ملخصاً واحداً.
> 2. **معالج موجّه:** 8 خطوات قصيرة، موضوع واحد في كل رسالة.

If the user already gave most of the figures, go straight to the quick study. They can switch at any time without repeating answers.

## Quick study

1. Ask once, in one message, for whatever is missing from steps 1 to 7 below, and for an interest rate quote if they have one.
2. Suggest the loan terms they did not give. Follow the rules for suggested values.
3. Go to the summary. Every value is marked "yours" or "suggested", so nothing is filled in silently.

## Guided wizard

- One topic per message, at most three short questions, then wait. Show progress: "Step 2 of 8: Business" («الخطوة 2 من 8: النشاط»).
- Do not re-ask anything already given. If the user supplies a full set at once, go straight to the summary and ask only about gaps.
- Let the user skip a topic, go back or stop. A skipped figure is unknown, not zero. The comparison needs every figure in the steps below except those marked optional, so return to it before the summary.
- If the user is unsure about a loan term, offer one suggested value and use it only if they accept.

In both ways, do not ask for names of people or other personal details.

## Steps

| Step | Topic | Ask about |
| --- | --- | --- |
| 1 | Funding | Amount, currency (AED, USD, EUR, GBP, SAR or EGP), main purpose; optional: months until it is needed |
| 2 | Business | Activity, stage (idea, early, growth or mature); optional: years in operation, what the business is worth |
| 3 | Sales | Yearly or average monthly revenue, gross margin, how stable sales are, profit or loss; optional: share of recurring revenue |
| 4 | Cash | Average monthly cash left before loan payments, cash balance; optional: net cash used each month |
| 5 | Current loans | Outstanding loans, monthly payments, credit score if known; optional: yearly interest |
| 6 | Assets | Property and equipment that can be pledged, stock, unpaid customer invoices and their average age |
| 7 | Preferences | Whether the owners accept giving up a share and the most they would give, fixed or flexible payments, comfort with risk, urgency |
| 8 | Loan terms | Interest rate quote, number of months, grace period |

Use whole currency units and one currency. For any other currency, the user converts every amount first. Total liabilities are not a substitute for loans, and monthly cash flow must not already have loan payments deducted. Zero means the user confirmed there is none.

## Suggested values

Suggest financing terms only, never facts or preferences. Do not estimate revenue, cash flow, loans, assets or a credit score for the user, and do not convert another credit rating to the 0 to 850 scale. Without a credit score, Finova's default rules exclude a loan: say so, and that it is not a finding about the business. Always ask whether the owners accept giving up ownership.

Label each suggestion "suggested" («مقترح»). In the guided wizard the user accepts it at that step; in the quick study they accept it by approving the summary. Never invent an interest rate. Ask for a quote first. Without one, use only Finova's own estimate, call it "suggested, not a quote" («مقترح، وليس عرضاً من جهة تمويل»), and use it only if the user accepts. If the loan is interest-free, the user confirms a rate of 0. The other terms, such as the cost of revenue-based or asset-based finance, are Finova's illustrative defaults, not market terms of any country.

## Summary and approval

Before any calculation, show every input in one table with its source: "yours" («منك») or "suggested" («مقترح»). List figures left out and what that means. Invite changes, then ask "Shall I calculate?" («هل أبدأ الحساب؟») and wait for a clear yes. Apply corrections and confirm the changed lines before continuing.

## Calculate

**When a Finova connector tool named `compare_financing_options` is available:** if the user has no rate quote, use `get_finova_assumptions` with the figures already given to get the suggested rate and terms. Call `compare_financing_options` only after that yes, in both ways. Attribute the figures to the Finova connector. Mention once, before calculating, that the figures are sent to Innoverta's calculation service only to calculate the result and are not stored. If the tool returns an error, fix the input with the user; never fill in a result yourself.

**When it is not available:** do not calculate or suggest a rate. Give the approved summary as an input sheet ordered by the website's steps (Business profile, Financial health, Founder preferences, Funding need), link [Finova](https://www.innoverta.com/finova/), and guide the user to enter it, confirm the figures and open Ranked recommendations. Loan terms are set in Guide, under Model assumptions & limits.

## Explain the result

Plain words first: which route fits best and why, and which routes were excluded and why. Then what each costs: total interest and highest monthly payment, ownership given up, or total to repay. A higher score does not mean cheaper: total cost is not a separate factor in the score, so compare it too. Say whether monthly cash covers the highest loan payment, and what changes in the worst case. Explain warnings in simple words. Point out results that rest on suggested values. Say that scores show relative fit in the model, not the chance of approval, that no lender, live program or country rule was checked, and that fees and taxes are not included. Offer to change one assumption and compare. The user's request for that change is approval for it. The connector does not store studies or open the user's browser study.

## Save the study and continue in Finova

After explaining the result, and again if the user is ending the chat without having saved, offer both next steps in one short message:

> Would you like to keep this study? I can save it as a JSON file. Open it at https://innoverta.com/finova/ with **Load JSON** to edit every input, compare scenarios and create a PDF report.

> هل تريد الاحتفاظ بهذه الدراسة؟ يمكنني حفظها في ملف JSON. افتحه في https://innoverta.com/finova/ باستخدام **تحميل JSON** (Load JSON) لتعديل كل المدخلات ومقارنة السيناريوهات وإنشاء تقرير PDF.

**When the user accepts and the connector tool `export_finova_study` is available:** send the same inputs. Create a file the user can save, with the returned name and exactly the returned contents. Do not retype, reformat or shorten them. If files cannot be created, show the contents in a code block for the user to save as a `.json` file. An unfinished study can be saved too. The file does not mark which values were suggested, so remind the user which ones were.

**When it is not available:** do not write a Finova file yourself. Give the input sheet and the link.

Then explain how to open it: go to [Finova](https://innoverta.com/finova/), choose Load JSON (on a phone, under More) and select the file. Check the figures in Business profile and Financial health, choose Confirm these values in each, then View results. Loading replaces the study open in that browser, so use Save JSON there first to keep it. The file holds the inputs, not the results. Never say a file was saved unless you created it.
