# Telegram bot — Render uchun

## Render sozlamalari
- Service type: **Web Service**
- Runtime: **Python**
- Build Command: `pip install -r requirements.txt`
- Start Command: `python main.py`

## Environment Variables
- `BOT_TOKEN` — BotFather bergan yangi Telegram bot tokeni
- `PORT` — Render avtomatik belgilaydi. Odatda bu o'zgaruvchini qo'lda qo'shish shart emas.

## UptimeRobot
Monitoring URL sifatida Render bergan `https://...onrender.com/health` manzilini kiriting.
HTTP method: GET. Kutiladigan javob: HTTP 200.

Bot Telegram bilan polling orqali ishlaydi; `/` va `/health` manzillari esa health-check uchun javob qaytaradi.
