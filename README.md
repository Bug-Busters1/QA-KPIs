<div align="center">

# 🚀 QA Assistant System & Smart AI-Powered Bug Triage
### نظام مساعد الجودة والفرز الذكي للباقات المدعوم بالذكاء الاصطناعي

[![Academic Year](https://img.shields.io/badge/Academic%20Year-2026%E2%80%932027-blue.svg)](https://github.com/Bug-Busters1)
[![Team](https://img.shields.io/badge/Team-Bug%20Busters1-orange.svg)](https://github.com/Bug-Busters1)
[![Supervisor](https://img.shields.io/badge/Supervisor-Ahmed%20Abd%20Elhafez-green.svg)](https://github.com/Bug-Busters1)
[![Backend Engineer](https://img.shields.io/badge/Backend%20Engineer-Abd%20Elrahman%20Esmat-purple.svg)](https://github.com/Bug-Busters1)

*منصة ذكية متكاملة لإدارة اختبارات البرمجيات، تتبع العيوب، ورفع كفاءة الفرز باستخدام تقنيات الذكاء الاصطناعي.*

</div>

---

## 📌 جدول المحتويات (Table of Contents)
- [عن المشروع](#-عن-المشروع)
- [أعضاء الفريق والمشرف](#-أعضاء-الفريق-والمشرف)
- [مؤشرات الأداء الرئيسية (KPIs)](#-مؤشرات-الأداء-الرئيسية-kpis)
- [استراتيجية واختبارات السيستم (Test Plan)](#-استراتيجية-واختبارات-السيستم-test-plan)
- [هيكل ومستندات المشروع](#-هيكل-ومستندات-المشروع)

---

## 📖 1. عن المشروع (Project Overview)
يُعد نظام **QA Assistant System & Smart AI-Powered Bug Triage** تطبيقاً ذكياً عبر الويب صُمم خصيصاً لمساعدة فرق اختبار البرمجيات في تحسين عمليات الإبلاغ عن الأخطاء وتصنيفها وتحديد أولوياتها. 

يدمج النظام تقنيات التعلم الآلي ومعالجة اللغات الطبيعية (NLP) لتحليل الباجات، واقتراح درجات الخطورة والأولوية، واكتشاف الباجات المكررة، مع إبقاء قرار المراجعة والاعتماد النهائي بيد العنصر البشري.

---

## 👥 2. أعضاء الفريق والمشرف (Team & Supervision)
* **المشرف الأكاديمي:** Ahmed Abd Elhafez
* **فريق العمل (Bug Busters1):**
  1. Ahmed Sherif
  2. Ahmed Omar
  3. Hana Alaa
  4. Abd Elrahman Esmat 
  5. Jana Elshemy


---

## 📊 3. مؤشرات الأداء الرئيسية (KPIs)
تم وضع معايير صارمة وقابلة للقياس لتقييم جودة السيستم وكفاءة نموذج الذكاء الاصطناعي:

### أ) KPIs الخاصة بجودة السيستم (System Quality)
| مؤشر الأداء (KPI) | المعادلة الحسابية | الهدف المستهدف (Target) |
| :--- | :--- | :--- |
| **Test Case Pass Rate** | `(Passed ÷ Total) × 100` | $\ge 90\%$ |
| **Defect Density** | `Total Bugs ÷ Total Modules` | $< 5$ |
| **Defect Removal Efficiency** | `(Bugs Found Before Release ÷ Total) × 100` | $\ge 95\%$ |
| **Test Coverage** | `(Tested Features ÷ Total) × 100` | $100\%$ |
| **MTTD (Mean Time to Detect)** | `Sum of Detection Times ÷ Total Bugs` | $< 2$ يوم |
| **MTTR (Mean Time to Resolve)** | `Sum of Resolution Times ÷ Total Bugs` | $< 5$ أيام |

### ب) KPIs الخاصة بأداء الذكاء الاصطناعي (AI Performance)
| مؤشر الأداء (KPI) | المعادلة الحسابية | الهدف المستهدف (Target) |
| :--- | :--- | :--- |
| **Classification Accuracy** | `(Correct AI Suggestions ÷ Total) × 100` | $\ge 80\%$ |
| **Duplicate Detection Precision** | `(True Duplicates ÷ Total Flagged as Duplicate) × 100` | $\ge 75\%$ |
| **Recommendation Acceptance Rate** | `(Accepted AI Suggestions ÷ Total) × 100` | $\ge 70\%$ |
| **Time Saved in Triage** | `Manual Triage Time - Automated Triage Time` | $\ge 50\%$ توفير بالوقت |

---

## 📋 4. استراتيجية واختبارات السيستم (Test Plan)
يشمل نطاق الاختبار الخاص بالـ QA ما يلي:
* **اختبارات الوظائف والمستخدمين (Authentication & Roles):** التحقق من صلاحيات الأدوار (QA, Team Leader, Developer, PM).
* **إدارة الباجات (Bug Management):** رصد وإنشاء وتتبع ومراقبة العيوب.
* **اختبارات الذكاء الاصطناعي (AI Validation):** اختبار دقة الاقتراحات، التنبيه بالمكررات،  والتلخيص الآلي.
* **اختبارات الواجهات والـ APIs:** التأكد من استجابة الـ Backend وقاعدة البيانات بدقة.

---

## 📂 5. هيكل ومستندات المشروع (Repository Structure)
يمكنك الاطلاع على تفاصيل مستندات الجودة والاختبار من خلال الملفات التالية المتاحة في المستودع:
* 📊 **[KPIs Documentation](./README.md)** (هذا المستند الشامل)
* 📋 **[Software Test Plan (STP)](./TEST_PLAN.md)** (خطة واختبارات السيستم التفصيلية)
* 🧾 **[Unified test-case register (TEST_CASES.md)](./TEST_CASES.md)** (سجل موحد لكل حالات الاختبار ونتائجها)
* 🧪 **[Testing deliverables (testing/)](./testing)** (تقارير M3 و M5 و M6 بصيغة Word و PDF)
* 💻 **[qa-ai-bug-triage](https://github.com/Bug-Busters1/qa-ai-bug-triage)** (كود الـ MVP ودليل التشغيل والتشغيل التجريبي)

---
<div align="center">
  <sub>Maintained with 💙 by <b>Bug Busters1</b> QA Team</sub>
</div>
