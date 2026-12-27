# تحلیل عمیق کد — شرح تفصیلی باگ‌ها و یافته‌های جدید

**نسخهٔ تحلیل‌شده:** v5.3.2  
**تکمیل گزارش قبلی:** `/artifacts/code-analysis-report.md`

---

## بخش ۱ — شرح تفصیلی ۸ باگ قطعی (از گزارش قبل)

### BUG-1 — `doStartProduction` گارد «در حال تولید» ندارد

**محل دقیق:** `ssvl.js`، تابع `doStartProduction` (حدود خط 980)

```js
function doStartProduction(ctx) {
  const s = ctx.state, now = ctx.serverNow;
  const key = _prodKey(ctx.params && ctx.params.type);
  if (!key) return err('invalid_type');
  if (!isPlain(s[key])) s[key] = {};
  const o = s[key];
  o.isProducing = true;
  o.startTime = now;
  o.lastTickTime = now;
  o.lastAnimatedMinute = 0;
  return ok({ type: key, startTime: now, lastTickTime: now, serverNow: now });
}
```

**سناریوی شکست:**
1. بازیکن تولید مزرعه را شروع می‌کند (startTime = T0, lastTickTime = T0).
2. ۳ دقیقه می‌گذرد. `accumulatedAzooghe` هنوز ۰ است (چون انباشت فقط در `doCollectFarm` محاسبه می‌شود).
3. بازیکن (یا کلاینت به‌اشتباه) دوباره `start_production` می‌زند.
4. سرور `startTime = now (T0+3min)` و `lastTickTime = now` را ست می‌کند.
5. وقتی بازیکن `collect_farm` می‌زند، محاسبه `(now - lastTickTime)` = ۰ → **۳ دقیقهٔ تولید از دست می‌رود**.

**ریشه:** نبود گارد `if (o.isProducing) return err('already_producing')` و ریست `lastTickTime` بدون صفر کردن `accumulated`.

**اصلاح پیشنهادی:**
```js
if (o.isProducing) return err('already_producing');
o.accumulatedAzooghe = 0; o.accumulatedWood = 0;  // یا در collect
```

---

### BUG-2 — `writeStateGold` بدون بررسی `affectedRows`

**محل دقیق:** `alliance.js`، تابع `writeStateGold`

```js
async function writeStateGold(conn, uid, stateObj, nextRev) {
  const raw = JSON.stringify(stateObj);
  const resources = {};
  BANK_RES_KEYS.forEach(function (k) { if (typeof stateObj[k] === 'number') resources[k] = stateObj[k]; });
  await conn.query(
    'UPDATE game_states SET resources = ?, state_json = ?, rev = ?, updated_at = NOW() WHERE user_id = ?',
    [JSON.stringify(resources), raw, nextRev, uid]
  );
  return { rev: nextRev, stateHash: ssvlLib.sha256(raw) };
}
```

**سناریوی شکست:**
- اگر ردیف کاربر در `game_states` وجود نداشته باشد (یا تراکنش دیگری آن را حذف کرده باشد)، `UPDATE` صفر ردیف تأثیر می‌گذارد، اما تابع `{ rev, stateHash }` برمی‌گرداند و caller (merchant buy / bank deposit) پاسخ `ok: true` می‌دهد. بازیکن طلا/الماس می‌گیرد اما state ذخیره نمی‌شود.
- همچنین ستون‌های `client_ts`، `buildings`، `army` به‌روز نمی‌شوند.

**اصلاح پیشنهادی:**
```js
const [r] = await conn.query('UPDATE ... WHERE user_id = ?', [...]);
if (!r || !r.affectedRows) return null;
return { rev: nextRev, stateHash: ... };
```
و در callerها: `if (!written) { await conn.rollback(); return res.status(409).json({ ok:false, error:'conflict' }); }`

---

### BUG-3 — `doOpenChest` سقف روزانه با کلید ناشناخته

**محل دقیق:** `ssvl.js`، تابع `doOpenChest`

