import logging
import os
import requests
from http.server import HTTPServer, BaseHTTPRequestHandler
import threading
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

# 🔑 جلب المفاتيح من متغيرات البيئة بدلاً من كتابتها نصياً لحماية المشروع
TELEGRAM_TOKEN = os.getenv("TELEGRAM_TOKEN")
GEMINI_API_KEY = os.getenv("GEMINI_API_KEY")

# خادم وهمي لإبقاء الخدمة السحابية نشطة 24/7
class SimpleHTTPRequestHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Bot is active 24/7!")

def run_http_server():
    port = int(os.environ.get("PORT", 8080))
    server = HTTPServer(('0.0.0.0', port), SimpleHTTPRequestHandler)
    server.serve_forever()

threading.Thread(target=run_http_server, daemon=True).start()

logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    level=logging.INFO
)

subscribed_users = set()

def analyze_with_gemini(prompt_text):
    url = f"https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key={GEMINI_API_KEY}"
    headers = {"Content-Type": "application/json"}
    payload = {"contents": [{"parts": [{"text": prompt_text}]}]}
    try:
        response = requests.post(url, json=payload, headers=headers, timeout=30)
        data = response.json()
        if "candidates" in data and len(data["candidates"]) > 0:
            return data["candidates"][0]["content"]["parts"][0]["text"]
        return "⚠️ لم يتم استلام استجابة من محرك الذكاء الاصطناعي."
    except Exception as e:
        return f"⚠️ حدث خطأ في الاتصال: {e}"

def get_ai_sports_analysis():
    prompt = (
        "قم بتحليل أهم المباريات القادمة فقط في الرياضات التالية: كرة القدم، UFC، التنس، كرة السلة، والهوكي. "
        "لكل مباراة اذكر: اسم الفريقين/اللاعبين، التاريخ والوقت، الفائز المتوقع ونسبة الفوز الحسابية (> 90%). "
        "في النهاية، اكتب ورقة توقعات تراكمية (Accumulator Ticket) تجمع كافة الفائزين المتوقعين. "
        "نسق الإجابة بأسلوب جميل بالعربية واستخدم الإيموجي."
    )
    return analyze_with_gemini(prompt)

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    welcome_text = (
        "🤖 **مرحباً بك! البوت يعمل الآن سحابياً على مدار الساعة (24/7)!**\n\n"
        "📌 **الأوامر المتاحة:**\n"
        "🔹 `/subscribe` - تفعيل الاشتراكات والتنبيهات التلقائية.\n"
        "🔹 `/analyze` - طلب تحليل فوري للمباريات القادمة."
    )
    await update.message.reply_text(welcome_text, parse_mode='Markdown')

async def subscribe(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    subscribed_users.add(chat_id)
    await update.message.reply_text("✅ تم الاشتراك بنجاح! جاري إعداد التقرير التراكمي الأول...")
    report = get_ai_sports_analysis()
    await context.bot.send_message(chat_id=chat_id, text=report)

async def get_analysis(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("🧠 جاري استخدام الذكاء الاصطناعي لجلب وتحليل المباريات القادمة...")
    report = get_ai_sports_analysis()
    await update.message.reply_text(report)

if __name__ == '__main__':
    app = ApplicationBuilder().token(TELEGRAM_TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("subscribe", subscribe))
    app.add_handler(CommandHandler("analyze", get_analysis))
    print("🚀 البوت السحابي يعمل الآن...")
    app.run_polling()
