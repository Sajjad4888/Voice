import telebot
import requests
import io

BOT_TOKEN = "8575848486:AAEcv2RbRuqEbPMx-6VmO0Rh-Wu8IaCKcvU"
ELEVENLABS_API_KEY = "sk_9083c648c656dfc424bce51214c18511770506b7045d536e"

bot = telebot.TeleBot(BOT_TOKEN)

@bot.message_handler(commands=['start'])
def start(message):
    bot.reply_to(message, "🎤 ভয়েস ক্লোন বটে স্বাগতম! ১০ সেকেন্ড অডিও পাঠান, আমি আপনার ভয়েস শিখবো।")

@bot.message_handler(content_types=['voice'])
def handle_voice(message):
    try:
        file_info = bot.get_file(message.voice.file_id)
        file = bot.download_file(file_info.file_path)
        
        url = "https://api.elevenlabs.io/v1/voices/add"
        headers = {"xi-api-key": ELEVENLABS_API_KEY}
        files = {
            "files": ("voice.ogg", io.BytesIO(file), "audio/ogg"),
            "name": (None, f"user_{message.from_user.id}")
        }
        
        response = requests.post(url, headers=headers, files=files)
        if response.status_code == 200:
            voice_id = response.json()["voice_id"]
            bot.reply_to(message, "✅ আপনার ভয়েস ক্লোন হয়েছে! এখন টেক্সট লিখুন, আমি আপনার ভয়েসে অডিও বানিয়ে দেবো।")
            # ইউজারের voice_id সেভ করার ব্যবস্থা এখানে যোগ করবেন
        else:
            bot.reply_to(message, "❌ ভয়েস ক্লোন হয়নি। আবার চেষ্টা করুন।")
    except Exception as e:
        bot.reply_to(message, "⚠️ সমস্যা হয়েছে, আবার চেষ্টা করুন।")

@bot.message_handler(func=lambda m: True)
def text_to_speech(message):
    bot.reply_to(message, "⏳ অডিও বানানো হচ্ছে...")
    # এখানে TTS API কল হবে (পরে যোগ করবেন)
    bot.reply_to(message, "🔧 এই ফিচার এখনও ডেভেলপ হচ্ছে। খুব শিগগিরই পাবেন!")

bot.polling()
