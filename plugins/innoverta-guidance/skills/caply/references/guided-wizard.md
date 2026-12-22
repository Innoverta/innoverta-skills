# Caply quick and guided studies

Use for planning who owns a company now and after a priced round, an option pool with vesting, and equity for future hires. Work in the user's language. Both ways match the Caply connector's own flow, so the user has the same experience with or without it.

## Choose the way

Never calculate, or claim a result, from a single question. First ask which way the user prefers, unless they already chose:

> How would you like to plan your ownership?
> 1. **Quick study:** give me your figures in one message, and you review one summary.
> 2. **Guided wizard:** 7 short steps, one topic at a time.

> كيف تفضّل التخطيط لملكية شركتك؟
> 1. **دراسة سريعة:** أرسل أرقامك في رسالة واحدة، ثم تراجع ملخصاً واحداً.
> 2. **معالج موجّه:** 7 خطوات قصيرة، موضوع واحد في كل رسالة.

If the user already gave most of the figures, go straight to the quick study. They can switch at any time without repeating answers.

## Quick study

1. Ask once, in one message, for whatever is missing from the steps below. Leave out topics that do not matter for the goal, such as hiring.
2. Go to the summary. Every value is marked "yours" or "suggested", so nothing is filled in silently.

## Guided wizard

- One topic per message, at most three short questions, then wait. Show progress: "Step 2 of 7: Holders" («الخطوة 2 من 7: المساهمون»).
- Do not re-ask anything already given. If the user supplies a full set at once, go straight to the summary and ask only about gaps.
- Let the user skip a topic, go back or stop. A skipped figure is unknown, not zero.
- Offer a suggested value only where the rules below allow it, and use it only if they accept.

In both ways, use roles such as "Founder 1" or "Engineer 1", not people's names, and do not ask for other personal details.

## Steps

| Step | Topic | Ask about |
| --- | --- | --- |
| 1 | Goal | What they want to plan, currency (USD, AED, SAR, EUR, GBP, EGP or INR), study date (default today) |
| 2 | Holders | Issued shares of each holder, type (founder, investor, employee or advisor), common or preferred |
| 3 | Limits | Authorized shares if known; whether any SAFEs, convertible notes or warrants exist |
| 4 | Option pool | Total options reserved, and how many of them are already granted |
| 5 | Grants | Options, start date, cliff, vesting months, strike price; optional: expiry, exercised, cancelled, departure date |
| 6 | Hiring | Future hires, and the percentage for each; whether it applies to today's total or the total after the round |
| 7 | Round | Amount, pre-money valuation, pool top-up (none, before the round or after it) and the unallocated pool wanted |

## Rules for the figures

- **Authorized shares are not ownership.** They are the legal ceiling. If the user gives one share total, ask whether those shares are issued or only authorized. If the authorized count is unknown, leave it out and say that room for new shares was not checked.
- **Fully diluted** = issued shares + outstanding options + unallocated options. The option pool is the outstanding plus the unallocated options. Exercised options have left the pool and are already in the holders' shares.
- **The pool target** is the unallocated part after the round, not the whole pool.
- **Pool top-up:** before the round, existing holders carry the dilution. After the round, the new investor shares it. Always ask which one applies.
- **Post-money valuation:** if the user has only this, subtract the amount raised and show the calculation in the summary.
- Zero means the user confirmed there is none. An unknown strike price stays unknown.

## Suggested values

Never estimate shares, grants, a valuation, the amount raised or a strike price. Do not present hiring percentages as market norms: Caply has no benchmarks. You may suggest only common planning values: vesting over 48 months with a 12-month cliff, and a 10% unallocated pool target. Label each one "suggested" («مقترح»). In the guided wizard the user accepts it at that step; in the quick study they accept it by approving the summary.

## What Caply cannot do

Say it early when it matters, and never work it out yourself:

- **SAFEs, convertible notes and warrants** are not converted. Results leave them out, so current holders will own less than shown once they convert. The user needs the conversion worked out from the signed terms. Shares that were already issued from a conversion can be entered as issued shares.
- **Exit payouts and liquidation preferences** are not calculated. Preferred shares count as ordinary ownership.
- Accelerated vesting, secondary sales, voting control, tax and legal filings are not covered.

## Summary and approval

Before any calculation, show every input in one table with its source: "yours" («منك») or "suggested" («مقترح»). List figures left out and what that means. Invite changes, then ask "Shall I calculate?" («هل أبدأ الحساب؟») and wait for a clear yes. Apply corrections and confirm the changed lines before continuing.

## Calculate

**When a Caply connector tool named `plan_ownership` is available:** call it only after that yes, in both ways. Attribute the figures to the Caply connector. Mention once, before calculating, that the figures are sent to Innoverta's calculation service only to calculate the result and are not stored. If the tool returns an error, fix the input with the user; never fill in a result yourself. It plans one round at a time. For a second round, use the shares and pool from the first result as the new starting point, and show them in a new summary.

**When it is not available:** do not calculate. Give the approved summary as an input sheet ordered by the website's sections (Company & review, Cap table, ESOP & vesting, Hiring budget, Funding & scenarios), link [Caply](https://www.innoverta.com/caply/), and guide the user to enter it.

## Explain the result

Plain words first: who owns what now, and after the round. Then the price per share, the new investor's share, and how much the founders' percentage falls. Dilution means a smaller percentage, not fewer shares. Compare the pool top-up choices if there is a target. Say how many options have vested, and whether the pool covers the hiring plan. Explain warnings in simple words. Point out results that rest on suggested values. Say that values at the round price are illustrative, not cash or a sale price, that ownership is not voting control, and that this is not a legal share register. Offer to change one assumption and compare. The user's request for that change is approval for it. The connector does not store studies or open the user's browser study.

## Save the study and continue in Caply

After explaining the result, and again if the user is ending the chat without having saved, offer both next steps in one short message:

> Would you like to keep this study? I can save it as a JSON file. Open it at https://innoverta.com/caply/ with **Load JSON** to edit every input, compare rounds and create a PDF report.

> هل تريد الاحتفاظ بهذه الدراسة؟ يمكنني حفظها في ملف JSON. افتحه في https://innoverta.com/caply/ باستخدام **تحميل JSON** (Load JSON) لتعديل كل المدخلات ومقارنة الجولات وإنشاء تقرير PDF.

**When the user accepts and the connector tool `export_caply_study` is available:** send the same inputs. Create a file the user can save, with the returned name and exactly the returned contents. Do not retype, reformat or shorten them. If files cannot be created, show the contents in a code block for the user to save as a `.json` file. An unfinished study can be saved too. The file does not mark which values were suggested, so remind the user which ones were.

**When it is not available:** do not write a Caply file yourself. Give the input sheet and the link.

Then explain how to open it: go to [Caply](https://innoverta.com/caply/), choose Load JSON (on a phone, under More), select the file and confirm. Loading replaces the study open in that browser, so use Save JSON there first to keep it. If the authorized share count was unknown, enter it in Company & review: Caply holds back the round results until then. The file holds the inputs, not the results, and does not include SAFEs, notes or warrants. Never say a file was saved unless you created it.
