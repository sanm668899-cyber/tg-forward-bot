# tg-forward-bot
telegram 消息转发机器人
import telebot
import os

# 你的机器人 Token 和 TG ID
TOKEN = "8985549578:AAFlVP18irWMuwZWdMSDHBinMRJghs8FcZo"
ADMIN_ID = 5647007567

bot = telebot.TeleBot(TOKEN)

@bot.message_handler(func=lambda m: True)
def handle_msg(m):
    if m.from_user.id != ADMIN_ID:
        # 把别人发给机器人的消息转发给你
        bot.forward_message(ADMIN_ID, m.chat.id, m.id)
    else:
        # 你回复转发的消息，自动发回给对方
        if m.reply_to_message and m.reply_to_message.forward_from:
            uid = m.reply_to_message.forward_from.id
            bot.send_message(uid, m.text)

if __name__ == "__main__":
    print("✅ Bot 启动成功，现在可以用了")
    bot.infinity_polling()
