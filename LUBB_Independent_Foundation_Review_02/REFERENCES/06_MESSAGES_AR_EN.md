# كتالوج الرسائل المرجعية — 56 رسالة

معرف ثابت مستقل عن النص؛ الرسائل النظامية ثنائية اللغة، تعرض في موضع مناسب حسب الحالة، تستخدم نفس الرسالة المشتركة بالمرجع فقط. كل رحلة تعرض فلترها، المركز يعرض الكل. نص آمن، منع كشف الهوية والأسرار؛ الرموز والمتغيرات مقيدة؛ لا تعديل منطق الحالة بتعديل النص. الرسائل المستقبلية تضاف بعد دراسة رحلاتها.

تغلب أوامر المالك وعقود MERGE-31؛ عدل الاسم القديم الظاهر من مصدر الاسم المركزي، لا تعديل المعرفات؛ أضف رسائل MFA وPasskeys والهوية بمفاتيح مستقرة وعربية/إنجليزية واختبرها. لا أسرار أو نجاح زائف.

## MSG.OTP.PROOF_EXPIRED

- العربية: يرجى إعادة التحقق من بريدك الإلكتروني للمتابعة.
- English: Verify your email again to continue.
- الشرط: انتهاء مهلة إكمال العملية بعد نجاح التحقق
- الموضع: inline/status
- النطاق/الحالة: regverify / err
- الاختبارات: AT-OTP-02, AT-OTP-06

## MSG.AUTH.LOGIN.EMPTY

- العربية: يرجى تعبئة الحقول المطلوبة.
- English: Complete the required fields.
- الشرط: حقول فارغة
- الموضع: inline/status
- النطاق/الحالة: login / err
- الاختبارات: LG-006, LG-007

## MSG.AUTH.LOGIN.INVALID

- العربية: يرجى التأكد من صحة بيانات تسجيل الدخول.
- English: Please check your sign-in details.
- الشرط: بيانات خاطئة أو حساب غير موجود
- الموضع: inline/status
- النطاق/الحالة: login / err
- الاختبارات: LG-003–005

## MSG.AUTH.LOGIN.ACTIVE

- العربية: تم تسجيل الدخول.
- English: Signed in successfully.
- الشرط: حساب نشط
- الموضع: inline/status
- النطاق/الحالة: login / ok
- الاختبارات: LG-001, LG-002

## MSG.AUTH.LOGIN.PENDING

- العربية: بانتظار اعتماد إدارة المنصة.
- English: Awaiting platform administrator approval.
- الشرط: انتظار الاعتماد
- الموضع: inline/status
- النطاق/الحالة: login / wait
- الاختبارات: LG-011; AT-APR-01

## MSG.AUTH.LOGIN.CORRECTION

- العربية: يرجى تصحيح البيانات المطلوبة وإعادة تقديم الطلب.
- English: Please correct the requested details and resubmit.
- الشرط: طلب معاد للتصحيح
- الموضع: inline/status
- النطاق/الحالة: login / wait
- الاختبارات: LG-012; AT-APR-03

## MSG.AUTH.LOGIN.REJECTED

- العربية: لم يعتمد طلب الحساب. يرجى مراجعة إدارة المنصة.
- English: Your account request was not approved. Please contact the platform administrator.
- الشرط: طلب مرفوض
- الموضع: inline/status
- النطاق/الحالة: login / err
- الاختبارات: LG-013; AT-APR-04

## MSG.AUTH.LOGIN.RESTRICTED

- العربية: الحساب غير متاح حاليًا. يرجى التواصل مع إدارة المنصة.
- English: Your account is currently unavailable. Please contact the platform administrator.
- الشرط: معلق أو معطل أو مؤرشف
- الموضع: inline/status
- النطاق/الحالة: login / err
- الاختبارات: LG-014–016

## MSG.AUTH.LOGIN.TEMP

- العربية: يرجى تعيين كلمة مرور جديدة قبل المتابعة.
- English: Set a new password before continuing.
- الشرط: كلمة مرور مؤقتة
- الموضع: inline/status
- النطاق/الحالة: login / info
- الاختبارات: LG-017; AT-APR-07

