# telegram-predictor-bot1
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

TOKEN = "AAFKxQfu8Uq5l1ESKirVO2OYD_Vq7obVXBw"

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Welcome to the Prediction Bot!\nUse /predict to start.")

async def predict(update: Update, context: ContextTypes.DEFAULT_TYPE):
    args = context.args
    if not args:
        await update.message.reply_text("Please provide recent results like:\n/predict color RED GREEN RED")
        return

    reds = args.count("RED")
    greens = args.count("GREEN")

    if reds > greens:
        prediction = "GREEN"
    else:
        prediction = "RED"

    await update.message.reply_text(f"Prediction based on pattern: 🔮 {prediction}\nBet Plan: ₹10 ➜ ₹20 ➜ ₹40 (if lose)")

app = ApplicationBuilder().token(TOKEN).build()
app.add_handler(CommandHandler("start", start))
app.add_handler(CommandHandler("predict", predict))
app.run_polling()
python-telegram-bot==20.3
