# قيود مرجعية للهوية — H88 reconciled

المتطلبات المرجعية التالية تُقرأ مع أوامر المالك؛ ليست قرارات جديدة، ولا نتائج تشغيلية. تخضع أي تفاصيل أصلية متعارضة للأوامر الأحدث. سجل الحقوق هنا لا يمنح صلاحية فعلية لأي شخص.

## REF-IAM-001 — معرف الحساب

معرف داخلي واحد ثابت مخفي عن الموظف حتى صاحب الحساب؛ يطلع عليه مدير المنصة المخول فقط؛ ترتبط به العضويات والصلاحيات والأعمال والموارد دون البريد والاسم.

**موضع الأصل:** H88 MASTER_WORKING.json#/currentSpecification — الهوية والحساب

## REF-IAM-002 — طريقة تسجيل الدخول

بريد أو اسم مستخدم + كلمة مرور؛ لا Google/Apple SSO؛ لا الرقم الوظيفي كوسيلة دخول.

**موضع الأصل:** H88 MASTER_WORKING.json#/currentSpecification — شاشة الدخول؛ الأصل Markdown — أسئلة وقرارات المالك، قرارات ثابتة (29 نوفمبر)

## REF-REG-001 — بيانات التسجيل والتفرد

ستة حقول أسماء (ثلاث عربية وثلاث إنجليزية)، الرقم الوظيفي، المسمى الوظيفي، البريد، الجوال، التحويلة، الفرع، الوحدة والشعبة عند انطباقهما. كل حقل منطبق إلزامي؛ الرقم الوظيفي والجوال والبريد واسم المستخدم فريدة؛ الأسماء والتحويلة قابلة للتكرار؛ الحج مستبعد من التسجيل. وفق CUR-REG-003/004: لا سجل أهلية مسبق؛ جميع مزودي البريد مقبولون بعد التحقق؛ التحويلة الشخصية أو تحويلة رئيس القسم/مدير الإدارة المسؤول إلزامية.

**موضع الأصل:** H88 MASTER_WORKING.json#/authRegistrationContract/rows (REG-01 وREG-02)؛ H88 MASTER_WORKING.json#/currentSpecification — التسجيل والاعتماد

## REF-REG-002 — توليد اسم المستخدم والاعتماد

توليد اسم المستخدم من أول حرف للاسم الإنجليزي الأول والثاني ثم الاسم الثالث مع معالجة التصادم. عرض الاسم النهائي بعد حفظ طلب التسجيل، وإرساله بالبريد مع حالة انتظار الاعتماد. لا جلسة عمل قبل الاعتماد. تغيير اسم المستخدم ليس من حق الموظف، ولا يتغير تلقائياً بتصحيح الطلب. قبول أو إرجاع للتصحيح أو رفض بإجراءات مستقلة، وتصحيح إداري مخول.

**موضع الأصل:** H88 MASTER_WORKING.json#/currentSpecification — التسجيل والاعتماد؛ H88 MASTER_WORKING.json#/authRegistrationContract/rows (REG-07 وREG-08)؛ H88 MASTER_WORKING.json / APR-01..APR-06

## REF-IAM-003 — سياسة كلمة المرور وقفل الدخول

الحد الأدنى الافتراضي 8 والقابل للتهيئة لا يقل عن 6؛ الحروف الكبيرة والصغيرة والأرقام والرموز إلزامية في السياسة النافذة وفق CUR-SEC-001. عند الإنشاء والتغيير والاستعادة لا الدخول بكلمة قائمة. افتراضي القفل 5 أخطاء و10 دقائق، ثابت أو تدريجي قابل للإدارة.

**موضع الأصل:** H88 MASTER_WORKING.json#/passwordPolicy؛ H88 MASTER_WORKING.json#/authRemainingContract/defaults؛ H88 MASTER_WORKING.json#/currentSpecification — سياسات المصادقة والجلسات والأداء

## REF-IAM-004 — تعديل بيانات الحساب

لا يغير الموظف الأسماء الثلاثية أو اسم المستخدم؛ البريد والجوال والتحويلة قابلة للتغيير. البريد الجديد يتحقق منه بـOTP بعد إعادة تحقق حديثة؛ الجوال يعاد إدخال كلمة المرور وOTP للبريد المعتمد، لا SMS ولا إثبات ملكية الجوال من البريد. التحويلة تحفظ بعد التحقق؛ المسمى مباشر افتراضياً مع بدائل اعتماد أو تعديل إداري وإيقاف؛ لا يتغير الدور بالمسمى.

**موضع الأصل:** H88 MASTER_WORKING.json#/currentSpecification — الهوية والحساب، سياسات تعديل الحساب والمزامنة

## REF-ORG-001 — التنظيم المرجعي

26 وحدة تنظيمية في سجل H88 بمعرفاتها وعلاقاتها؛ حفظها كبذور مرجعية لا إنشاء مباشر في الإنتاج؛ ظهور الإدارة الأم للوصول إلى الشعبة لا يمنح موارد الأم أو الشعب الشقيقة.