## MSG.AUTH.LOGIN.LOCK

- العربية: تعذرت المحاولة الآن. يرجى المحاولة لاحقًا.
- English: Sign-in is temporarily unavailable. Please try again later.
- الشرط: قفل مؤقت
- الموضع: inline/status
- النطاق/الحالة: login / err
- الاختبارات: LG-020, LG-021; AT-SES-05

## MSG.AUTH.LOGIN.NETWORK

- العربية: تعذر الاتصال. يرجى المحاولة مجددًا.
- English: Connection unavailable. Please try again.
- الشرط: تعذر الاتصال
- الموضع: inline/status
- النطاق/الحالة: login / err
- الاختبارات: LG-043, LG-044, LG-045

## MSG.AUTH.LOGIN.BOOT

- العربية: جارٍ التحقق من الجلسة…
- English: Checking your session…
- الشرط: استعادة جلسة
- الموضع: inline/status
- النطاق/الحالة: login / wait
- الاختبارات: LG-022–028; AT-SYNC-01

## MSG.REG.REQUIRED

- العربية: يرجى تعبئة الحقول المطلوبة بالصيغة الصحيحة.
- English: Complete all required fields using the correct format.
- الشرط: حقول ناقصة أو صيغة غير صالحة
- الموضع: field/inline
- النطاق/الحالة: registration / err
- الاختبارات: AT-REG-01, AT-REG-02

## MSG.REG.CLOSED

- العربية: التسجيل الذاتي غير متاح حاليًا.
- English: Self-registration is currently unavailable.
- الشرط: التسجيل متوقف
- الموضع: status
- النطاق/الحالة: registration / err
- الاختبارات: AT-REG-06; LG-052; LG-082

## MSG.REG.UNIT

- العربية: لا توجد وحدات متاحة للتسجيل في هذا الفرع.
- English: No units are available for registration in this branch.
- الشرط: لا وحدات مسجلة
- الموضع: field
- النطاق/الحالة: registration / err
- الاختبارات: AT-REG-03

## MSG.REG.DUPLICATE

- العربية: يرجى التأكد من صحة البيانات المدخلة.
- English: Please check the information entered.
- الشرط: تعارض التفرد؛ لا كشف لحساب آخر
- الموضع: inline
- النطاق/الحالة: registration / err
- الاختبارات: AT-REG-04; AT-REG-09; AT-APR-02

## MSG.OTP.SENT

- العربية: أُرسل رمز التحقق إلى بريدك الإلكتروني.
- English: A verification code has been sent to your email.
- الشرط: بعد تأكيد قبول الإرسال؛ المعاينة اصطناعية
- الموضع: status
- النطاق/الحالة: verification / info
- الاختبارات: AT-OTP-01

## MSG.OTP.INVALID

- العربية: رمز التحقق غير صحيح أو غير مكتمل.
- English: The verification code is invalid or incomplete.
- الشرط: رمز خاطئ أو ناقص
- الموضع: inline
- النطاق/الحالة: verification / err
- الاختبارات: AT-OTP-02; AT-OTP-04

## MSG.OTP.EXPIRED

- العربية: انتهت صلاحية رمز التحقق. اطلب رمزًا جديدًا.
- English: The verification code has expired. Request a new code.
- الشرط: انتهاء الصلاحية
- الموضع: inline
- النطاق/الحالة: verification / err
- الاختبارات: AT-OTP-02

## MSG.OTP.LIMIT

- العربية: تعذرت المحاولة الآن. اطلب رمزًا جديدًا وفق السياسة.
- English: Too many attempts. Request a new code when allowed.
- الشرط: بلوغ حد المحاولات
- الموضع: inline
- النطاق/الحالة: verification / err
- الاختبارات: AT-OTP-04

## MSG.OTP.RESEND

