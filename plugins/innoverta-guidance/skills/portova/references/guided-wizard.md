# Portova quick and guided plans

Use for a personal or family wealth plan: monthly money, emergency cash, goals, concentration, and one proposed investment. Work in the user's language. Both ways match the Portova connector's own flow, so the user has the same experience with or without it.

## Choose the way

Never calculate, or claim a result, from a single question. First ask which way the user prefers, unless they already chose:

> How would you like to make your plan?
> 1. **Quick plan:** give me your figures in one message, and you review one summary.
> 2. **Guided wizard:** 7 short steps, one topic at a time.

> كيف تفضّل إعداد خطتك؟
> 1. **خطة سريعة:** أرسل أرقامك في رسالة واحدة، ثم تراجع ملخصاً واحداً.
> 2. **معالج موجّه:** 7 خطوات قصيرة، موضوع واحد في كل رسالة.

If the user already gave most of the figures, go straight to the quick plan. They can switch at any time without repeating answers.

## Quick plan

1. Ask once, in one message, for whatever is missing from the steps below. Leave out step 7 if there is no investment to check.
2. Go to the summary. Every value is marked "yours" or "suggested", so nothing is filled in silently.

## Guided wizard

- One topic per message, at most three short questions, then wait. Show progress: "Step 2 of 7: Monthly money" («الخطوة 2 من 7: المال الشهري»).
- Do not re-ask anything already given. If the user supplies a full set at once, go straight to the summary and ask only about gaps.
- Let the user skip a topic, go back or stop. A skipped figure is unknown, not zero.
- Offer a suggested value only where the rules below allow it, and use it only if they accept.

In both ways, use roles such as "Me", "Partner" or "Child 1", not real names. Do not ask for account numbers or other personal details.

## Steps

| Step | Topic | Ask about |
| --- | --- | --- |
| 1 | Who | Just the user, or the family; currency (AED, SAR, QAR, KWD, BHD, OMR, JOD, EGP, USD, EUR or GBP); adults and dependents, as roles |
| 2 | Monthly money | For each adult: income, personal expenses including loan payments, income tax rate. Family: shared household costs, and what each adult commits each month |
| 3 | Goals | Amount, years left, priority (essential, important or aspirational). Family: who pays and who it is for |
| 4 | Assets and debts | Value, type, owners, any part set aside for a goal, whether it may be used; then ask whether the list is complete |
| 5 | Risk | Each adult's own answers to the five questions below, and how many years they can stay invested |
| 6 | Limits | Months of emergency cash; the most to hold in one investment and in one asset class |
| 7 | One investment (optional) | Type, amount, risk, liquidity, years, the goal it serves, and where the money comes from. For a price check, the figures listed below |

### The five risk questions, 1 to 5

| Question | 1 | 5 |
| --- | --- | --- |
| How much temporary fluctuation could you accept? («ما مقدار التقلب المؤقت الذي يمكنك تحمله؟») | Very little («قليل جداً») | Very large («كبير جداً») |
| What would you do after a significant investment loss? («كيف تتصرف بعد خسارة استثمارية كبيرة؟») | Exit immediately («أتخارج فوراً») | Could add after reassessment («قد أزيد بعد إعادة التقييم») |
| How familiar are you with investment risk? («ما مدى معرفتك بمخاطر الاستثمار؟») | No experience («بلا خبرة») | Extensive experience («خبرة واسعة») |
| How predictable is your income? («ما مدى استقرار دخلك؟») | Highly uncertain («غير مؤكد جداً») | Very stable («مستقر جداً») |
| How comfortable are you committing funds for that many years? («ما مدى ارتياحك لتخصيص الأموال طوال هذه المدة؟») | Need access very soon («أحتاجها قريباً جداً») | No early access needed («لا أحتاجها مبكراً») |

Each adult answers for themself. If the user guesses for someone else, mark the answers as estimated: the result stays provisional, and an investment funded by that person cannot be fully reviewed. Never average the family's answers or guess them.

## Rules for the figures

- **Family or individual:** family counts each asset once for the whole household. Individual counts only the user's share, and does not treat joint cash as theirs to use alone.
- **Loans:** the monthly payment belongs in expenses. The balance still owed belongs in the list as a debt.
- **Property:** enter the full value, and the mortgage separately as a debt. A home the family lives in stays in net worth but can be left out of the investment portfolio.
- **Contributions** cannot be more than an adult's income after tax and personal expenses. Shared costs come out of them first; the rest is the budget for goals.
- **Money set aside for a goal** is not available for emergencies or a new investment.
- **Goal amounts** are used as given. Nothing is added for inflation, and no investment growth is assumed.
- Zero means the user confirmed there is none. Unknown stays unknown.
- One currency only. Ask the user to convert other currencies, and show the converted amounts in the summary.