**موضع الأصل:** H88 MASTER_WORKING.json#/organization/units؛ H88 MASTER_WORKING.json#/organization/registrationExclusion؛ H88 MASTER_WORKING.json#/currentSpecification — نطاق العضوية والتفويض بعد اعتماد الحساب

## REF-AUTH-001 — ضوابط الدخول والاستعادة

التسجيل العام مغلق افتراضياً؛ الإنشاء الإداري مستقل. إظهار الاستعادة وتشغيلها وإتاحة المسار المخفي مباشرة مفاتيح مستقلة؛ إيقاف الخدمة يمنع البدء والاستمرار ويلغي التحدي غير المستهلك، دون إلغاء دعم الإدارة أو الطلبات المحفوظة. المسارات الثلاثة تشمل فقد البريد وفق CUR-REC-003 وREC-09؛ يظهر ويعمل افتراضياً مع ضوابط إتاحة مستقلة.

**موضع الأصل:** H88 MASTER_WORKING.json#/authEntryControls؛ H88 MASTER_WORKING.json / REC-09 وREG-03

## REF-AUTHZ-002 — عقد التفويض والحقوق الأصلية

منع افتراضي؛ الحق والإجراء والنطاق مستقلة عن إظهار الواجهة؛ لا توريث تلقائي من الشجرة، وتوسيع النطاق للأبناء بمنح صريح. المنع الإلزامي مقدم دائماً، والمنع العادي مقدم إلا باستثناء مخول يغطي كل المنوع المطابقة. المستوى الإداري سقف لا منحة. إعادة التفويض صريحة لمستوى أدنى ونطاق لا يتسع مع ربط grant المصدر وسحب متسلسل وإعادة تحقق عند كل إجراء. الحقوق الأصلية 27: 20 مرتبطة بإجراءات المحاكاة و7 مؤجلة، لا صلاحيات إنتاج ولا تعيين أشخاص؛ توسعة الكتالوج لاحقاً دون إسقاط الأصل.

**موضع الأصل:** H88 MASTER_WORKING.json#/authorizationModel/contract؛ H88 MASTER_WORKING.json#/authorizationModel/delegation؛ H88 MASTER_WORKING.json#/authorizationModel/actions, integratedActions, unintegratedActions؛ H88 MASTER_WORKING.json#/currentSpecification — نطاق العضوية والتفويض بعد اعتماد الحساب


| الحق | وصفه | حالة المرجع |
|---|---|---|
| registration.approve | اعتماد الطلب | integrated_local_simulation |
| registration.return | إعادة الطلب للتصحيح | integrated_local_simulation |
| registration.reject | رفض الطلب | integrated_local_simulation |
| account.create | إنشاء حساب | integrated_local_simulation |
| organization.configure | إعداد الوحدة | integrated_local_simulation |
| recovery.process | معالجة فقد البريد | integrated_local_simulation |
| credential.policy | إعداد سياسة الاعتماد | integrated_local_simulation |
| otp.policy | إعداد سياسة التحقق | integrated_local_simulation |
| session.manage | إدارة الجلسات | integrated_local_simulation |
| access.revoke | سحب / منح الوصول | integrated_local_simulation |
| text.edit | تحرير النصوص | integrated_local_simulation |
| text.publish | نشر النصوص | integrated_local_simulation |
| resource.read | قراءة مورد | deferred |
| resource.edit | تعديل مورد | deferred |
| asset.upload | استلام أصل للمعاينة | integrated_local_simulation |
| asset.preview | معاينة أصل | integrated_local_simulation |
| asset.publish | نشر أصل | integrated_local_simulation |
| mail.queue.read | عرض طابور البريد | integrated_local_simulation |
| mail.retry | إعادة محاولة البريد | integrated_local_simulation |
| mail.policy | إعداد سياسة البريد | integrated_local_simulation |
| home.configure | تخصيص الرئيسية | deferred |
| resource.download | تنزيل مورد | deferred |
| resource.delete | حذف مورد | deferred |
| service.request.read | عرض طلب خدمة | deferred |
| service.request.process | معالجة طلب خدمة | deferred |
| background.preview | تحرير ومعاينة الخلفيات | integrated_local_simulation |
| background.publish | نشر الخلفيات والثيمات | integrated_local_simulation |

## REF-SES-001 — حد الأجهزة الافتراضي

لا حد افتراضي للأجهزة (deviceLimit=null)، مع حد قابل للتهيئة حسب الدور والمستخدم. لا تحسب التبويبات أجهزة مستقلة؛ خفض الحد لا ينهي الجلسات القائمة وفق CUR-SES-001.

**موضع الأصل:** H88 MASTER_WORKING.json#/authRemainingContract/defaults/deviceLimit؛ H88 MASTER_WORKING.json#/authRemainingContract (SES-03)؛ H88 MASTER_WORKING.json#/currentSpecification — سياسة تعدد الأجهزة