- العربية: تم طلب رمز تحقق جديد.
- English: A new verification code has been requested.
- الشرط: إعادة إصدار الرمز؛ إبطال السابق
- الموضع: status
- النطاق/الحالة: verification / info
- الاختبارات: AT-OTP-03

## MSG.OTP.MAIL

- العربية: تعذر إرسال رمز التحقق. يرجى المحاولة لاحقًا.
- English: Unable to send the verification code. Please try again later.
- الشرط: تعثر الإرسال أو الحصة
- الموضع: inline
- النطاق/الحالة: verification / err
- الاختبارات: AT-OTP-05

## MSG.OTP.VERIFIED

- العربية: تم التحقق من البريد الإلكتروني.
- English: Email verified.
- الشرط: رمز صحيح صالح غير مستهلك
- الموضع: status
- النطاق/الحالة: verification / ok
- الاختبارات: AT-OTP-02

## MSG.PASSWORD.RULES

- العربية: يرجى استيفاء شروط كلمة المرور وتطابق التأكيد.
- English: Meet the password requirements and confirm the password.
- الشرط: عدم استيفاء السياسة أو عدم التطابق
- الموضع: field/inline
- النطاق/الحالة: password / err
- الاختبارات: LG-069–078

## MSG.PASSWORD.CHANGED

- العربية: تم تغيير كلمة المرور.
- English: Password changed successfully.
- الشرط: بعد تأكيد الحفظ
- الموضع: status
- النطاق/الحالة: password / ok
- الاختبارات: AT-SES-04

## MSG.REG.SUBMITTED

- العربية: تم تقديم الطلب. بانتظار اعتماد إدارة المنصة.
- English: Request submitted. Awaiting platform administrator approval.
- الشرط: حفظ الطلب بعد التحقق وتعيين كلمة المرور
- الموضع: status
- النطاق/الحالة: registration / wait
- الاختبارات: AT-REG-05; AT-REG-09; AT-REG-10; AT-REG-11

## MSG.RECOVERY.REQUEST

- العربية: تم استلام طلب الاستعادة.
- English: Recovery request received.
- الشرط: رد عام دون كشف وجود الحساب
- الموضع: status
- النطاق/الحالة: recovery / info
- الاختبارات: AT-REC-08

## MSG.RECOVERY.UNAVAILABLE

- العربية: الاستعادة الذاتية غير متاحة حاليًا.
- English: Self-service recovery is currently unavailable.
- الشرط: سياسة الاستعادة تمنع البدء أو الإكمال
- الموضع: status
- النطاق/الحالة: recovery / err
- الاختبارات: AT-OTP-06; AT-REC-09

## MSG.SESSION.LOGOUT

- العربية: تم تسجيل الخروج.
- English: Signed out successfully.
- الشرط: إبطال الجلسة المؤكد
- الموضع: status
- النطاق/الحالة: session / ok
- الاختبارات: AT-SES-03

## MSG.SESSION.EXPIRED

- العربية: انتهت الجلسة. يرجى تسجيل الدخول مجددًا.
- English: Your session has expired. Please sign in again.
- الشرط: انتهاء الجلسة أو إبطالها
- الموضع: status
- النطاق/الحالة: session / info
- الاختبارات: AT-SES-01

## MSG.COMMON.SAVE

- العربية: تم حفظ التغييرات.
- English: Changes saved.
- الشرط: بعد تأكيد الكتابة
- الموضع: toast
- النطاق/الحالة: common / ok
- الاختبارات: AT-SES-03

## MSG.COMMON.DENIED

- العربية: ليس لديك صلاحية تنفيذ هذا الإجراء.
- English: You do not have permission to perform this action.
- الشرط: رفض الخادم
- الموضع: inline/status
- النطاق/الحالة: common / err
- الاختبارات: AT-SYNC-03

## MSG.COMMON.FAIL

- العربية: تعذر إكمال العملية.
- English: Unable to complete the operation.
- الشرط: فشل مؤكد؛ لا ادعاء نجاح
- الموضع: inline
- النطاق/الحالة: common / err
- الاختبارات: AT-SYNC-04

## MSG.COMMON.LOADING

