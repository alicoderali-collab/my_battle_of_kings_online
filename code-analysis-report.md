# گزارش تحلیل عمیق کد — Battle of Kings Online (v5.3.2)

- **مخزن:** `alicoderali-collab/my_battle_of_kings_online`
- **شاخه:** `kilo/lucky-beacon-6yl`
- **نسخهٔ تحلیل‌شده:** v5.3.2 (v5.3.1 + `changed-v5.3.2.zip`)
- **حجم کد:** ~14,155 خط JavaScript (سرور + کلاینت)، 22 فایل
- **تاریخ تحلیل:** 2026-12-27
- **وضعیت تست‌ها:** `test-ssvl.js` 52/52 ✔، `test-static-allowlist.js` 21/21 ✔، `test-anticheat.js` ✔

---

## ۱. خلاصهٔ اجرایی

پروژه یک بازی آنلاین «سرور-مرجع» (Server-Authoritative) است: کلاینت هیچ state‌ای را مستقیم تغییر نمی‌دهد و هر اقدام به صورت اکشن (`POST /api/action`) به سرور می‌رود. سرور state را قفل می‌کند (`SELECT ... FOR UPDATE` + تراکنش)، اکشن را اعمال، ذخیره و state جدید را برمی‌گرداند. این معماری قوی است و تست‌های موجود همگی پاس می‌شوند.

اما تحلیل عمیق، **۸ باگ/نقطهٔ ضعف قطعی** و **۱۲ نکتهٔ بهبود** شناسایی کرد که در ادامه آمده‌اند. هیچ‌کدام از باگ‌ها در حال حاضر تست‌ها را رد نمی‌کنند، اما در سناریوهای مرزی (مسابقهٔ هم‌زمان، state جزئی، اقدام‌های تکراری) می‌توانند باعث از دست رفتن پیشرفت یا تقلب شوند.

---

## ۲. باگ‌های قطعی (Critical / High)

### BUG-1 — `doStartProduction` گارد «در حال تولید» ندارد (High)
- **فایل:** `ssvl.js` → `doStartProduction`
- **شرح:** اگر تولید (farm/mine/lumber) در جریان باشد و اکشن `start_production` دوباره زده شود، سرور `startTime` و `lastTickTime` را به الان ریست می‌کند اما `accumulated*` را نگه می‌دارد. نتیجه: زمان انباشت از آخرین برداشت تا الان از دست می‌رود (چون `lastTickTime` به الان جهش کرد) و بازیکن منابع تولیدشدهٔ آن بازه را از دست می‌دهد. همچنین اگر کلاینت به اشتباه اکشن را تکرار کند، هیچ خطایی برگشت نمی‌خورد.
- **پیشنهاد:** اگر `o.isProducing === true` است، یا `err('already_producing')` برگردانید، یا اکشن را no-op کنید (بدون ریست `lastTickTime`).

### BUG-2 — `writeStateGold` در `alliance.js` قفل خوش‌بینانه ندارد (High)
- **فایل:** `alliance.js` → `writeStateGold`
- **شرح:** این تابع `UPDATE ... WHERE user_id = ?` می‌زند (بدون `AND rev = ?`). اگرچه درون یک تراکنش با `SELECT ... FOR UPDATE` فراخوانی می‌شود، اما `affectedRows` بررسی نمی‌شود. اگر ردیف کاربر در همان لحظه حذف شده باشد (یا تراکنش دیگری commit کرده باشد)، نوشتن بی‌صدا شکست می‌خورد و state کاربر به‌روز نمی‌شود، اما پاسخ `ok: true` برگشت می‌کند. همچنین ستون‌های `client_ts`، `buildings` و `army` به‌روز نمی‌شوند (فقط `resources`/`state_json`/`rev`).
- **پیشنهاد:** `affectedRows` را بررسی کنید و در صورت ۰، `null` یا خطا برگردانید؛ همچنین `client_ts` را با `serverNow` به‌روز کنید.

