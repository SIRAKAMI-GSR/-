# SQLiteの基本

このドキュメントでは、SQLiteのセットアップ、データベースの作成、テーブル操作、およびクエリの使用について説明します。

## セットアップ
SQLiteは軽量なデータベースエンジンであり、特別なインストールは必要ありません。パッケージをダウンロードするか、システムに組み込まれたSQLiteバイナリを使用します。

### インストール手順
1. 公式サイトからSQLiteのバイナリをダウンロードします。
2. ダウンロードしたファイルを解凍し、実行可能ファイルを任意のディレクトリに移動します。
3. コマンドラインを開き、`sqlite3`と入力してSQLiteを起動します。

## データベースの作成
SQLiteのデータベースを作成するには、コマンドラインに以下を入力します。  
```bash
sqlite3 my_database.db
```
これにより、`my_database.db`という名前の新しいデータベースファイルが作成されます。

## テーブル操作
### テーブルの作成
新しいテーブルを作成するには、以下のSQL文を使用します。
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT NOT NULL UNIQUE
);
```

### データの挿入
テーブルにデータを挿入するには、次のように記述します。
```sql
INSERT INTO users (name, email) VALUES ('山田太郎', 'taro@example.com');
```

### データの取得
データを取得するには、次のようにします。
```sql
SELECT * FROM users;
```

## クエリの使用
SQLiteでのクエリの使用方法について説明します。
### 条件付き取得
特定の条件を満たすデータを取得するには、次のように記述します。
```sql
SELECT * FROM users WHERE name = '山田太郎';
```

### 更新と削除
データの更新や削除も簡単です。
```sql
UPDATE users SET email = 'new_email@example.com' WHERE name = '山田太郎';
DELETE FROM users WHERE name = '山田太郎';
```

## まとめ
SQLiteはシンプルでありながら強力なデータベース操作を提供します。このドキュメントを参考にして、SQLiteを効果的に活用してください。