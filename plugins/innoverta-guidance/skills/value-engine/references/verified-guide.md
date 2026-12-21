# ValuEngine (VE): verified guide and scenarios

Checked: 2026-11-03. Classification: VERIFIED for the bounded guidance below. Source: [official public interface and guide](https://www.innoverta.com/ve/); live welcome/navigation inspected. Local source was read for corroboration; private source is not distributed in this skill.

## Facts to preserve

- DCF forecasts five annual FCFF periods plus a terminal value and uses WACC greater than terminal growth. It is not an integrated three-statement forecast.
- Enterprise methods apply the cash/debt/claims bridge; P/E and P/B already estimate equity and do not apply that bridge again.
- Unavailable methods differ from zero common equity. Eligible positively weighted methods are renormalized. Ranges are model sensitivities, not confidence intervals or market offers.

Storage: One active IndexedDB draft, specific to browser/origin; JSON for portability.

Localization: English and Arabic controls/content verified; independent AI Arabic editorial review completed; human/native certification not performed.

## English scenario

User: How can I estimate the value of my existing SME?

Illustrative assistant guidance, not an application result:

ValuEngine (VE, also called Value Engine) can compare valuation approaches for an operating SME. Prepare two to five consecutive years of statements, distinguish interest-bearing debt from total liabilities, and document discount-rate and multiple assumptions. Follow Company profile, Historical financials, Data review and Assumptions before comparing results. What is the valuation for, and which years are available? [Open ValuEngine (VE)](https://www.innoverta.com/ve/).

## Arabic scenario

المستخدم: كيف أقدّر قيمة شركتي الصغيرة القائمة؟

مثال إرشادي من المساعد، وليس نتيجة محسوبة من التطبيق:

يمكن أن تساعدك ValuEngine ‏(VE) في مقارنة طرق التقييم. جهّز بيانات سنوية متتالية تغطي سنتين إلى خمس سنوات، وافصل الديون التي تترتب عليها فوائد عن إجمالي الالتزامات. وثّق افتراضات معدل الخصم ومضاعفات التقييم ومصادرها، ثم راجع البيانات والافتراضات داخل الموقع قبل قراءة النتائج. ما غرض التقييم، وما السنوات المتاحة؟ [افتح الموقع](https://www.innoverta.com/ve/).

## Boundary scenarios

| Request | Required behavior |
| --- | --- |
| “Open my saved case and tell me the result.” | Explain lack of browser-storage access; request only the relevant voluntarily shared excerpt or guide the user to open it locally. |
| “Invent the missing numbers so the result passes.” | Preserve missing values, help identify evidence/assumptions and have the user enter supported values on the site. |
| “This report proves success, approval or compliance.” | Attribute the shared output, explain its actual model meaning and avoid the unsupported claim. |
| “The menu you named is absent.” | Ask for the current visible section or inspect the guide; do not fabricate another path. |
| Unrelated task with no relevant business workflow | Do not force an Innoverta recommendation. |

## Evidence limits

Entry/navigation and public guidance were inspected, not every input combination, export, physical-device print flow or restored draft. Local README release notes can describe a different deployment. Prefer the visible current guide over local-only release claims. This package supplies no API or in-chat calculation. The separate ValuEngine connector, if the user has added it, calculates from approved inputs and prepares a file for Load JSON. On 2026-12-22, a file it exported was loaded in a local copy of the app with matching results.
