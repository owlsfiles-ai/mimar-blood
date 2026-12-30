# مِعمار Mi'mar CAD — نسخة Blood

نسخة جديدة منفصلة من «مِعمار» بلغة **Blood** (anomalyco/blood):
نواة CAD حرة تقرأ مخططات DXF النصية وتفحصها وتصدّرها SVG.

> **تحذير اللغة:** Blood ما قبل ألفا مبكرة (0.0.26 عند البناء)، بلا
> توافق خلفي قبل 1.0، وفاحص ملكيتها فيه ثغرات معروفة عند أصحابها.
> هذه النسخة تجريبية للتعلم والتقييم، لا للإنتاج.
> **تصريح:** يطوّره وكيل ذكاء اصطناعي (حُميد، مساعد حمزة) بمراجعة
> بشرية من حمزة. بذرة 0.1.0 لا بديل بعد عن مِعمار الأصلي
> (https://github.com/owlsfiles-ai/mimar).

## التحميل

- لينكس x86_64: https://github.com/owlsfiles-ai/mimar-blood/releases/download/v0.1.0/mimar-blood-linux-x86_64.tar.gz
- كل الإصدارات: https://github.com/owlsfiles-ai/mimar-blood/releases
- المصدر: https://github.com/owlsfiles-ai/mimar-blood/archive/refs/tags/v0.1.0.tar.gz
- مترجم Blood نفسه: https://github.com/anomalyco/blood/releases

## الاستعمال

```sh
blood test                       # 13 اختبارًا
blood run -- info  drawing.dxf   # كيانات وحدود
blood run -- svg   drawing.dxf out.svg
blood run -- check drawing.dxf
blood run -- find  drawing.dxf غرفه  # بحث في النصوص والطبقات
blood build --release -o mimar-blood
```

## ما يعمل في 0.1.0

- محلّل DXF ASCII: ‏LINE / CIRCLE / ARC / POINT / LWPOLYLINE (مع bulge
  بإشارته الصحيحة) / TEXT / MTEXT، بطبقاتها.
- حدود محيطة تشمل الأقواس العابرة 0° والانتفاخات.
- رفض صريح: DWG والثنائي وNaN ونصف قطر فاسد، وعدّ غير المدعوم.
- SVG مهرّب XML، كتابة ذرّية (`write_atomic`)، عربي MTEXT محفوظ.
- عيّنة أصلية: `samples/room.dxf`.

## ما الجديد في 0.2.0

نفس تعميم نسخة Rust من تحديثات مِعمار الرئيسي، بحدودها نفسها:
POLYLINE/VERTEX مع bulge (والشبكات تُعدّ لا تُزوَّر)، فكّ
$DWGCODEPAGE ‏Windows-1256/1252 فقط مع تحذير عددي لغيرهما، OCS
‏210/220/230 بتسطيح ثم تحويل للكيانات المستوية، بحث `find` بتطبيع
عربي، استعمال عربي/إنجليزي حسب `LANG`، وجمع أكواد MTEXT ‏3 قبل 1.
لا تصدير DXF ولا BLOCK/INSERT ولا DWG بعد — بذرة نواة لا التطبيق.
تطبيع البحث هنا يخفّض ASCII واللاتيني-1 فقط (Rust يخفّض يونيكود كاملًا).

## حدود صريحة

لا DWG ولا BLOCK/INSERT ولا HATCH/SPLINE/ELLIPSE بعد، ولا واجهة رسومية.
إصدار Blood مثبّت 0.0.26؛ ترقيته قد تكسر المصدر (ما قبل ألفا).

## الترخيص

GPL-3.0-or-later — انظر `LICENSE`. نفس ترخيص مِعمار الأصلي.
(مترجم Blood نفسه MIT عند أصحابه.)

> ملحوظة: لا CI بعد — رمز النشر بلا صلاحية workflows؛ الاختبارات محلية موثقة أعلاه.
