QORBOBO SOVG'ASI — BOT + MINI APP (Render Web Service)

BU VERSIYADA MINI APP BOT BILAN BIR SERVERDA ISHLAYDI.
Alohida statik hosting yoki qo'lda WEBAPP_URL kiritish shart emas:
Render RENDER_EXTERNAL_URL qiymatidan /app manzili avtomatik tuziladi.

1. ZIP faylni oching va ichidagi qorbobo_sovgasi papkasi fayllarini GitHub repository'ga yuklang.
2. Render'da NEW + > Web Service tanlang (Background Worker EMAS).
3. GitHub repository'ni ulang.
4. Build Command: pip install -r requirements.txt
5. Start Command: python bot.py
6. Environment Variables:
   BOT_TOKEN = BotFather bergan yangi token
   CHANNELS = @Quvonch_mumin616
   CHANNEL_URL = https://t.me/Quvonch_mumin616
   PORT = 10000
7. Deploy tugashini kuting. Render bergan HTTPS manzilni ochib tekshiring:
   https://SIZNING-SERVICE.onrender.com/health
   javobda {"status":"ok"...} chiqishi kerak.
8. Mini App manzili:
   https://SIZNING-SERVICE.onrender.com/app
9. Telegram botga qaytib /start yoki /menu yuboring.
   Menyuda 🎮 Mini App tugmasi ko'rinishi kerak.

MUHIM:
- Eski Background Worker o'rniga yangi Web Service yarating. Render service turini odatda
  mavjud Worker ichida almashtirib bo'lmaydi.
- BOT_TOKEN'ni GitHub'ga yozmang. Faqat Render Environment Variables ichiga kiriting.
- Oldin oshkor bo'lgan tokenni BotFather orqali bekor qilib, yangisini ishlating.
- Bot @Quvonch_mumin616 kanalida administrator bo'lishi kerak.
- Render'da WEBAPP_URL qo'lda kiritilmasa ham, Web Service uchun berilgan
  RENDER_EXTERNAL_URL asosida Mini App manzili avtomatik hosil qilinadi.
- Agar avvalgi Worker ham ishlayotgan bo'lsa, yangi Web Service ishga tushib tekshirilgach,
  eski Worker'ni to'xtating. Bir xil token bilan ikki polling nusxasi ishlamasin.

Mini App sahifasi: /app
Server tekshirish: /health

MINI APP YANGILANISHI:
- 10 savolli Archa sari o'yini qo'shildi.
- Har bir to'g'ri javobda do'st 1 pog'ona yuqoriga chiqadi.
- Qorbobo archa atrofida aylanadi va to'g'ri javobdan so'ng sovg'a qoldiradi.
- Natija 10 savol yakunida ko'rsatiladi.
