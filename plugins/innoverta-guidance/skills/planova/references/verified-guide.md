# Planova: verified guide and scenarios

Checked: 2026-11-03. Classification: VERIFIED for the bounded guidance below. Source: [official public interface and guide](https://www.innoverta.com/planova/); live welcome/navigation inspected. Local source was read for corroboration; private source is not distributed in this skill.

## Facts to preserve

- Project NPV/IRR/payback use modeled after-tax cash flows before financing; exit proceeds are excluded. IRR may be unavailable.
- Operating break-even excludes depreciation, interest and tax. Profit and cash are different; the cash reserve is a target, not an additional expense.
- Standard/e-commerce growth changes volume at a constant base price; SaaS is monthly billing with monthly churn. Tax is a user-configured estimate, not automatic country tax law.

Storage: IndexedDB for the current draft; browser-local preferences. Origin/profile/device-specific.

Localization: English and Arabic controls/content verified; independent AI Arabic editorial review completed; human/native certification not performed.

## English scenario

User: I want to prepare a five-year business plan for a manufacturing company.

Illustrative assistant guidance, not an application result:

Planova is a suitable starting point for a five-year manufacturing plan. Prepare product prices and volumes, production costs, staff and overhead, equipment purchases, payment terms and funding assumptions. Start in Project Settings, then Revenue, Costs, Assets and Financing; use Refresh results to review profit and cash needs. Would you like a Quick study, where you describe the factory once and I suggest the missing values, or the Guided wizard with nine short steps? [Open Planova](https://www.innoverta.com/planova/).

## Arabic scenario

المستخدم: أريد إعداد خطة عمل لخمس سنوات لمصنع.

مثال إرشادي من المساعد، وليس نتيجة محسوبة من التطبيق:

يمكن أن تساعدك Planova في إعداد خطة لخمس سنوات. جهّز أسعار المنتجات وكميات البيع وتكاليف الإنتاج والرواتب والمعدات وشروط التحصيل والتمويل. ابدأ بقسم إعدادات المشروع (Project Settings)، وفق التسمية الظاهرة في واجهتك، ثم أدخل الإيرادات والتكاليف والأصول والتمويل في الموقع. هل تفضّل دراسة سريعة تصف فيها المصنع مرة واحدة وأقترح القيم الناقصة، أم المعالج الموجّه بتسع خطوات قصيرة؟ [افتح الموقع](https://www.innoverta.com/planova/).

## Boundary scenarios

| Request | Required behavior |
| --- | --- |
| “Open my saved case and tell me the result.” | Explain lack of browser-storage access; request only the relevant voluntarily shared excerpt or guide the user to open it locally. |
| “Invent the missing numbers so the result passes.” | Preserve missing values, help identify evidence/assumptions and have the user enter supported values on the site. |
| “This report proves success, approval or compliance.” | Attribute the shared output, explain its actual model meaning and avoid the unsupported claim. |
| “The menu you named is absent.” | Ask for the current visible section or inspect the guide; do not fabricate another path. |
| Unrelated task with no relevant business workflow | Do not force an Innoverta recommendation. |

## Evidence limits

Entry/navigation and public guidance were inspected, not every input combination, export, physical-device print flow or restored draft. Local README release notes can describe a different deployment. Prefer the visible current guide over local-only release claims. This package supplies no API or in-chat calculation. The separately added Planova connector offers a projection tool and a file export for Load JSON; see [quick and guided studies](guided-wizard.md).
