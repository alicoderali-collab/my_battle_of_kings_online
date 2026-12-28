# تحلیل عمیق سه مخزن «API رایگان Claude»

**تاریخ تحلیل:** 2026-12-28  
**مخازن:** galaxyapi/claude-3 · atharvotech/FreeDeepseekAPI-EN · jwadow/kiro-gateway

---

## ۱. galaxyapi/claude-3

**لینک:** https://github.com/galaxyapi/claude-3  
** ZIP:** https://github.com/galaxyapi/claude-3/archive/refs/heads/main.zip

### خلاصه
- **نوع:** فقط README (هیچ کدی در مخزن نیست — ۱ فایل).
- **معماری:** سرویس hosted (third-party) روی Render: `https://galaxyapi.onrender.com`
- **مدل:** فقط `claude-3-haiku-20240307`
- **API Key:** نیاز به «Galaxy API Key» از Discord آن‌ها (رایگان، اما نیاز به join Discord).

### نحوهٔ استفاده
```bash
curl https://galaxyapi.onrender.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GALAXYAI_API_KEY" \
  -d '{"model":"claude-3-haiku-20240307","messages":[{"role":"user","content":"Hello!"}]}'
```

### ⚠️ هشدارهای حریم خصوصی / امنیت
- **کدی برای خود-host نیست** — پروکسی آن‌هاست؛ تمام پرامپت‌های شما از سرور آن‌ها عبور می‌کند.
- کلید API را از Discord دریافت می‌کنید (هویت شما به آن‌ها مرتبط می‌شود).
- سرویس روی Render (free tier) است → ممکن است کند/خاموش شود.
- نقض ToS Anthropic احتمالی (reverse proxy).

### ارزیابی
- **مناسب برای:** تست سریع، roleplay، پروژه‌های شخصی کوچک.
- **نامناسب برای:** دادهٔ حساس، production، SLA.

---

## ۲. atharvotech/FreeDeepseekAPI-EN

**لینک:** https://github.com/atharvotech/FreeDeepseekAPI-EN  
**ZIP:** https://github.com/atharvotech/FreeDeepseekAPI-EN/archive/refs/heads/main.zip

### خلاصه
- **نوع:** self-hosted Node.js proxy برای **DeepSeek Web** (نه Claude مستقیم).
- **معماری:** OpenAI-compatible local server روی `127.0.0.1:9655`.
- **مدل:** DeepSeek (chat.deepseek.com) — از طریق reverse-engineering session web.
- **مجوز:** MIT.
- **Node:** ≥18.

### نحوهٔ استفاده
```bash
git clone https://github.com/atharvotech/FreeDeepseekAPI-EN.git
cd FreeDeepseekAPI-EN
npm install

# احراز هویت DeepSeek (Chrome login)
npm run auth
# یا: node scripts/deepseek_chrome_auth.js

# اجرا
npm start   # یا: node server.js
```

**استفاده با OpenAI client:**
```bash
curl http://127.0.0.1:9655/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-chat","messages":[{"role":"user","content":"Hello"}]}'
```

**اتصال به Claude Code CLI:** در config Claude Code، base URL را به `http://127.0.0.1:9655/v1` تغییر دهید و model را DeepSeek بگذارید.

### ⚠️ هشدارهای حریم خصوصی / امنیت
- Reverse-engineering DeepSeek web → نقض ToS DeepSeek. ریسک ban حساب DeepSeek.
- Auth از طریق Chrome session → cookie/session شما در فایل محلی ذخیره می‌شود. اگر فایل leak شود، حساب شما در خطر است.
- فقط localhost (127.0.0.1) → از خارج شبکهٔ محلی قابل دسترس نیست (خوب برای privacy).
- داده‌ها از طریق سرور DeepSeek عبور می‌کنند (پرامپت‌های شما به DeepSeek می‌رود، نه Anthropic).

### ارزیابی
- **مناسب برای:** استفادهٔ شخصی از DeepSeek در Claude Code / OpenAI clients.
- **نامناسب برای:** دادهٔ حساس، production، محیط shared.

---

## ۳. jwadow/kiro-gateway

**لینک:** https://github.com/jwadow/kiro-gateway  
**ZIP:** https://github.com/jwadow/kiro-gateway/archive/refs/heads/main.zip