- العربية: جارٍ التحقق من البيانات…
- English: Verifying information…
- الشرط: طلب جارٍ
- الموضع: status
- النطاق/الحالة: common / wait
- الاختبارات: AT-SYNC-01

## MSG.OTP.COOLDOWN

- العربية: يرجى الانتظار قبل طلب رمز جديد.
- English: Please wait before requesting a new code.
- الشرط: طلب قبل مهلة الإرسال
- الموضع: inline/status
- النطاق/الحالة: verification / wait
- الاختبارات: AT-OTP-03

## MSG.OTP.SEND_LIMIT

- العربية: تم بلوغ حد طلب الرموز مؤقتًا.
- English: The temporary code request limit has been reached.
- الشرط: بلوغ حد الإرسال
- الموضع: inline/status
- النطاق/الحالة: verification / err
- الاختبارات: AT-OTP-03

## MSG.OTP.USED

- العربية: رمز التحقق غير صالح للاستخدام مرة أخرى.
- English: This verification code can no longer be used.
- الشرط: مستهلك أو ملغى
- الموضع: inline/status
- النطاق/الحالة: verification / err
- الاختبارات: AT-OTP-02; AT-REG-07

## MSG.REG.DEMO_SLOT

- العربية: توجد بالفعل معاملة في المختبر. أعد ضبط التجربة لتقديم طلب مختلف.
- English: A request already exists in this demo. Reset the demo to submit another request.
- الشرط: قيد المختبر فقط، لا قيد النظام
- الموضع: inline/status
- النطاق/الحالة: registration / info
- الاختبارات: قيد المختبر فقط؛ ليس شرط قبول تشغيلي

## MSG.APPROVAL.ACTIVE

- العربية: تم اعتماد الحساب وأصبح متاحًا للدخول.
- English: The account is approved and can now sign in.
- الشرط: تأكيد الاعتماد
- الموضع: inline/status
- النطاق/الحالة: approval / ok
- الاختبارات: AT-APR-02; AT-REG-11

## MSG.APPROVAL.MAIL

- العربية: تعثر إشعار البريد؛ لا يتأثر قرار الاعتماد المؤكد.
- English: Email notification failed; the confirmed approval is unaffected.
- الشرط: فشل إشعار مستقل
- الموضع: inline/status
- النطاق/الحالة: approval / wait
- الاختبارات: AT-APR-05; AT-REG-11

## MSG.APPROVAL.EMAIL

- العربية: يتطلب تغيير البريد تحققًا جديدًا قبل الاعتماد.
- English: A changed email address must be verified before approval.
- الشرط: بريد جديد
- الموضع: inline/status
- النطاق/الحالة: approval / err
- الاختبارات: AT-APR-02

## MSG.APPROVAL.REASON

- العربية: يرجى تحديد سبب القرار.
- English: Please provide the reason for this decision.
- الشرط: رفض أو إرجاع بلا سبب
- الموضع: inline/status
- النطاق/الحالة: approval / err
- الاختبارات: AT-APR-03; AT-APR-04

## MSG.APPROVAL.STALE

- العربية: تغيرت حالة الطلب. أعد تحميله قبل اتخاذ القرار.
- English: The request has changed. Reload it before taking a decision.
- الشرط: إصدار قديم أو قرار سابق
- الموضع: inline/status
- النطاق/الحالة: approval / err
- الاختبارات: AT-APR-06

## MSG.RECOVERY.USERNAME_SENT

- العربية: تم إرسال اسم المستخدم إلى البريد المسجل.
- English: Your username has been sent to the registered email.
- الشرط: مطابقة وإرسال ناجح؛ التنفيذ يستبدل صياغة المعاينة
- الموضع: inline/status
- النطاق/الحالة: recovery / ok
- الاختبارات: AT-REC-07

## MSG.SESSION.BLOCKED

- العربية: هذا المتصفح غير متاح للدخول. تواصل مع إدارة المنصة.
- English: This browser is blocked from signing in. Contact the administrator.
- الشرط: حظر متصفح معروف
- الموضع: inline/status
- النطاق/الحالة: session / err
- الاختبارات: AT-SES-03