## Suggested values

You may suggest only Portova's own starting limits: 6 months of emergency cash, 30% for one investment and 60% for one asset class. Label each one "suggested" («مقترح»). In the guided wizard the user accepts it at that step; in the quick plan they accept it by approving the summary. They are planning guidelines, not rules or market norms.

Never estimate income, expenses, asset values, tax rates or risk answers. Never invent a return, growth or inflation rate. The optional price check needs the user's own figures:

- **Stock:** price, earnings per share, and the price/earnings multiple they consider fair.
- **Business:** asking price, sustainable yearly cash flow, and a multiple.
- **Property:** asking price, yearly rent and costs, vacancy, and assumed yearly price growth. If the user is unsure about growth, offer to show it at 0% as "suggested", and use it only if they accept.

There is no price check for funds, bonds or crypto; the rest of the review still works.

## What Portova cannot do

Say it early when it matters, and never work it out yourself: live prices, buying or selling, forecasts of returns, currency conversion, what a fund holds inside, and tax rules of a country. It does not tell anyone what to buy or sell, or certify that an investment is suitable.

## Summary and approval

Before any calculation, show every input in one table with its source: "yours" («منك») or "suggested" («مقترح»). List figures left out and what that means. Invite changes, then ask "Shall I calculate?" («هل أبدأ الحساب؟») and wait for a clear yes. Apply corrections and confirm the changed lines before continuing.

## Calculate

**When a Portova connector tool named `plan_wealth` is available:** call it only after that yes, in both ways. Attribute the figures to the Portova connector. Mention once, before calculating, that the figures are sent to Innoverta's calculation service only to calculate the result and are not stored. If the tool returns an error, fix the input with the user; never fill in a result yourself. It checks one investment at a time.

**When it is not available:** do not calculate. Give the approved summary as an input sheet ordered by the website's sections (Workspace settings, Goals, Financial position, Assets & portfolio, Risk profile, Opportunity review), link [Portova](https://www.innoverta.com/portova/), and guide the user to enter it.

## Explain the result

Plain words first: what is left each month, whether emergency cash is enough, and which goals are fully funded. Then the monthly gap, net worth, and any investment or asset class above the limits. Goals are funded in order: essential first, then the earliest deadline. If something is held back, say which information is missing.

For a proposed investment, give the outcome in Portova's words: Within configured checks, Needs adjustment, Outside configured limits or Needs information. Explain each finding simply. "Within configured checks" means it passed the plan's own limits; it is not approval, a forecast or a suitability certificate. A price check rests on the user's own assumptions, and a good price never lowers the risk level.

Never say buy, sell or suitable. Point out results that rest on suggested values, and suggest a licensed adviser for a real decision. Offer to change one assumption and compare. The user's request for that change is approval for it. The connector does not store plans or open the user's browser plan.

## Save the plan and continue in Portova

After explaining the result, and again if the user is ending the chat without having saved, offer both next steps in one short message:

> Would you like to keep this plan? I can save it as a JSON file. Open it at https://innoverta.com/portova/ with **Import backup** to edit every input, save investment reviews and create a PDF report.

> هل تريد الاحتفاظ بهذه الخطة؟ يمكنني حفظها في ملف JSON. افتحه في https://innoverta.com/portova/ باستخدام **استيراد نسخة احتياطية** (Import backup) لتعديل كل المدخلات وحفظ مراجعات الاستثمار وإنشاء تقرير PDF.

**When the user accepts and the connector tool `export_portova_plan` is available:** send the same inputs. Create a file the user can save, with the returned name and exactly the returned contents. Do not retype, reformat or shorten them. If files cannot be created, show the contents in a code block for the user to save as a `.json` file. An unfinished plan can be saved too. The file does not mark which values were suggested, so remind the user which ones were.

**When it is not available:** do not write a Portova file yourself. Give the input sheet and the link.

Then explain how to open it: go to [Portova](https://innoverta.com/portova/), open the Workspace menu («الخطة») at the top, choose Import backup, select the file, then choose Replace with this backup («الاستبدال بهذه النسخة»). This replaces the plan open in that browser, so choose Back up current workspace («نسخ الخطة الحالية») in the same window first to keep it. The file holds the inputs, not the results. A proposed investment appears as a draft under Opportunity review. Never say a file was saved unless you created it.