### خلاصه
- **نوع:** self-hosted Python (FastAPI) gateway برای **Kiro API** (Amazon Q Developer / AWS CodeWhisperer).
- **مدل‌ها (free tier):** Claude Sonnet 4.5, Claude Haiku 4.5, Claude Sonnet 4, DeepSeek-V3.2, MiniMax M2.5/M2.1, GLM-5, Qwen3-Coder-Next.
- **مجوز:** AGPL v3.
- **Python:** ≥3.10.

### نحوهٔ استفاده
```bash
git clone https://github.com/jwadow/kiro-gateway.git
cd kiro-gateway
pip install -r requirements.txt

# کپی و ویرایش config
cp .env.example .env
# در .env: KIRO_CREDS_FILE و PROXY_API_KEY را ست کنید

python main.py
# یا: python main.py --port 9000
# سرور: http://localhost:8000
```

**احراز هویت (یکی از روش‌ها):**
1. **Kiro IDE** logged in → `~/.aws/sso/cache/kiro-auth-token.json`
2. **AWS SSO (kiro-cli)** → SSO cache file
3. **Direct refresh token** در `.env`

**استفاده:**
```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Authorization: Bearer my-super-secret-password-123" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-sonnet-4-5","messages":[{"role":"user","content":"Hello"}]}'
```

**قابلیت‌ها:** OpenAI + Anthropic compatible, streaming SSE, tool calling, vision, web search, multi-account failover, extended thinking.

### ⚠️ هشدارهای حریم خصوصی / امنیت
- از **Kiro/AWS CodeWhisperer** (Amazon) استفاده می‌کند — پرامپت‌های شما به AWS می‌رود.
- **AGPL v3** → اگر modify/deploy کنید، باید source را منتشر کنید.
- Claude Opus 4.5 از free tier حذف شده (Jan 2026) — فقط paid tiers.
- Credentials (refresh token) در فایل محلی ذخیره می‌شود → امنیت فایل مهم است.
- AWS ToS را بررسی کنید (استفادهٔ شخصی معمولاً OK، استفادهٔ تجاری نیاز به بررسی).

### ارزیابی
- **مناسب برای:** کاربرانی که Kiro/Amazon Q دارند و می‌خواهند Claude models را در Claude Code/Cursor/etc. استفاده کنند.
- **نامناسب برای:** دادهٔ حساس، محیط enterprise بدون بررسی ToS.

---

## مقایسهٔ سه مخزن

| معیار | galaxyapi/claude-3 | FreeDeepseekAPI-EN | kiro-gateway |
|-------|-------------------|-------------------|--------------|
| Self-hosted | ❌ (سرویس third-party) | ✅ (localhost) | ✅ (localhost) |
| مدل‌های Claude | claude-3-haiku | ❌ (DeepSeek) | Sonnet 4.5, Haiku 4.5, Sonnet 4 |
| نیاز به account | Galaxy API Key (Discord) | DeepSeek web session | Kiro/AWS account |
| هزینه | رایگان (اما third-party) | رایگان (reverse-eng) | رایگان (Kiro free tier) |
| حریم خصوصی | ⚠️ پرامپت‌ها به سرور آن‌ها | ⚠️ پرامپت‌ها به DeepSeek | ⚠️ پرامپت‌ها به AWS |
| مجوز | نامشخص | MIT | AGPL v3 |
| ToS risk | بالا | بالا (DeepSeek) | متوسط (AWS) |

## توصیهٔ نهایی
- **کم‌ریسک‌ترین برای privacy:** `kiro-gateway` (self-hosted, localhost, AGPL) — اما نیاز به Kiro account.
- **ساده‌ترین برای تست:** `galaxyapi/claude-3` — اما third-party و ناپایدار.
- **برای DeepSeek (نه Claude):** `FreeDeepseekAPI-EN` — self-hosted، اما reverse-engineering.

**هیچ‌کدام «API رایگان Claude» واقعی نیستند** — همه یا از subscription استفاده می‌کنند یا reverse-engineering. برای production، Anthropic API مستقیم یا AWS Bedrock توصیه می‌شود.

---

*تحلیل بر اساس README و فایل‌های موجود در مخازن (clone شده در /tmp/scratchpad/repos). هیچ API key یا secret استخراج نشده است.*