## MSG.SESSION.DEVICE_LIMIT

- العربية: تم بلوغ الحد المسموح للأجهزة.
- English: The allowed device limit has been reached.
- الشرط: تجاوز الحد
- الموضع: inline/status
- النطاق/الحالة: session / err
- الاختبارات: AT-SES-03

## MSG.SESSION.THROTTLE

- العربية: يرجى الانتظار قليلًا قبل المحاولة التالية.
- English: Please wait before trying again.
- الشرط: تقييد تدريجي
- الموضع: inline/status
- النطاق/الحالة: session / wait
- الاختبارات: AT-SES-05

## MSG.SESSION.CLOCK

- العربية: تم تقديم الوقت الافتراضي في المختبر.
- English: The demo clock has advanced.
- الشرط: أداة مختبرية فقط
- الموضع: inline/status
- النطاق/الحالة: session / info
- الاختبارات: AT-SES-05

## MSG.SESSION.REMEMBER_REVOKED

- العربية: تم إبطال رمز التذكر؛ الجلسة النشطة مستقلة.
- English: Remember-me token revoked; active sessions are independent.
- الشرط: إبطال الرمز
- الموضع: inline/status
- النطاق/الحالة: session / ok
- الاختبارات: AT-SES-02

## MSG.CACHE.STALE

- العربية: تم تجاهل الرد القديم لحماية هوية الحساب الحالي.
- English: The stale response was discarded to protect the current account.
- الشرط: اختلاف جيل الجلسة أو الهوية
- الموضع: inline/status
- النطاق/الحالة: sync / info
- الاختبارات: AT-SYNC-02

## MSG.CACHE.ACCEPTED

- العربية: تم قبول الرد للحساب والجلسة الحاليين بعد التحقق.
- English: Response accepted after validating the current account and session.
- الشرط: رد مطابق لهوية وجلسة وصلاحية صالحة
- الموضع: inline/status
- النطاق/الحالة: sync / ok
- الاختبارات: AT-SYNC-01; AT-SYNC-02; AT-SYNC-03

## MSG.LOST.REQUEST

- العربية: إذا أمكن التحقق من البيانات ستراجع إدارة المنصة طلبك.
- English: If the details can be verified, platform administration will review your request.
- الشرط: تقديم طلب فقد البريد أو عدم تحقق المطابقة
- الموضع: inline/status
- النطاق/الحالة: recovery / info
- الاختبارات: REC-006؛ AT-REC-09

## MSG.LOST.VERIFY

- العربية: تم التحقق من البريد الجديد في المحاكاة.
- English: New email verified in the simulation.
- الشرط: نجاح إثبات ملكية البريد الجديد في المحاكاة
- الموضع: inline/status
- النطاق/الحالة: recovery / info
- الاختبارات: REC-006؛ AT-SYNC-03

## MSG.LOST.ISSUED

- العربية: تم حفظ التصحيح وإصدار الاعتماد في المحاكاة.
- English: Correction and credential issued in the simulation.
- الشرط: حفظ التصحيح وإصدار الاعتماد في المحاكاة
- الموضع: inline/status
- النطاق/الحالة: recovery / info
- الاختبارات: REC-006؛ AT-SES-04

## MSG.CREDENTIAL.INVALID

- العربية: الاعتماد غير صالح أو منتهي. يرجى مراجعة إدارة المنصة.
- English: Credential invalid or expired. Contact platform administration.
- الشرط: اعتماد منته أو مبطل أو غير صالح
- الموضع: inline/status
- النطاق/الحالة: recovery / err
- الاختبارات: LG-017؛ AT-APR-07

## MSG.CREDENTIAL.REVOKED

- العربية: تم إبطال الاعتماد المؤقت.
- English: Temporary credential revoked.
- الشرط: إبطال الاعتماد المؤقت
- الموضع: inline/status
- النطاق/الحالة: recovery / info
- الاختبارات: AT-SES-04
