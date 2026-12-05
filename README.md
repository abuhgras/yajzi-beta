# ياجزي (YAJZI) — لغة برمجة بصياغة عربية أصلية

ياجزي مشروع لغة برمجة مستقلة، صُممت صياغتها الأصلية باللغة العربية. ليست مجرد واجهة عربية لمحرر برمجي، ولا مجرد استبدال كلمات لغة أخرى بمفردات عربية. الهدف هو أن تكون العربية هي لغة كتابة البرنامج نفسها، ضمن قواعد لغوية ومترجم ونواة تنفيذ خاصة بالمشروع.

يقود المشروع مطوّره بصورة مستقلة؛ وليس المقصود بضمير الجمع وجود شركة أو فريق مؤسسي.

> **حالة المشروع:** هذه نسخة تجريبية مبكرة مخصصة للتقييم وجمع الملاحظات التقنية. اللغة وبيئة العمل ما زالتا قيد التطوير، ولا ندّعي اكتمال جميع خصائص اللغة أو جاهزيتها للاستخدام الإنتاجي.

## ما هي دار ياجزي؟

«دار ياجزي» هي بيئة Windows التجريبية التي تتيح للمهتم التعرف على اللغة وتجربة مسارات العمل المتاحة. وهي ليست اللغة نفسها؛ فاللغة هي قواعد البرمجة وصياغتها ومترجمها وآلية تنفيذ برامجها، أما الدار فهي البيئة التي تعرض هذه الإمكانات للمستخدم.

تتضمن النسخة التجريبية ثلاثة أبواب:

1. **تعلّم ياجزي:** مسار تعليمي من 17 درساً يبدأ بالمفاهيم الأساسية ويتدرج إلى مشروع تطبيقي.
2. **اكتب برنامجك:** إنشاء مشروع وكتابة برامج ياجزي وتجربتها.
3. **اطلب برنامجاً:** وصف برنامج باللغة العربية وتجربة مسار تحويل الطلب إلى برنامج. هذا مسار داخل الدار، وليس بديلاً عن قواعد لغة ياجزي أو عن كتابة البرنامج بها.

## ما الذي نريد تقييمه؟

نبحث عن مراجعة تقنية مستقلة وصريحة، خصوصاً في الجوانب التالية:

- وضوح صياغة اللغة العربية وقواعدها واتساقها.
- سلوك المترجم ودقة التحقق من البرامج.
- تنفيذ التراكيب المدعومة، بما فيها التكرار والتعامل مع النصوص والقوائم.
- صحة النتائج، ورسائل الأخطاء، وسهولة اكتشاف أسبابها.
- تجربة التعلم والكتابة والتنفيذ داخل دار ياجزي.

بعض أجزاء اللغة والبيئة لا تزال قيد التطوير؛ لذلك نرجو التمييز في الملاحظات بين ما جُرّب فعلياً، وما يبدو مقترحاً أو يحتاج إلى استكمال. لا نطلب من المراجعين افتراض أن كل ما نطمح إليه أصبح متاحاً بالفعل.

## ما الذي لا ينشره هذا المستودع؟

هذا المستودع مخصص لتوزيع النسخة التجريبية من دار ياجزي واستقبال تقارير المراجعين فقط. لا يحتوي على الشيفرة المصدرية للغة أو المترجم أو ملفات التطوير الداخلية. نشر النسخة التجريبية لا يعني أن المشروع مفتوح المصدر.

## تنزيل النسخة التجريبية

**[تنزيل أحدث نسخة من دار ياجزي](https://github.com/abuhgras/yajzi-beta/releases/latest)**

- النظام المستهدف: Windows.
- الملف الموزع: مثبّت دار ياجزي فقط.
- معرّف البناء الحالي: `c17f7a62`.
- حجم المثبّت: 1,012,697 بايت.
- SHA-256:

```text
c17f7a62d00d01824a42c3ec854cb6ee671144f6763aa58af7e3bee921ebf56c
```

تحقق من بصمة الملف بعد تنزيله وقبل تشغيله. المثبّت غير موقّع رقمياً، ولذلك قد يعرض Windows تحذيراً. لا تعطّل وسائل حماية Windows لتجاوز التحذير؛ لا تشغّل الملف إذا تعذّر عليك التحقق من مصدره أو بصمته.

**ملاحظة:** إذا لم ترغب في تنزيل المثبّت، يمكنك الاطلاع على عرض دار ياجزي ومناقشة اللغة من خلال الأمثلة والمعلومات المنشورة، دون تشغيل أي ملف.

## إرسال الأخطاء والملاحظات

- [الإبلاغ عن خطأ برمجي](https://github.com/abuhgras/yajzi-beta/issues/new?template=bug_report.yml)
- [إرسال تقييم أو ملاحظة عن اللغة](https://github.com/abuhgras/yajzi-beta/issues/new?template=language_feedback.yml)
- [عرض جميع البلاغات](https://github.com/abuhgras/yajzi-beta/issues)

عند الإبلاغ عن مشكلة، اذكر:
1. ما الذي حاولت فعله؟
2. خطوات إعادة إنتاج المشكلة.
3. النتيجة المتوقعة.
4. النتيجة التي ظهرت فعلياً.
5. نص رسالة الخطأ، إن ظهرت.

لا ترفق كلمات مرور أو مفاتيح أو بيانات شخصية أو ملفات ومشروعات خاصة.

## حالة الإصدار

هذه نسخة تجريبية مخصصة للتقييم الخارجي، وليست إصداراً نهائياً أو مخصصاً للاستخدام الإنتاجي. قد تظهر أخطاء أو قيود أثناء التجربة. نرحب بالنقد التقني المبني على تجربة قابلة للتحقق، بما في ذلك الإشارة إلى ما لا يعمل أو ما لم يتضح بعد.

---

# YAJZI — an Arabic-native programming language

YAJZI is an independent programming-language project whose original syntax is Arabic. It is not simply an Arabic interface for an existing editor, nor a keyword translation of another programming language. The project is developing its own language rules, compiler, and execution kernel.

The project is independently led by its developer; references to the project should not be read as implying a company or an institutional development team.

**Project status:** This is an early beta for external evaluation. The language and its development environment are still evolving. The project does not claim that every planned language feature is complete or that the beta is production-ready.

## The language and Dar YAJZI

**YAJZI** refers to the programming language: its syntax, rules, compiler, and program execution.

**Dar YAJZI** is the Windows beta environment through which users can explore and try the currently available workflows. It includes three areas: a 17-lesson learning path, a workspace for writing and trying programs, and an Arabic natural-language request workflow. The request workflow is a feature of the environment; it should not be confused with the language's grammar.

## What feedback is useful?

We welcome reproducible technical feedback on Arabic syntax and language rules, compiler behaviour, supported constructs, execution results, diagnostics, and the learning and programming experience. Please distinguish observed behaviour from suggestions or assumptions about unfinished features.

## Repository scope

This repository distributes the Dar YAJZI Windows beta and collects external feedback. It does not publish the language source code, compiler source, or internal development files. Distribution here does not mean that the project is open source.

Download the latest beta from [GitHub Releases](https://github.com/abuhgras/yajzi-beta/releases/latest).

Please verify the SHA-256 checksum above before running the installer. The installer is not digitally signed, so Windows may display a warning. Do not disable Windows security protections to bypass it.

Report reproducible compiler, language, runtime, installation, or usability issues through [GitHub Issues](https://github.com/abuhgras/yajzi-beta/issues).
