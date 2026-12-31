  
import asyncio  
import os  
  
from aiogram import Bot, Dispatcher  
from aiogram.filters import CommandStart  
from aiogram.types import (  
    Message,  
    InlineKeyboardMarkup,  
    InlineKeyboardButton,  
    WebAppInfo  
)  
  
TOKEN = os.environ["BOT_TOKEN"]  
APP_URL = os.environ["WEBAPP_URL"]  
  
bot = Bot(token=TOKEN)  
dp = Dispatcher()  
  
@dp.message(CommandStart())  
async def start(message: Message):  
    keyboard = InlineKeyboardMarkup(  
        inline_keyboard=[[  
            InlineKeyboardButton(  
                text="❤️ Открыть",  
                web_app=WebAppInfo(url=APP_URL)  
            )  
        ]]  
    )  
  
    await message.answer(  
        "Для тебя есть кое-что особенное ❤️",  
        reply_markup=keyboard  
    )  
  
async def main():  
    await dp.start_polling(bot)  
  
if __name__ == "__main__":  
    asyncio.run(main())  