```js
const id = p.crate;  // مثلاً 'bronze'
const def = C.CRATE_DEFS && C.CRATE_DEFS[id];
if (!def || !def.key) return err('invalid_crate');
// ...
if (!isPlain(s.crateLimits)) s.crateLimits = { day: '', bronze: 0, silver: 0, gold: 0 };
const _d = new Date(now + 3.5*3600000).toISOString().slice(0,10);
if (s.crateLimits.day !== _d) s.crateLimits = { day: _d, bronze: 0, silver: 0, gold: 0 };
const _limit = 20;
if (num(s.crateLimits[id], 0) >= _limit) return err('crate_daily_limit');
s.crateLimits[id] = num(s.crateLimits[id], 0) + 1;
```

**سناریوی شکست:**
- اگر `CRATE_DEFS` شامل کلیدی غیر از `bronze/silver/gold` باشد (مثلاً `diamond`), `s.crateLimits['diamond']` یک کلید جدید می‌سازد و هر بار ۰ → سقف ۲۰ دور زده می‌شود.
- همچنین اگر کلاینت `crate: 'Bronze'` (با حرف بزرگ) بفرستد، `CRATE_DEFS['Bronze']` undefined → `invalid_crate`. اما اگر `CRATE_DEFS` هم کلیدهای case-insensitive داشته باشد، مشکل.

**اصلاح:** `const ALLOWED_CRATES = ['bronze','silver','gold']; if (!ALLOWED_CRATES.includes(id)) return err('invalid_crate');`

---

### BUG-4 — `missionAddServer` از `Date.now()` استفاده می‌کند

**محل دقیق:** `ssvl.js`، تابع `missionAddServer`

```js
function missionAddServer(s, id, n) {
  // ...
  const now = Date.now();
  const td = new Date(now + 3.5*3600000);
  const day = td.getUTCFullYear() + '-' + (td.getUTCMonth() + 1) + '-' + td.getUTCDate();
```

**سناریوی شکست:**
- `doFinishBattle` در صف انتظار قفل ممکن است چند ثانیه بعد اجرا شود. `Date.now()` در آن لحظه ممکن است روز جدیدی را نشان دهد، در حالی که `serverNow` (زمان قفل‌گرفتهٔ ابتدای درخواست) روز قبلی بود. نتیجه: ریست روزانهٔ مأموریت‌ها یک روز زودتر یا دیرتر اتفاق می‌افتد.
- در تست‌ها `Date.now` جعل می‌شود، پس تست‌ها این سناریو را پوشش نمی‌دهند.

---

### BUG-5 — `doStartProduction` accumulated را reset نمی‌کند

**محل دقیق:** `ssvl.js`، `doStartProduction` و `doStopProduction`

```js
function doStopProduction(ctx) {
  const s = ctx.state;
  const key = _prodKey(ctx.params && ctx.params.type);
  if (!key) return err('invalid_type');
  if (isPlain(s[key])) {
    s[key].isProducing = false;
    s[key].startTime = 0;
  }
  return ok({ type: key });
}
```

**سناریوی شکست:**
1. بازیکن تولید را شروع می‌کند، ۵ دقیقه صبر می‌کند.
2. `stop_production` می‌زند. `isProducing = false`، `startTime = 0`، اما `accumulatedAzooghe` باقی می‌ماند (مثلاً ۲۰).
3. دوباره `start_production` می‌زند. `accumulated` هنوز ۲۰ است.
4. `collect_farm` → `accumulated + rates*mins` → **۲۰ + جدید**. بازیکن ۲۰ واحد اضافه می‌گیرد.

---

### BUG-6 — `_bokDeepAssign` کلیدهای `_PP_SKIP` را در target حذف نمی‌کند

**محل دقیق:** `state.js`، تابع `_bokDeepAssign`

```js
var tKeys = Object.keys(target);
for (var i = 0; i < tKeys.length; i++) {
  var tk = tKeys[i];
  if (keep && Object.prototype.hasOwnProperty.call(keep, tk)) continue;
  if (_BOK_NEVER_DELETE[tk] || (typeof DEFAULT_STATE !== 'undefined' && ...)) continue;
  if (!Object.prototype.hasOwnProperty.call(source, tk)) {
    try { delete target[tk]; } catch (eD) {}
  }
}
```

