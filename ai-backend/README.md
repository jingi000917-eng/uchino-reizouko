# 無料モニターAI接続（Ver.1.9）

未デプロイのバックエンド。Gemini APIは専用の無料プロジェクトで、Cloud Billingを有効にしない。Cloudflare WorkersもFreeを選ぶ。無料枠の上限はAI Studioで実際に確認し、上限を超えないようDAILY_TOTALを調整する。500回は保証されない。無料枠を使い切れば429で停止。有料モデルへの切り替え・自動再試行なし。

## 管理者の設定（PCのターミナル）
1. https://aistudio.google.com/apikey で無料プロジェクトのキーを作成。公開・チャットへの貼付は禁止。
2. CloudflareアカウントをFreeで作成し、このディレクトリで `npx wrangler login`、`npx wrangler deploy`（初期状態ENABLED=no）。
3. `npx wrangler secret put GEMINI_API_KEY` でキーを入力。
4. `npx wrangler secret put MONITOR_CODES` に、各人のランダムな24〜128文字の英数字・-_のコードをJSON配列で入力（最大20件）。例ではなく実際の乱数を生成する（例: Nodeのcrypto.randomBytes(24).toString('base64url')）。コードは個別に安全に渡し、公開しない。
5. 無料枠と両サービスの契約状態を確認後、ローカルのwrangler.jsoncのENABLEDをyesにし、必要に応じ上限を下げ、再デプロイ。停止はnoに変更して再デプロイ。
6. WorkerのHTTPS URLと個人用コードをアプリのAI設定に入力。商品ラベル以外の画像は送らない。Google無料APIでは内容が製品改善に使われる場合があるため、毎回の送信前に利用者に説明・同意を得る。

APIキーはブラウザに渡さない。コード単位・全体の日次上限はDurable Objectで原子的に管理（太平洋時間の日付）。失敗も枠を消費、リトライなし。CORSに加えてコードで認証。アプリ本体の招待制ではなくAIのみ。Workerは写真を保存しないがGoogleに送信する。初期20回/日、1コード10回/日。コードの共有は避け、紛失時に変更。API費用0円を保証するには必ず課金無効のプロジェクトを使用。
