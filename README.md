import discord
from discord.ext import commands
import random

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix="!", intents=intents)

reply_list = [
    "speed nà=)))=)))=))",
    "slow không vậy thằng em=))=))=))",
    "war đâu",
    "cay t mà=)))=)))=)))",
    "danh dự bốc cứt t ",
    "khóc kìa=)))=)))",
    "sủa hộ bố"
]

@bot.event
async def on_message(message):
    if message.author.bot:
        return

    # bot trả lời trong server
    reply = random.choice(reply_list)
    await message.channel.send(reply)

    await bot.process_commands(message)

bot.run("BOT_TOKEN")