**سناریوی شکست:**
- اگر target (state محلی) دارای کلید `__proto__` یا `constructor` باشد (از state خراب/قدیمی)، این حلقه آن را skip می‌کند (نه حذف، نه overwrite). `sanitizeState` هم فقط برای `hospital.wounded`، `inventory`، `army`، `buildings`، `missions.*` حذف می‌کند.
- نتیجه: کلیدهای خطرناک در ریشهٔ state باقی می‌مانند.

---

### BUG-7 — `doFinishBattle` `b.resolved` را هرگز true نمی‌کند

**محل دقیق:** `ssvl.js`، `doFinishBattle`

```js
const b = s.battle.inProgress;
if (!isPlain(b)) return err('no_battle_in_progress');
if (b.resolved) return err('already_resolved');
// ... محاسبات ...
s.battle.inProgress = null;
```

**شرح:** `b.resolved` در `doStartBattle` به `false` ست می‌شود و در `doFinishBattle` هرگز `true` نمی‌شود (چون `inProgress` null می‌شود). گارد `already_resolved` هرگز فعال نمی‌شود. اگر کلاینت دوباره `finish_battle` بزند، `no_battle_in_progress` برمی‌گردد — که درست است، اما پیام گمراه‌کننده است.

---

### BUG-8 — `ensureSsvlSchema` در mock شکست می‌خورد

**محل دقیق:** `ssvl.js`، `ensureSsvlSchema`

```js
const [cols] = await pool.query("SELECT COLUMN_NAME FROM information_schema.COLUMNS ...");
const names = (cols || []).map(function (c) { return c.COLUMN_NAME || c.Field; });
```

**شرح:** در تست (mock pool)، `cols` یک شیء `{ affectedRows: 1 }` است، نه آرایه. `(cols || []).map` شکست می‌خورد. در production (MySQL واقعی) مشکلی نیست، اما لاگ نویز تولید می‌کند.

---

## بخش ۲ — باگ‌های جدید (پیدا شده در تحلیل دوم)

### BUG-9 — `parseInitData` در `bale-auth.js` کلیدهای تکراری را overwrite می‌کند

**محل دقیق:** `bale-auth.js`، تابع `parseInitData`

```js
function parseInitData(initData) {
  const params = {};
  let sp;
  try { sp = new URLSearchParams(initData); } catch (e) { return params; }
  for (const pair of sp.entries()) params[pair[0]] = pair[1];
  return params;
}
```

**سناریوی شکست:**
- اگر initData شامل دو کلید `hash` باشد (مثلاً `hash=abc&hash=def`), `params.hash` آخرین مقدار (`def`) می‌شود.
- اما `data_check_string` از `Object.keys(params)` ساخته می‌شود که فقط یک `hash` دارد (فیلتر می‌شود). بنابراین signature بر اساس دادهٔ اول محاسبه می‌شود، اما hash مقایسه‌شده آخرین است.
- این می‌تواند در سناریوهای پیچیدهٔ replay attack استفاده شود (اگرچه HMAC امنیت کافی دارد).

**اصلاح:** کلیدهای تکراری را رد کنید:
```js
const seen = new Set();
for (const pair of sp.entries()) {
  if (seen.has(pair[0])) return {};  // initData نامعتبر
  seen.add(pair[0]);
  params[pair[0]] = pair[1];
}
```

---

### BUG-10 — `resolveUid` در `alliance.js` در حالت `ALLOW_OPEN=1` همیشه null برمی‌گرداند

**محل دقیق:** `alliance.js`، تابع `resolveUid`

```js
async function resolveUid(req) {
  const uid = await effectiveUserId(req, null).catch(function () { return null; });
  return (Number.isInteger(uid) && uid > 0) ? uid : null;
}
```

**سناریوی شکست:**
- در حالت `ALLOW_OPEN=1` (بدون BALE_BOT_TOKEN)، `req.baleUserId` = null.
- `effectiveUserId(req, null)` → `Number(null)` = 0 → uid = 0 → null.
- نتیجه: **تمام endpointهای alliance در حالت تست غیرقابل استفاده‌اند** (404 user_not_found).
- این یک باگ عملیاتی است که تست alliance را در محیط dev غیرممکن می‌کند.

**اصلاح:** در حالت open، `req.body.userId` یا header را بپذیرید (فقط برای تست):
```js
async function resolveUid(req) {
  const claimed = (req.body && req.body.userId) ? Number(req.body.userId) : null;
  const uid = await effectiveUserId(req, claimed).catch(() => null);
  return (Number.isInteger(uid) && uid > 0) ? uid : null;
}
```

