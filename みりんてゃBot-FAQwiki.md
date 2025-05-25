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
→ 詳しくは[Wiki: エラー対処](#troubleshooting)

### Q. モデルがロードできません
A. `cyberagent/open-calm-3b`のダウンロードに失敗した可能性。`transformers==4.36.2`とインターネット接続を確認。

## カスタマイズ関連
### Q. キャラをクマちゃんにしたい
A. `reply_bot.py`で：
```python
BOT_NAME = "クマちゃん"
FIRST_PERSON = "ボク"
intro_lines = [f"くまっ、{BOT_NAME}だよー！"]

