# تحلیل عمیق سه مخزن دیگر «API رایگان Claude»

**تاریخ تحلیل:** 2026-12-28  
**مخازن:** RockChinQ/free-one-api · 12errh/zen-proxy · IngARodriguez/openapis

---

## ۱. RockChinQ/free-one-api

**لینک:** https://github.com/RockChinQ/free-one-api  
**ZIP:** https://github.com/RockChinQ/free-one-api/archive/refs/heads/main.zip

### خلاصه
- **نوع:** self-hosted Python (Quart) multi-channel reverse-engineering proxy.
- **معماری:** Web UI + REST API. پشتیبانی از ChatGPT, gpt4free, Bard, **Claude**, HuggingChat, 通义千问 و...
- **مجوز:** (بررسی LICENSE لازم است — معمولاً MIT/Apache).
- **Python:** 3.x (requirements.txt).

### نحوهٔ استفاده
```bash
git clone https://github.com/RockChinQ/free-one-api.git
cd free-one-api
pip install -r requirements.txt   # includes claude-api, g4f, revChatGPT, ...

python main.py
# Web UI + API روی پورت پیش‌فرض (معمولاً 8000)
```

**Docker:**
```bash
docker pull rockchin/free-one-api
docker run -p 8000:8000 rockchin/free-one-api
```

### ⚠️ هشدارهای حریم خصوصی / امنیت
- **Reverse-engineering** تمام کانال‌ها → نقض ToS همهٔ ارائه‌دهندگان (OpenAI, Anthropic, Google).
- `claude-api` library از session cookie Claude.ai استفاده می‌کند → cookie شما در فایل ذخیره می‌شود.
- Web UI دارد → اگر روی سرور public deploy کنید، cookieها در معرض خطر.
- ناپایدار: کانال‌ها به‌طور مکرر می‌شکنند (heartbeat auto-disable).
- نیاز به `setuptools<81` → وابستگیٔ قدیمی، ممکن است با Python جدید مشکل داشته باشد.

### ارزیابی
- **مناسب برای:** آزمایش/توسعهٔ شخصی، بررسی multi-model.
- **نامناسب برای:** production، دادهٔ حساس، استفادهٔ تجاری.

---

## ۲. 12errh/zen-proxy

**لینک:** https://github.com/12errh/zen-proxy  
**ZIP:** https://github.com/12errh/zen-proxy/archive/refs/heads/main.zip

### خلاصه
- **نوع:** self-hosted zero-dependency Node.js proxy (ESM).
- **معماری:** OpenAI + Anthropic compatible local proxy روی `127.0.0.1:8787`. Dashboard در `/`.
- **مدل‌ها:** OpenCode Zen free models (anonymous). **No account, no API key.**
- **مجوز:** MIT.
- **Node:** ≥18 (یا Bun 1.2+).

### نحوهٔ استفاده
```bash
# نصب یک‌خطی
curl -fsSL https://raw.githubusercontent.com/12errh/zen-proxy/main/install.sh | bash

# یا Windows PowerShell:
irm https://raw.githubusercontent.com/12errh/zen-proxy/main/install.ps1 | iex

# اجرا
zen-proxy          # http://127.0.0.1:8787 — dashboard at /
zen-claude         # starts proxy + runs Claude Code with free models
```

**استفاده با هر OpenAI-compatible agent:**
| Setting | Value |
|---------|-------|
| Base URL | `http://127.0.0.1:8787/v1` |
| API key | `public` |
| Model | anything from `GET /v1/models` |

```bash
curl -s http://127.0.0.1:8787/health
# {"ok":true,"upstream":"https://opencode.ai/inference/openai/v1"}
```

