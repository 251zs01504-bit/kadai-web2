# 16 TYPE — Personality Test

Flaskで作成したサーバーサイドWebアプリケーションです。16問の回答をサーバー側で集計し、4つの指標から16タイプの結果を表示します。

## ローカルでの起動

```bash
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python app.py
```

ブラウザで http://127.0.0.1:5000 を開きます。

## Renderへのデプロイ

1. このフォルダの内容をGitHubの新しいリポジトリにアップロード
2. Renderで「New」→「Web Service」を選び、GitHubリポジトリを接続
3. Build Command: `pip install -r requirements.txt`
4. Start Command: `gunicorn app:app`
5. Environment Variablesに `SECRET_KEY` を設定
6. Deployを実行すると公開URLが発行されます

## 注意
このアプリは自己理解のきっかけを提供する簡易診断であり、正式な心理検査ではありません。
