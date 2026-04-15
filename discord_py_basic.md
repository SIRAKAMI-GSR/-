# Discord.py Basics

Discord.pyはPythonでDiscordボットを作成するためのライブラリです。本書では、基本的な概念と機能を日本語で説明します。

## Intents
Discord APIでは、ボットが受け取ることのできるイベントを制御するためのIntentsが提供されています。これによって、必要な情報だけを受信し、パフォーマンスを向上させることができます。

Intentsを有効にするには、以下のように設定します：
```python
from discord.ext import commands

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix='!', intents=intents)
```

## イベントハンドラー
Discord.pyでは、特定のイベントが発生したときに呼び出される関数を「イベントハンドラー」と呼びます。

### on_ready
ボットが接続されたときに実行されます：
```python
@bot.event
async def on_ready():
    print(f'ログインしました: {bot.user}')
```

### on_message
メッセージが送信されたときに実行されます：
```python
@bot.event
async def on_message(message):
    if message.author == bot.user:
        return
    await message.channel.send('メッセージを受信しました！')
```

### on_member_join
メンバーがサーバーに参加したときに実行されます：
```python
@bot.event
async def on_member_join(member):
    print(f'{member} がサーバーに��加しました')
```

## コマンド
Discord.pyでは、ユーザーが特定のコマンドを入力するとボットがそのコマンドに応じて反応します。コマンドは以下のように定義します：

### 基本
```python
@bot.command()
async def hello(ctx):
    await ctx.send('こんにちは！')
```

### 引数
コマンドに引数を追加することも可能です：
```python
@bot.command()
async def greet(ctx, name: str):
    await ctx.send(f'こんにちは、{name}さん！')
```

### エイリアス
コマンドに別名を付けることができます：
```python
@bot.command(aliases=['hi'])
async def hello(ctx):
    await ctx.send('こんにちは！')
```

## Cogs
Cogsは、ボットの機能を分割して整理するための方法です。

### Cogの作成
```python
from discord.ext import commands

class MyCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command()
    async def ping(self, ctx):
        await ctx.send('pong')

bot.add_cog(MyCog(bot))
```

## 埋め込み (Embeds)
Discordでは、きれいなメッセージを作成するために埋め込みを使用します。
```python
from discord import Embed

@bot.command()
async def embed_example(ctx):
    embed = Embed(title='タイトル', description='説明', color=0x00ff00)
    await ctx.send(embed=embed)
```

## 権限 (Permissions)
ボットが特定のアクションを実行できるかどうかを制御するための権限が設定されます。
```python
@commands.has_permissions(administrator=True)
@bot.command()
async def admin_command(ctx):
    await ctx.send('管理者コマンドが実行されました')
```

## エラーハンドリング
エラーが発生した場合に処理を行うための方法です：
```python
@bot.event
async def on_command_error(ctx, error):
    if isinstance(error, commands.CommandNotFound):
        await ctx.send('そのコマンドは存在しません。')
```

## 実践的な例
ボットを起動するコードは以下のようになります：
```python
bot.run('YOUR_BOT_TOKEN')
```
要件に応じてボットをカスタマイズして、様々な機能を追加してみてください。