# SYCAC — Official Website | الموقع الإلكتروني الرسمي

**Website / الموقع:** https://sycac.org  
**Technical review / المراجعة التقنية:** 2026-12-06

## العربية

### نبذة عن المشروع
الموقع الرسمي لمنظمة SYCAC، وهي منظمة مجتمع مدني غير ربحية تعمل في سوريا وتركيا. يعتمد الموقع على WordPress وقالب مستقل مخصص `sycac-theme`، مع تطوير الوظائف الأساسية باستخدام PHP وCSS وJavaScript دون الاعتماد على منشئ صفحات أو قالب أب جاهز بحسب التوثيق الأصلي وبنية القالب الحالية. توجد إضافة Classic Editor ومكتبات وخدمات خارجية مساندة؛ لذلك لا يوصف المشروع بأنه خالٍ من التبعيات.

### بنية الموقع
- الصفحة الرئيسية والركائز الاستراتيجية الخمس.
- الأخبار وقصص النجاح والأبحاث والتقارير.
- فرص العمل والتعاقد والتطوع والتدريب.
- التعريف بالمنظمة والشركاء والمانحين ومعرض الوسائط والتواصل.
- خريطة توزيع الأنشطة والاشتراك في النشرة البريدية.
- دعم العربية (RTL) والإنجليزية والتركية.

### البيئة التقنية
| المكون | القيمة المرصودة |
|---|---|
| WordPress | 7.1.4 |
| القالب النشط | sycac-theme 1.0.0 |
| PHP CLI | 8.3.6 |
| قاعدة البيانات | MySQL 8.0.46 |
| نظام التشغيل | Ubuntu 24.04.4 LTS |
| الإضافة النشطة العادية | Classic Editor 1.7.0 |
| الواجهة | CSS وJavaScript |

إصدار PHP أعلاه خاص بسطر الأوامر؛ لم يُتحقق مستقلاً من إصدار PHP المستخدم لخدمة طلبات الويب.

### البنية البرمجية
- `functions.php`: نقطة دخول القالب.
- `inc/`: وحدات PHP، تشمل إدارة المحتوى واللغات والتوظيف والتكاملات.
- `assets/css/` و`assets/js/`: ملفات التنسيق والبرمجة الأمامية.
- `template-parts/`: أجزاء عرض قابلة لإعادة الاستخدام.
- `vendor/` وملفات Composer: تبعيات برمجية.
- قوالب الأرشيف والصفحات والمحتوى الفردي.

| المقياس | العدد |
|---|---:|
| ملفات PHP المباشرة داخل inc | 32 |
| ملفات CSS المباشرة داخل assets/css | 34 |
| ملفات JS المباشرة داخل assets/js | 6 |
| أجزاء القوالب PHP المباشرة | 16 |
| أنواع المحتوى المخصصة المسجلة | 12 |

أنواع المحتوى: الركائز الاستراتيجية، الوظائف، المناقصات، المنح، الحملات، الشركاء، ألبومات الصور، الفيديو، الموظفون، الشرائح، المواقع، وطلبات التقديم.

### الوظائف والتكاملات
يضم القالب وحدات للتوظيف وREST API وطلبات التقديم وتنزيل السير الذاتية، وإدارة النشرة البريدية، والخرائط، واستيراد وتصدير المواقع، والتحليلات، وكتابة المحتوى بمساعدة الذكاء الاصطناعي، وترويسات الأمان، وخريطة الموقع. ويشير التوثيق السابق إلى GlobalGiving وBrevo وYouTube وreCAPTCHA وGLightbox وchillerlan/php-qrcode؛ توجد وحدات للتكاملات الرئيسية، لكن لم يُختبر تشغيل جميع الخدمات أو إصدارات المكتبات ضمن هذه المراجعة.