### BUG-3 — `doOpenChest` سقف روزانه با `id` کلید صندوق را مخلوط می‌کند (Medium)
- **فایل:** `ssvl.js` → `doOpenChest`
- **شرح:** `s.crateLimits[id]` با `id = p.crate` (مثلاً `bronze`) ایندکس می‌شود، اما `crateLimits` در `DEFAULT_STATE` کلیدهای `bronze/silver/gold` دارد. اگر کلاینت `crate: 'bronze'` بفرستد، کار می‌کند. اما اگر `id` مقداری غیر از سه کلید مجاز باشد (مثلاً `silver` با حروف متفاوت)، `crateLimits[id]` یک کلید جدید می‌سازد و سقف ۲۰ را دور می‌زند. گارد `def = CRATE_DEFS[id]` جلوی crate نامعتبر را می‌گیرد، اما پس از آن `crateLimits[id]` مستقیماً استفاده می‌شود.
- **پیشنهاد:** قبل از افزایش، مطمئن شوید `id` یکی از `['bronze','silver','gold']` است (یا از `def.key`/`def.id` نرمال‌سازی کنید).

### BUG-4 — `missionAddServer` از `Date.now()` واقعی استفاده می‌کند، نه `serverNow` (Medium)
- **فایل:** `ssvl.js` → `missionAddServer`
- **شرح:** این تابع `const now = Date.now();` می‌گیرد. در تست‌ها (که `Date.now` جعل می‌شود) مشکلی نیست، اما در production اگر `serverNow` (زمان قفل‌گرفتهٔ داخل تراکنش) با ساعت واقعی اختلاف داشته باشد (مثلاً در صف انتظار)، ریست روزانه/هفتگی مأموریت‌ها ممکن است یک روز/هفتهٔ اشتباه محاسبه شود. همچنین `doFinishBattle` و `doClaimMission` که `now` دارند، `missionAddServer` را بدون پاس دادن زمان صدا می‌زنند.
- **پیشنهاد:** `missionAddServer(s, id, n, now)` signature را به‌روز کنید و `now` را از ctx بگیرید.

### BUG-5 — `doStartProduction` accumulated را reset نمی‌کند (Medium)
- **فایل:** `ssvl.js` → `doStartProduction`
- **شرح:** اگر تولید متوقف شده بود اما `accumulated*` باقی مانده بود (مثلاً بعد از `stop_production` که accumulated را پاک نمی‌کند)، شروع مجدد تولید با accumulated قدیمی ادامه می‌دهد. این می‌تواند به بازیکن منابع اضافه بدهد. `doStopProduction` هم accumulated را صفر نمی‌کند.
- **پیشنهاد:** در `doStartProduction`، `accumulated*` را صفر کنید (یا در `doStopProduction`).

### BUG-6 — `_bokDeepAssign` کلیدهای `_PP_SKIP` را در source حذف نمی‌کند (Low)
- **فایل:** `state.js` → `_bokDeepAssign`
- **شرح:** در حلقهٔ `tKeys`، کلیدهای `_PP_SKIP` (`__proto__`, `constructor`, `prototype`) skip می‌شوند (حذف نمی‌شوند)، اما در حلقهٔ `sKeys` هم skip می‌شوند (overwrite نمی‌شوند). این یعنی اگر source این کلیدها را داشته باشد، روی target نمی‌نشیند — که خوب است (ضد prototype pollution). اما اگر target قبلاً این کلیدها را داشته باشد (از state قدیمی/خراب)، هرگز حذف نمی‌شوند. `sanitizeState` هم `_PP_SKIP` را حذف می‌کند، اما فقط برای `hospital.wounded`، `inventory`، `army`، `buildings`، `missions.*`. برای ریشهٔ state و سایر بخش‌ها، `_PP_SKIP` حذف نمی‌شود.
- **پیشنهاد:** در `_bokDeepAssign`، کلیدهای `_PP_SKIP` را در target همیشه `delete` کنید (قبل از skip).

### BUG-7 — `doFinishBattle` `b.resolved` را هرگز true نمی‌کند (Low)
- **فایل:** `ssvl.js` → `doFinishBattle`
- **شرح:** فیلد `b.resolved` در `doStartBattle` به `false` ست می‌شود و `doFinishBattle` آن را هرگز `true` نمی‌کند (چون `s.battle.inProgress = null` می‌کند). گارد `if (b.resolved) return err('already_resolved')` بنابراین هرگز فعال نمی‌شود. اگر کلاینت `finish_battle` را دوباره بزند، `b` null است و `no_battle_in_progress` برمی‌گردد — که درست است، اما پیام گمراه‌کننده است.
- **پیشنهاد:** یا گارد را حذف کنید، یا `b.resolved = true` قبل از null کردن ست کنید.