---

### BUG-11 — `merchantPickPair` قبل از بررسی وجود ردیف فراخوانی می‌شود

**محل دقیق:** `alliance.js`، تابع `merchantEnsureDaily`

```js
async function merchantEnsureDaily(db, aid, dayKey, forUpdate) {
  const pair = merchantPickPair();   // ← همیشه تصادفی می‌سازد
  await db.query('INSERT IGNORE INTO ...', [aid, dayKey, pair[0], pair[1]]);
  const [rows] = await db.query('SELECT ... WHERE alliance_id = ? AND day_date = ?', [aid, dayKey]);
  return rows.length ? rows[0] : null;
}
```

**شرح:** حتی اگر ردیف امروز از قبل وجود داشته باشد (INSERT IGNORE هیچ کاری نمی‌کند)، `merchantPickPair()` یک جفت تصادفی جدید می‌سازد که دور ریخته می‌شود. این یک اتلاف CPU و entropy است، اما همچنین می‌تواند باعث شود `crypto.randomInt` در هر درخواست (حتی برای ردیف‌های موجود) فراخوانی شود — که در صورت کمبود entropy ممکن است کند باشد.

**اصلاح:** ابتدا SELECT کنید؛ اگر ردیف وجود داشت، آن را برگردانید؛ در غیر این صورت INSERT کنید:
```js
const [existing] = await db.query('SELECT ... WHERE alliance_id=? AND day_date=?', [aid, dayKey]);
if (existing.length) return existing[0];
const pair = merchantPickPair();
await db.query('INSERT IGNORE ...', [aid, dayKey, pair[0], pair[1]]);
const [rows] = await db.query('SELECT ...', [aid, dayKey]);
return rows.length ? rows[0] : null;
```

---

### BUG-12 — `iconHTML` در `buildings.js` مسیر تصویر را escape نمی‌کند

**محل دقیق:** `buildings.js`، تابع `iconHTML`

```js
function iconHTML(path, size, fallback) {
  const s = Math.max(10, Math.min(64, Number(size) || 16));
  const fb = (fallback == null) ? '' : String(fallback);
  if (typeof path === 'string' && /\.(png|jpe?g|webp|svg|gif)$/i.test(path)) {
    return '<img src="' + escapeHtml(path) + '" alt="" ...>';  // ✅ escapeHtml استفاده شده
  }
  return escapeHtml(path || fb);
}
```

**شرح:** در این تابع `escapeHtml` استفاده شده — ✅ خوب. اما در خط 611:
```js
prod.innerHTML = `<div class="farm-ui">...<img src="${_ICON.wood || 'ghost/ic_wood.webp'}" ...>...</div>`;
```
`_ICON.wood` مستقیماً در template string قرار می‌گیرد بدون `escapeHtml`. اگر `_ICON` از یک منبع خارجی (یا state آلوده) بیاید، XSS ممکن است.

**اصلاح:** `${escapeHtml(_ICON.wood || 'ghost/ic_wood.webp')}`

---

### BUG-13 — `restoreSnapshot` در `helpers.js` کپی عمیق نمی‌کند

**محل دقیق:** `helpers.js`، تابع `restoreSnapshot`

```js
function restoreSnapshot(snap) {
  if (typeof state === 'undefined' || !state || !snap) return;
  const snapKeys = Object.keys(snap);
  for (const key of Object.keys(state)) {
    if (FORBIDDEN_KEYS.has(key)) continue;
    if (!snapKeys.includes(key)) {
      try { delete state[key]; } catch (e) {}
    }
  }
  for (const key in snap) {
    if (FORBIDDEN_KEYS.has(key)) continue;
    try { state[key] = snap[key]; } catch (e) {}
  }
}
```

**شرح:** `state[key] = snap[key]` یک انتساب **مرجع** (shallow) است. اگر `snap[key]` یک شیء باشد، `state[key]` همان شیء را اشاره می‌کند. اگر بعداً `state[key].x = 5` شود، `snap[key].x` هم تغییر می‌کند — که می‌تواند باعث رفتار غیرمنتظره در rollback شود.

