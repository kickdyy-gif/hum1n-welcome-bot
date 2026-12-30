
import os
import discord

TOKEN = os.getenv("DISCORD_TOKEN")

intents = discord.Intents.default()
intents.members = True

client = discord.Client(intents=intents)

@client.event
async def on_ready():
    print(f"Welcome Bot Online: {client.user}")

@client.event
async def on_member_join(member):
    channel = member.guild.system_channel

    if channel:
        await channel.send(
            f"🎉 Welcome {member.mention}!\n"
            "❤️ Welcome to our server!\n"
            "Enjoy your stay!"
        )

if not TOKEN:
    raise RuntimeError("DISCORD_TOKEN is missing")

client.run(TOKEN)