### BUG-8 — `ensureSsvlSchema` در محیط تست mock شکست می‌خورد (Low)
- **فایل:** `ssvl.js` → `ensureSsvlSchema`
- **شرح:** کوئری `information_schema.COLUMNS` در محیط تست (mock pool) یک شیء `{ affectedRows: 1 }` برمی‌گرداند، نه آرایهٔ ستون‌ها. `(cols || []).map` شکست می‌خورد و لاگ `[ssvl] ensure rev column failed` چاپ می‌شود. در production (MySQL واقعی) مشکلی نیست، اما نویز لاگ و عدم اطمینان از schema را نشان می‌دهد.
- **پیشنهاد:** `Array.isArray(cols)` را قبل از `.map` بررسی کنید.

---

## ۳. نقاط ضعف و نکات بهبود (Medium / Low)

### IMP-1 — `doBuyPeaceTreaty` کد مرده (Medium)
تابع با `return err('feature_not_available');` شروع می‌شود و بقیهٔ کد هرگز اجرا نمی‌شود. اگر قابلیت «پیمان صلح» قرار است فعال شود، باید این خط حذف شود؛ در غیر این صورت بهتر است کل تابع حذف شود (یا با کامنت مشخص شود).

### IMP-2 — `doStopProduction` accumulated را پاک نمی‌کند (Medium)
همانند BUG-5. اگر بازیکن تولید را متوقف و دوباره شروع کند، accumulated قدیمی باقی می‌ماند. پیشنهاد: در `doStopProduction`، `accumulated*` را صفر کنید.

### IMP-3 — `writeStateGold` ستون `client_ts` را به‌روز نمی‌کند (Low)
در عملیات بانک/تاجر اتحاد، `client_ts` در DB قدیمی می‌ماند. اگر کلاینت بر اساس `client_ts` تصمیم بگیرد (که در v5.0 دیگر نمی‌گیرد)، ممکن است مشکل ایجاد شود. پیشنهاد: `client_ts = ?` با `serverNow` اضافه کنید.

### IMP-4 — `doReportHallWin` rate limit در حافظهٔ پردازش است (Low)
`HT.hallWinLast` یک `Map` در حافظه است. در چند نمونهٔ pm2، rate limit دور زده می‌شود. همچنین پس از ری‌استارت سرور، محدودیت ۳۰ ثانیه‌ای ریست می‌شود. پیشنهاد: rate limit را در DB یا Redis ذخیره کنید (یا حداقل در `game_states`).

### IMP-5 — `missionAddServer` باید `now` پارامتر بگیرد (Low)
همان BUG-4. پیشنهاد: signature را `missionAddServer(s, id, n, now)` کنید.

### IMP-6 — `sanitizeFullState` (server) کلیدهای ناشناختهٔ `buildings`/`inventory` را حذف نمی‌کند (Low)
فقط مقادیر را clamp می‌کند، اما کلیدهای ناشناخته (مثلاً `buildings.foo = 999`) را حذف نمی‌کند. کلاینت `sanitizeState` آن‌ها را حذف می‌کند، اما در DB باقی می‌مانند. پیشنهاد: در `sanitizeFullState`، کلیدهای ناشناخته را حذف کنید (همان منطق client).

### IMP-7 — `doSetCommanderName` فیلتر کلمات بد را می‌توان دور زد (Low)
فیلتر کلمات بد با تقسیم بر کاراکترهای غیر-حرف/عدد کار می‌کند. با درج فاصله یا کاراکترهای zero-width بین حروف، کلمهٔ بد رد نمی‌شود (مثلاً «ک ص»). پیشنهاد: نرمال‌سازی (حذف zero-width و فاصله‌های اضافی) قبل از فیلتر.

### IMP-8 — `doOpenChest` سقف روزانه ۲۰ ثابت است (Low)
`_limit = 20` هاردکد شده. اگر بخواهید سقف را تغییر دهید، باید کد را تغییر دهید. پیشنهاد: به `config.js` منتقل کنید.

### IMP-9 — `doSpinWheel` prize handling تکراری (Low)
```js
if (prize.type === 'res') addRes(s, prize.key, int(prize.amount, 0));
else addRes(s, prize.key, int(prize.amount, 0));
```
هر دو شاخه یکسان‌اند. کد مرده. پیشنهاد: ساده‌سازی.