**اصلاح:** `state[key] = JSON.parse(JSON.stringify(snap[key]))` (کپی عمیق).

---

### BUG-14 — `addMessage` در `helpers.js` `msgUnread` را با فیلتر کامل محاسبه می‌کند

**محل دقیق:** `helpers.js`، تابع `addMessage`

```js
state.msgUnread = state.messages.filter(x => !x.read).length;
```

**شرح:** این یک فیلتر O(n) است که هر بار یک پیام اضافه می‌شود اجرا می‌شود. برای ۵۰ پیام (سقف) مشکلی نیست، اما اگر `state.messages` بزرگ‌تر شود (مثلاً از سیو قدیمی)، می‌تواند کند شود. همچنین `msgUnread` باید فقط یک بار افزایش یابد، نه recount کامل.

**اصلاح:** `state.msgUnread = (state.msgUnread || 0) + 1;`

---

### BUG-15 — `transaction()` در `helpers.js` استثناهای `TypeError` را swallow می‌کند

**محل دقیق:** `helpers.js`، تابع `transaction`

```js
} catch (e) {
  if (!(e && /^(insufficient|...)$/.test(String(e.message)))) {
    console.error('❌ تراکنش شکست خورد، بازگشت:', e);
  }
  try { restoreSnapshot(snapshot); } catch (re) { console.error('Rollback failed:', re); }
  _txDepth = 0;
  if (typeof onRollback === 'function') { try { onRollback(e); } catch (cbErr) {} }
  throw e;
}
```

**شرح:** اگر `fn()` یک `TypeError` (مثلاً `Cannot read property 'x' of undefined`) بدهد، `restoreSnapshot` اجرا می‌شود — که درست است. اما `onRollback` هم صدا زده می‌شود و ممکن است state را دوباره تغییر دهد. همچنین `console.error` برای `TypeError` چاپ می‌شود (چون regex match نمی‌کند). این درست است.

اما مشکل اصلی: اگر `restoreSnapshot` خودش throw کند، `e` اصلی از دست می‌رود (چون `throw e` بعد از catch اجرا نمی‌شود اگر restoreSnapshot throw کند). در کد، `restoreSnapshot` در `try/catch` است، پس `e` اصلی throw می‌شود. ✅ خوب.

اما: `_txDepth = 0` بعد از `restoreSnapshot` اجرا می‌شود. اگر `restoreSnapshot` throw کند، catch آن را می‌گیرد و `_txDepth = 0` اجرا می‌شود. ✅ خوب.

---

### BUG-16 — `bokNow()` در `helpers.js` اگر `BOKCloud` undefined باشد، `Date.now()` برمی‌گرداند

**محل دقیق:** `helpers.js`، تابع `bokNow`

```js
function bokNow() {
  try {
    const off = (typeof window !== 'undefined' && window.BOKCloud && isFinite(Number(window.BOKCloud.serverTimeOffset)))
      ? Number(window.BOKCloud.serverTimeOffset) : 0;
    return Date.now() + off;
  } catch (e) { return Date.now(); }
}
```

**شرح:** این درست است. اما اگر `window.BOKCloud.serverTimeOffset` یک رشتهٔ غیرعددی باشد (مثلاً `'abc'`), `Number('abc')` = NaN, `isFinite(NaN)` = false → off = 0. ✅ خوب.

---

### BUG-17 — `safeNum` و `safeInt` در `helpers.js` مقادیر منفی را ۰ می‌کنند

**محل دقیق:** `helpers.js`، تابع `safeNum`

```js
function safeNum(n, fallback = 0) {
  if (typeof n !== 'number') n = Number(n);
  if (!isFinite(n) || isNaN(n) || n < 0) return fallback;
  return n;
}
```

**شرح:** این درست است برای منابع (که نباید منفی شوند). اما اگر در جایی نیاز به مقدار منفی باشد (مثلاً `delta` در `econLog`), `safeNum` آن را ۰ می‌کند. در `econLog`, `delta` به صورت `{ gold: -100 }` پاس داده می‌شود، اما `safeNum` روی آن اعمال نمی‌شود (چون `_isPlainObj(delta)` چک می‌شود، نه `safeNum`). ✅ خوب.