**Endpoints:** `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, `/v1/messages/count_tokens`, `/v1/models`. Automatic fallback on 429/5xx.

### ⚠️ هشدارهای حریم خصوصی / امنیت
- **می‌کند ترافیک را «مشابه OpenCode CLI» جلوه دهد** (reverse-engineering user-agent/headers). نقض ToS OpenCode احتمالی.
- مدل‌های رایگان OpenCode محدود هستند (نه Claude Opus).
- Zero dependencies → کد کوچک و قابل audit.
- فقط localhost → privacy خوب (پرامپت‌ها به OpenCode می‌رود، نه third-party).

### ارزیابی
- **مناسب برای:** توسعه‌دهندگانی که OpenCode دارند و می‌خواهند free models را در Claude Code/Cursor/etc. استفاده کنند.
- **کم‌ریسک‌ترین** از نظر privacy (self-hosted, zero deps, no account).

---

## ۳. IngARodriguez/openapis

**لینک:** https://github.com/IngARodriguez/openapis  
**ZIP:** https://github.com/IngARodriguez/openapis/archive/refs/heads/main.zip

### خلاصه
- **نوع:** فقط README + endpoint.txt (هیچ کدی در مخزن نیست — ۶ فایل).
- **معماری:** سرویس hosted: `https://api.openapis.online`
- **مدل‌ها:** 100+ models — Claude Opus 4.7, Sonnet 4.6, Haiku 4.5, GPT-5.5, GPT-5.4-mini, GPT-5.3-codex. **کاملاً رایگان در open beta.**
- **مجوز:** MIT.

### نحوهٔ استفاده
```bash
# OpenAI-compatible
curl https://api.openapis.online/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_KEY" \
  -d '{"model":"claude-opus-4-7","messages":[{"role":"user","content":"Hello"}]}'

# Anthropic-compatible (Claude Code CLI)
# base_url = https://api.openapis.online
```

**Claude Code CLI:**
```bash
export ANTHROPIC_BASE_URL=https://api.openapis.online
export ANTHROPIC_API_KEY=YOUR_KEY
claude
```

### ⚠️ هشدارهای حریم خصوصی / امنیت
- **کدی برای self-host نیست** — سرویس third-party hosted.
- تمام پرامپت‌ها از سرور آن‌ها عبور می‌کند → حریم خصوصی ضعیف.
- «Open beta — free» → ممکن است بعداً پولی شود یا قطع شود.
- کلید API را از آن‌ها می‌گیرید (هویت شما مرتبط می‌شود).
- نقض ToS Anthropic/OpenAI احتمالی (proxy).

### ارزیابی
- **مناسب برای:** تست سریع، دسترسی به مدل‌های جدید (Claude Opus 4.7, GPT-5.5) بدون هزینه.
- **نامناسب برای:** دادهٔ حساس، production، SLA.

---

## مقایسهٔ سه مخزن جدید

| معیار | free-one-api | zen-proxy | openapis |
|-------|-------------|-----------|----------|
| Self-hosted | ✅ | ✅ | ❌ (hosted) |
| مدل‌های Claude | Claude (via reverse-eng) | OpenCode free models | Claude Opus 4.7, Sonnet 4.6, Haiku 4.5 + GPT |
| نیاز به account | Claude.ai session cookie | ❌ بدون account | API key از آن‌ها |
| هزینه | رایگان (reverse-eng) | رایگان | رایگان (open beta) |
| حریم خصوصی | ⚠️ reverse-eng | ✅ localhost | ⚠️ third-party hosted |
| مجوز | نامشخص | MIT | MIT |
| ToS risk | بالا | متوسط | بالا |

## توصیهٔ نهایی (از بین همهٔ ۶ مخزن بررسی‌شده)

| رتبه | مخزن | دلیل |
|------|------|------|
| ۱ (کم‌ریسک‌ترین) | **zen-proxy** | self-hosted, zero deps, no account, localhost |
| ۲ | **kiro-gateway** | self-hosted, AGPL, Claude models واقعی، اما نیاز به Kiro account |
| ۳ | **openapis** | hosted، مدل‌های جدید، اما privacy ضعیف |
| ۴ | **galaxyapi/claude-3** | hosted، فقط haiku، ناپایدار |
| ۵ | **FreeDeepseekAPI-EN** | self-hosted، اما DeepSeek (نه Claude) + reverse-eng |
| ۶ | **free-one-api** | multi-channel، اما reverse-eng همهٔ ارائه‌دهندگان + ناپایدار |

**هیچ‌کدام API رایگان Claude «واقعی و قانونی» نیستند.** برای production، Anthropic API مستقیم یا AWS Bedrock/Google Vertex AI توصیه می‌شود.

---

*تحلیل بر اساس clone محلی و README. هیچ API key استخراج نشد.*
