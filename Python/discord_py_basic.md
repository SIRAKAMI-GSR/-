# Discord.py 基本

## はじめに
Discord.pyは、Pythonプログラミング言語用のDiscord APIラッパーです。このライブラリを使用することで、Discordボットを簡単に作成し、管理できます。

## セットアップ
1. **Pythonをインストール**：Discord.pyはPython 3.5.3以上が必要です。公式サイトからインストーラをダウンロードし、インストールしてください。
2. **Discord.pyをインストール**：コマンドラインを開き、以下のコマンドを入力してDiscord.pyをインストールします。
   ```bash
   pip install discord.py
   ```

## 最初のボットを作成
1. **Discord開発者ポータルにアクセス**：[Discord Developer Portal](https://discord.com/developers/applications)にアクセスし、新しいアプリケーションを作成します。
2. **ボットを作成**：アプリケーションの設定で「Bot」タブを選択し、「Add Bot」をクリックしてボットを作成します。
3. **トークンを取得**：作成したボットのトークンをコピーし、��で使用します。
4. **基本的なボットコード**：以下のコードを使ってボットを作成します。
   ```python
   import discord
   from discord.ext import commands

   bot = commands.Bot(command_prefix='!')

   @bot.event
   async def on_ready():
       print(f'Logged in as {bot.user.name}')

   @bot.command()
   async def hello(ctx):
       await ctx.send('こんにちは！')

   bot.run('YOUR_BOT_TOKEN')
   ```
   `YOUR_BOT_TOKEN`の部分には、先ほどコピーしたボットのトークンを貼り付けます。
5. **ボットを実行**：上記のコードをPythonファイル(例: `bot.py`)に保存し、コマンドラインで以下のコマンドを実行します。
   ```bash
   python bot.py
   ```
6. **テスト**：Discordサーバーにボットを招待し、`!hello`と入力すると、「こんにちは！」と返答されるはずです。