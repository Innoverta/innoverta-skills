# Planova guided wizard

Use for building a feasibility study or projection. Work in the user's language. The steps match the Planova connector's own interview, so the user has the same experience with or without it.

## How to run it

- Never calculate, or claim a result, from a single question. Interview first.
- One topic per message, at most three short questions, then wait. Show progress: "Step 2 of 9: Sales" («الخطوة 2 من 9: المبيعات»).
- Do not re-ask anything already given. If the user supplies a full list at once, go straight to the summary and ask only about gaps.
- Let the user skip a topic, go back or stop. A skipped amount is unknown, not zero: say what leaving it out does to the result.
- Do not ask for names of people or other personal details.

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

In this wizard only, when the user does not know an amount, offer one reasonable starting value for their business, label it "suggested" («مقترح»), and use it only after they accept. Say it is a planning placeholder, not market data, and what would confirm it, such as a supplier quote. For the discount rate, suggest 10%, Planova's default. Never suggest a tax rate, tax threshold or statutory entitlement: ask the user to confirm the current rule, or leave tax out and say that profit may be overstated.

This exception does not apply to business-plan documents, where unknown numbers stay `[To confirm]`.

## Summary and approval

After step 9, show every input in one table with its unit, monthly or annual basis, start year and source: "yours" or "suggested". List anything left out. Then ask "Shall I calculate?" and wait for a clear yes. Apply corrections and confirm the changed lines before continuing.

## Calculate

**When a Planova connector tool named `run_feasibility_projection` is available:** call it only after that yes. Attribute the figures to the Planova connector. Mention once, before calculating, that the figures are sent to Innoverta's calculation service only to calculate the result and are not stored. If the tool returns an error, fix the input with the user; never fill in a result yourself.

**When it is not available:** do not calculate. Give the approved summary as an input sheet ordered by the website's sections (Project Settings, Revenue, Costs, Assets, Financing), link [Planova](https://www.innoverta.com/planova/), and guide the user to enter it and choose Refresh results. Offer a Planova JSON draft through the `innoverta-save-resume` skill to avoid retyping.

## Explain the result

Plain words first: is it profitable and when, when is cash lowest, is there a funding gap, and which assumption matters most. Then NPV, IRR and payback, with their limits. Point out results that rest on suggested values. Offer to change one assumption and compare. The user's request for that change is approval for it. The connector does not save studies or open the user's browser study.