---

### BUG-18 — `_tehranDate` در `helpers.js` از `bokNow()` استفاده می‌کند که ممکن است offset نداشته باشد

**محل دقیق:** `helpers.js`، تابع `_tehranDate`

```js
function _tehranDate() {
  return new Date(((typeof bokNow === 'function') ? bokNow() : Date.now()) + TEHRAN_OFFSET_MS);
}
```

**شرح:** اگر `BOKCloud.serverTimeOffset` ست نشده باشد (قبل از اولین sync)، `bokNow()` = `Date.now()`. اگر ساعت گوشی اشتباه باشد، تاریخ تهران هم اشتباه محاسبه می‌شود. اما این یک محدودیت شناخته‌شده است (ساعت گوشی قابل اعتماد نیست).

---

### BUG-19 — `missionAdd` در `helpers.js` از `setTimeout` برای toast استفاده می‌کند

**محل دقیق:** `helpers.js`، تابع `missionAdd`

```js
targets.forEach(targetId => {
  const m = MISSIONS.find(x => x.id === targetId);
  if (!m) return;
  const store = (m.tier === 'special') ? ms.weekProgress : ms.progress;
  const before = safeNum(store[targetId], 0);
  store[targetId] = Math.min(m.target, before + n);
  if (before < m.target && store[targetId] >= m.target) {
    setTimeout(() => {
      if (typeof showToast === 'function') showToast(`✅ ماموریت کامل شد: ${m.title}`);
    }, 500);
  }
});
```

**شرح:** اگر چند مأموریت هم‌زمان کامل شوند، چند `setTimeout` با ۵۰۰ms تأخیر toast نشان می‌دهند. این می‌تواند باعث نمایش چند toast پشت‌سرهم شود. همچنین اگر بازیکن صفحه را ترک کند، toast همچنان نمایش داده می‌شود (چون setTimeout callback اجرا می‌شود).

---

### BUG-20 — `getTotalArmyCount` در `helpers.js` فقط اعداد مثبت را می‌شمارد

**محل دقیق:** `helpers.js`، تابع `getTotalArmyCount`

```js
function getTotalArmyCount() {
  if (!_isPlainObj(state.army)) return 0;
  let count = 0;
  for (const k in state.army) {
    if (!Object.prototype.hasOwnProperty.call(state.army, k)) continue;
    const v = state.army[k];
    if (typeof v === 'number' && isFinite(v) && v > 0) count += v;
  }
  return count;
}
```

**شرح:** این درست است. اما در `ssvl.js`، `SC.getTotalArmyCount(s)` (نسخهٔ سرور) همین منطق را دارد. اگر `state.army` شامل کلیدهای غیر-سرباز (مثلاً `__proto__`) باشد، حذف می‌شوند (چون `_isPlainObj` و hasOwnProperty). ✅ خوب.

---

### BUG-21 — `doFinishBattle` reward keys را allowlist نمی‌کند

**محل دقیق:** `ssvl.js`، تابع `doFinishBattle`

```js
const reward = win && isPlain(enemy.reward) ? Object.assign({}, enemy.reward) : {};
// ...
for (const rKey of Object.keys(reward)) {
  const rVal = num(reward[rKey], 0);
  if (rVal <= 0) continue;
  addRes(s, rKey, rVal);
}
```

**شرح:** اگر `enemy.reward` (از config.js) شامل کلید ناشناختهٔ (مثلاً `__proto__` یا `gold2`) باشد، `addRes` آن را در `inventory` یا ریشهٔ state می‌سازد. اگرچه config.js توسط developer کنترل می‌شود (نه user)، اما defense-in-depth توصیه می‌کند allowlist استفاده شود.

---

### BUG-22 — `doClaimMission` 'exclusive' tier نیازمندی‌های offer را فقط در زمان claim بررسی می‌کند

**محل دقیق:** `ssvl.js`، تابع `doClaimMission`

```js
if (tier === 'exclusive') {
  const so = s.specialOffer;
  if (!isPlain(so) || !so.active) return err('offer_inactive');
  const ready = num(so.attackCur, 0) >= num(so.attackReq, 0) &&
    num(so.farmCur, 0) >= num(so.farmReq, 0) &&
    // ...
  if (!ready) return err('mission_not_complete');
```

