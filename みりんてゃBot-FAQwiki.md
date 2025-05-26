# みりんてゃBot FAQ

## セットアップ関連
### Q. Pythonのバージョンは何を使えばいい？
A. Python 3.8以上推奨。`python --version`で確認。3.10がベスト！

### Q. BlueskyのアカウントやApp Passwordはどうやって作る？
A. [Bluesky](https://bsky.app)の「Settings > App Passwords」で作成。`HANDLE`は`@your_handle.bsky.social`。
→ 詳細: [Bluesky公式](https://bsky.app/support)

### Q. GitHub Secretsの設定方法は？
A. リポジトリの「Settings > Secrets and variables > Actions」で`HANDLE`, `APP_PASSWORD`, `GIST_TOKEN_REPLY`, `GIST_ID`を追加。
→ 手順: [GitHub Docs](https://docs.github.com/en/actions/security-guides/encrypted-secrets)

## エラー関連
### Q. エラー「404 Not Found」が出ました
A. `GIST_ID`や`GIST_TOKEN_REPLY`が間違ってる可能性。GistのURL（例：`https://gist.github.com/your_username/12345abcde`）の`12345abcde`を確認。

### Q. エラー「CUDA out of memory」
A. GPUメモリ不足。`torch.cuda.empty_cache()`を試すか、CPUで実行（`device_map="cpu"`）。

### Q. モデルがロードできません
A. `cyberagent/open-calm-3b`のダウンロードに失敗した可能性。`transformers==4.36.2`とインターネット接続を確認。

### Q. どんなキャラにできる？
**A:**  
クマちゃん、ツンデレ姫、忍者、ギャル、なんでもOK！  
`BOT_NAME` や `FIRST_PERSON` を変更して、`REPLY_TABLE` や `SAFE_WORDS` を調整すればキャラの雰囲気が作れるよ！

### Q. キャラをクマちゃんにしたい
A. `reply_bot.py`で：
```python
BOT_NAME = "クマちゃん"
FIRST_PERSON = "ボク"
intro_lines = [f"くまっ、{BOT_NAME}だよー！"]
```

### Q. キャラを忍者にしたい
A. `reply_bot.py`で：
```python
BOT_NAME = "忍たん"
FIRST_PERSON = "拙者"
intro_lines = [
    f"シュッ！{BOT_NAME}、参上！",
    f"忍びの{BOT_NAME}、キミを守るでござる！"
]
prompt = f"あなたは『{BOT_NAME}』、クールな忍者！一人称は『{FIRST_PERSON}』！\n「〜でござる！」「シュッ！」な口調で！"
``` 

##**ページ3: エラー対処**
# エラー対処

## エラー「ModuleNotFoundError」
- **原因**: ライブラリ未インストール。
- **解決**: `pip install -r requirements.txt`を実行。`requirements.txt`に`atproto`, `transformers==4.36.2`など記載。

## エラー「GIST_TOKEN_REPLYが見つかりません」
- **原因**: `.env`やSecretsに`GIST_TOKEN_REPLY`未設定。
- **解決**: GitHubでGistトークン生成（スコープ：`gist`）。`.env`に`GIST_TOKEN_REPLY=your_token`。

## Gistのエラーが出る！
**A:**  
- `GIST_TOKEN_REPLY` と `GIST_ID` が正しいかチェック！
- Gistが「**公開設定**」になってるか確認してね。
- `replied.json` が空でもOK！（`[]`の状態）

## リプが来ない
- **原因**: ログに「⚠️ スキップ」が出てる可能性。
- **解決**:
  1. `@your_handle`が正しいか確認。
  2. Blueskyの通知設定（「Mentions」有効）。
  3. ログで「⏭️ すでに処理済み」「メンションなし」をチェック。

---

##**ページ4: エラー対処**

## モデル変えたいんだけど？
**A:**  
`generate_reply_via_local_model` 関数の中にある `model_name`（※約400行目あたり）を変更しよう。  
例：`"meta-llama/Llama-3-8b"`  
※HuggingFaceのアクセストークンが必要だよ！

---

## 返信が変になる！
**A:**  
- `DANGER_ZONE` にNGワードを追加してみて。
- `temperature` を下げてみよう（例：`0.7`）。  
　→ ランダム性が減って、安定した返信になりやすいよ。
- ログを見て、生成されたテキストをチェック！

---

## 長時間動かすと重くなる！
**A:**  
モデルのメモリ解放を試してみよう！  
`initialize_model_and_tokenizer()` の中で以下のように設定して、定期的にリセットできるようにすると◎：

```python
model = None
tokenizer = None