### تحديثات تشرين الثاني 2026
- تحديث WordPress؛ الإصدار المرصود عند المراجعة 7.1.4.
- إصلاح توجيه تقليب صفحات الأخبار العربية وفق سجل العمل السابق، مع وجود تعديل في ملف معالجة اللغات خلال تشرين الثاني؛ لم يُنفذ اختبار انحدار شامل.
- اعتماد عبارة Community-led Solutions في قالب البريد الإلكتروني، وهي موجودة في الملف الحالي المعدل خلال تشرين الثاني.
- نشر فرص استشارية عبر قسم فرص العمل، بما فيها استشاري التماسك الاجتماعي.

### حالة المشروع والمستودع
الموقع منشور ويعمل في بيئة الإنتاج. هذا المستودع ملف تعريفي عام للمشروع ولا يتضمن الكود المصدري الخاص به، وفق إشعار المستودع الأصلي. لا تتضمن هذه المراجعة تدقيقاً أمنياً أو اختبار أداء أو إثباتاً لتفعيل كل وحدة. لم تُدرج أعداد أسطر الكود أو إعدادات Customizer لعدم إعادة قياسها، ولم يُثبت مزود الاستضافة الحالي. لا تُنسب التغييرات الأخرى إلى شهر بعينه دون سجل إصدارات موثوق.

---

## English

### Project overview
The official website of SYCAC, a nonprofit civil society organization operating in Syria and Türkiye, uses WordPress and the standalone custom `sycac-theme`. Core website functionality is developed using PHP, CSS and JavaScript without a page builder or ready-made parent theme, according to the original documentation and current theme structure. Classic Editor and supporting third-party libraries and services are present; the project is not dependency-free.

### Website structure
- Homepage and five strategic pillars.
- News, success stories, research and reports.
- Employment, consultancy, volunteering and internship opportunities.
- Organization information, partners and donors, media gallery and contact pages.
- Activity distribution map and newsletter subscription.
- Arabic (RTL), English and Turkish language support.

### Technology stack
| Component | Observed value |
|---|---|
| WordPress | 7.1.4 |
| Active theme | sycac-theme 1.0.0 |
| PHP CLI | 8.3.6 |
| Database | MySQL 8.0.46 |
| Operating system | Ubuntu 24.04.4 LTS |
| Active regular plugin | Classic Editor 1.7.0 |
| Frontend | CSS and JavaScript |

The PHP version refers to the command-line runtime; the web-serving PHP runtime was not independently verified.

### Theme architecture
- `functions.php`: theme entry point.
- `inc/`: PHP modules for content, language handling, recruitment and integrations.
- `assets/css/` and `assets/js/`: frontend assets.
- `template-parts/`: reusable presentation components.
- `vendor/` and Composer files: software dependencies.
- Archive, page and single-content templates.

| Metric | Count |
|---|---:|
| Direct PHP files in inc | 32 |
| Direct CSS files in assets/css | 34 |
| Direct JS files in assets/js | 6 |
| Direct PHP template parts | 16 |
| Registered custom post types | 12 |

Custom post types: strategic pillars, jobs, tenders, grants, campaigns, partners, photo albums, videos, staff, slides, locations and applications.

### Features and integrations
The theme contains modules for recruitment, REST API integration, application records, CV downloads, newsletters, maps, location import/export, analytics, AI-assisted writing, security headers and sitemap generation. Earlier documentation identifies GlobalGiving, Brevo, YouTube, reCAPTCHA, GLightbox and chillerlan/php-qrcode. Modules for the main integrations are present, but not every service or library version was independently tested during this review.

### November 2026 updates
- WordPress core update; version 7.1.4 was observed at review time.
- Arabic news pagination routing fix, according to previous work records, with a November modification to the language-handling file; comprehensive regression testing was not performed.
- Adoption of Community-led Solutions in the email template, confirmed in the current file modified during November.
- Publication of consultancy opportunities through the jobs section, including the Social Cohesion Consultant announcement.

### Project and repository status
The website is deployed and operating in production. According to the original repository notice, this repository serves as a public project profile and does not contain the proprietary source code. This review is not a security audit, performance benchmark or confirmation that every module is enabled. Historical line counts and Customizer setting counts were omitted because they were not remeasured. The current hosting provider was not verified. Other architectural changes are not attributed to a specific month without reliable release history.

---

© 2025–2026 SYCAC. All rights reserved.