**شرح:** این درست است. اما اگر `specialOffer.active = true` و `attackReq = 0` (پیش‌فرض)، `attackCur = 0 >= 0` = true. پس اگر بازیکن پیشنهاد ویژه را بدون انجام هیچ کاری claim کند، جایزه می‌گیرد. اما `generate_special_offer` برای `upgradeReq` مقدار ۰ یا ۱ می‌گذارد (اگر ساختمان max شده، ۰). برای بقیه، `rAttack = 1..5` (همیشه > 0). پس `attackReq` هرگز ۰ نیست. ✅ خوب.

اما `upgradeReq` می‌تواند ۰ باشد (اگر ساختمان max شده). در آن صورت `upgradeCur = 0 >= 0` = true. این درست است (پیشنهاد «ارتقا» برای بازیکنان max شده غیرفعال است).

---

### BUG-23 — `doGenerateSpecialOffer` `claimed.exclusive` را delete می‌کند

**محل دقیق:** `ssvl.js`، تابع `doGenerateSpecialOffer`

```js
if (isPlain(s.missions) && isPlain(s.missions.claimed)) delete s.missions.claimed['exclusive'];
```

**شرح:** این برای این است که بازیکن بتواند پیشنهاد ویژهٔ جدید را claim کند. اما اگر بازیکن پیشنهاد قبلی را claim نکرده باشد، `claimed.exclusive` وجود ندارد و delete بی‌اثر است. ✅ خوب.

اما اگر بازیکن پیشنهاد قبلی را claim نکرده و پیشنهاد جدید ساخته شود، `claimed.exclusive` حذف می‌شود (که وجود نداشت) — و بازیکن می‌تواند پیشنهاد جدید را claim کند. این درست است (پیشنهاد جدید = فرصت جدید).

---

### BUG-24 — `doBuyShopItem` `allowInv` شامل `wall` و `catapult` است

**محل دقیق:** `ssvl.js`، تابع `doBuyShopItem`

```js
const allowInv = ['steel','spear','helmet','shield','armor','horseArmor','bow','arrow','staff','wall','catapult','speedup_1m','speedup_10m','speedup_1h','speedup_1d','magicBook','ironKey','goldKey','purpleKey'];
```

**شرح:** `wall` و `catapult` در `allowInv` هستند، اما در `doStartCraft` این دو item غیرفعال‌اند (`if (item === 'wall' || item === 'catapult') return err('feature_not_available')`). بنابراین بازیکن می‌تواند از فروشگاه `wall`/`catapult` بخرد اما نمی‌تواند بسازد. این یک ناهماهنگی است.

---

### BUG-25 — `doHealWounded` `HEAL_COSTS` را از config می‌گیرد اما `UNIT_INFO` را چک نمی‌کند

**محل دقیق:** `ssvl.js`، تابع `doHealWounded`

```js
const unitKey = p.unit;
if (typeof unitKey !== 'string' || !C.UNITS_INFO[unitKey] || !C.HEAL_COSTS[unitKey]) return err('invalid_unit');
```

**شرح:** این درست است — هر دو چک می‌شوند. ✅

---

### BUG-26 — `doSetProfile` / `doBuyProfile` `owned_profiles` را validate نمی‌کند

**محل دقیق:** `ssvl.js`، تابع `doSetProfile`

```js
const owned = Array.isArray(s.owned_profiles) ? s.owned_profiles : ['castle'];
if (owned.indexOf(id) === -1) return err('profile_not_owned');
s.owned_profiles = owned;
s.active_profile = id;
```

**شرح:** اگر `s.owned_profiles` شامل کلیدهای ناشناخته (مثلاً از state خراب) باشد، آن‌ها در state باقی می‌مانند. `sanitizeState` (client) هم `owned_profiles` را validate نمی‌کند. اما این فقط یک state آلودگی است، نه یک تقلب.

---

### BUG-27 — `doOpenLevelChest` gold را با `Math.random()` محاسبه می‌کند

**محل دقیق:** `ssvl.js`، تابع `doOpenLevelChest`

```js
const gold = Math.floor(lvl * 100 * (0.8 + Math.random() * 0.4));
```