### IMP-10 — `doFinishBattle` reward keys ممکن است unknown باشند (Low)
`addRes` برای کلیدهای ناشناختهٔ غیر-منبع، آن‌ها را در `inventory` می‌سازد. اگر `enemy.reward` شامل کلید ناشناخته باشد، state آلوده می‌شود. پیشنهاد: allowlist برای reward keys.

### IMP-11 — `server.js` CORS تنظیم نشده (Low)
اگر بازی از origin دیگری (مثلاً CDN) سرو شود، درخواست‌های `/api` ممکن است به دلیل CORS رد شوند. در حال حاضر بازی از همان سرور سرو می‌شود، پس مشکلی نیست. اما برای آینده، تنظیم CORS صریح توصیه می‌شود.

### IMP-12 — `trust proxy` فقط loopback (Low)
اگر سرور پشت reverse proxy غیر-loopback باشد، `req.ip` واقعی نیست و rate limiting بی‌اثر می‌شود. پیشنهاد: قابل تنظیم از env.

---

## ۴. نکات مثبت (Strengths)

- ✅ معماری server-authoritative با قفل per-user (`SELECT ... FOR UPDATE` + تراکنش).
- ✅ گارد `rev` (optimistic locking) برای جلوگیری از بازنویسی state قدیمی.
- ✅ `sanitizeFullState` و `sanitizeState` برای جلوگیری از تقلب منابع.
- ✅ CSP بدون `unsafe-inline` + middleware امنیت استاتیک (path traversal protection).
- ✅ احراز هویت Bale با HMAC-SHA-256 + timing-safe compare.
- ✅ تست‌های جامع (52 سنجهٔ سرور + 21 سنجهٔ استاتیک + anticheat).
- ✅ کش TTL کوتاه (۱ ثانیه) برای کاهش پنجرهٔ state کهنه.
- ✅ لاگ مشکوک (`suspicious_events`) برای پایش تقلب.
- ✅ نرخ‌بندی (rate limiting) سراسری + تخصصی.
- ✅ `ensureStructuralCompleteness` برای جلوگیری از حذف کلیدهای حیاتی در merge.
- ✅ `_bokDeepAssign` با whitelist کلیدهای حیاتی (B2).

---

## ۵. اولویت‌بندی اقدامات

| اولویت | شناسه | اقدام |
|---|---|---|
| P1 (فوری) | BUG-1 | گارد `already_producing` در `doStartProduction` |
| P1 (فوری) | BUG-2 | بررسی `affectedRows` در `writeStateGold` |
| P2 (بالا) | BUG-3 | نرمال‌سازی `crateLimits` key |
| P2 (بالا) | BUG-5 | reset `accumulated` در `doStartProduction`/`doStopProduction` |
| P3 (متوسط) | BUG-4, IMP-5 | پاس دادن `now` به `missionAddServer` |
| P3 (متوسط) | BUG-6 | حذف `_PP_SKIP` keys در `_bokDeepAssign` |
| P3 (متوسط) | BUG-8 | `Array.isArray` check در `ensureSsvlSchema` |
| P4 (پایین) | BUG-7, IMP-1, IMP-9 | پاکسازی کد مرده |
| P4 (پایین) | IMP-2..IMP-12 | بهبودهای جزئی |

---

## ۶. نتیجهٔ تحلیل

کد در مجموع **با کیفیت بالا و خوب تست‌شده** است. معماری server-authoritative به‌درستی پیاده‌سازی شده و تست‌های موجود (52 سنجه) همگی پاس می‌شوند. باگ‌های شناسایی‌شده عمدتاً در **مسیرهای مرزی** (اقدام تکراری، state جزئی، چند نمونهٔ pm2) ظاهر می‌شوند و در استفادهٔ عادی مشکلی ایجاد نمی‌کنند. با این حال، BUG-1 و BUG-2 می‌توانند در سناریوهای واقعی (کلاینت کند، چند دستگاه) منجر به از دست رفتن پیشرفت شوند و باید قبل از لانچ عمومی رفع شوند.

**توصیهٔ نهایی:** رفع BUG-1 و BUG-2 (P1) و سپس اجرای مجدد `test-ssvl.js` + تست دستی سناریوی «کلیک سریع برداشت» و «دو دستگاه هم‌زمان».

---

*این گزارش توسط تحلیل استاتیک و اجرای تست‌های موجود تولید شده است. تست‌های دیتابیس واقعی MySQL و WebView بله در محیط در دسترس نبود.*