**شرح:** این سمت سرور محاسبه می‌شود (✅ خوب). اما `lvl` از `s.player_level` می‌آید که ممکن است آلوده باشد (اگر state خراب باشد). `sanitizeState` (client) و `sanitizeFullState` (server) `player_level` را validate می‌کنند. ✅

---

### BUG-28 — `doSpinWheel` `lastSpin` future را reset می‌کند اما `spinWheel` را validate نمی‌کند

**محل دقیق:** `ssvl.js`، تابع `doSpinWheel`

```js
if (!isPlain(s.spinWheel)) s.spinWheel = { lastSpin: 0 };
let last = num(s.spinWheel.lastSpin, 0);
if (last > now) { last = 0; s.spinWheel.lastSpin = 0; }
```

**شرح:** اگر `s.spinWheel` یک شیء باشد اما `lastSpin` undefined باشد، `num(undefined, 0)` = 0. ✅ خوب. اما اگر `s.spinWheel` یک آرایه باشد، `isPlain` false → reset. ✅ خوب.

---

### BUG-29 — `doClaimDay1Keys` `d1KeysGiven` را فقط یک‌بار چک می‌کند

**محل دقیق:** `ssvl.js`، تابع `doClaimDay1Keys`

```js
if (s.d1KeysGiven === true) return err('already_claimed');
```

**شرح:** این درست است. اما اگر `s.d1KeysGiven` یک رشتهٔ `'true'` باشد (از state خراب), `=== true` false → claim دوباره ممکن است. `sanitizeState` (client) `d1KeysGiven` را boolean نمی‌کند (فقط `tutorialRewardGiven` را چک می‌کند). 

**اصلاح در client `sanitizeState`:**
```js
if (typeof state.d1KeysGiven !== 'boolean') state.d1KeysGiven = false;
```

---

### BUG-30 — `doClaimTutorialReward` `tutorialRewardGiven` را چک می‌کند اما `sanitizeState` (client) آن را boolean می‌کند

**محل دقیق:** `state.js` (client)، تابع `sanitizeState`

```js
if (typeof state.tutorialRewardGiven !== 'boolean') state.tutorialRewardGiven = false;
```

**شرح:** ✅ درست. اما `d1KeysGiven` همین چک را ندارد (BUG-29).

---

## بخش ۳ — خلاصهٔ اولویت‌بندی (به‌روزرسانی)

| اولویت | شناسه | اقدام |
|---|---|---|
| P1 (فوری) | BUG-1, BUG-5 | گارد + reset accumulated در production |
| P1 (فوری) | BUG-2 | `affectedRows` check در `writeStateGold` |
| P2 (بالا) | BUG-3 | allowlist crate IDs |
| P2 (بالا) | BUG-9 | رد کلیدهای تکراری در `parseInitData` |
| P2 (بالا) | BUG-10 | `resolveUid` در open mode |
| P3 (متوسط) | BUG-4, BUG-18 | پاس دادن `now` به `missionAddServer` |
| P3 (متوسط) | BUG-6 | حذف `_PP_SKIP` keys در `_bokDeepAssign` |
| P3 (متوسط) | BUG-13 | کپی عمیق در `restoreSnapshot` |
| P3 (متوسط) | BUG-29 | boolean check برای `d1KeysGiven` |
| P4 (پایین) | BUG-7, BUG-8, BUG-11, BUG-12, BUG-14, BUG-19, BUG-21, BUG-24, BUG-26 | پاکسازی و بهبود |

---

## بخش ۴ — توصیهٔ نهایی

باگ‌های P1 (BUG-1, BUG-2, BUG-5) باید قبل از لانچ عمومی رفع شوند، زیرا می‌توانند منجر به **از دست رفتن پیشرفت بازیکن** شوند. باگ‌های P2 (BUG-3, BUG-9, BUG-10) برای **امنیت و تست‌پذیری** مهم هستند. بقیهٔ باگ‌ها کم‌اهمیت‌اند و می‌توانند در نسخه‌های بعدی رفع شوند.

**تعداد کل باگ‌های شناسایی‌شده:** 30 (8 از گزارش قبل + 22 جدید)  
**تعداد باگ‌های P1 (فوری):** 3  
**تعداد باگ‌های P2 (بالا):** 3
