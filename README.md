# Googlechat Codex連携アプリの配布

[最新版のダウンロード](https://github.com/kenji-toyoda-gif/codex-chat-bridge-releases/releases/latest)

| 環境 | ダウンロードするファイル |
| --- | --- |
| Apple シリコン Mac で自分だけが使う場合の初回導入 | [Bridge-Mac-arm64-User.zip](https://github.com/kenji-toyoda-gif/codex-chat-bridge-releases/releases/latest/download/Bridge-Mac-arm64-User.zip) |
| Apple シリコン Mac の全ユーザー用 | [Bridge-Mac-arm64.zip](https://github.com/kenji-toyoda-gif/codex-chat-bridge-releases/releases/latest/download/Bridge-Mac-arm64.zip) |
| Windows x64 | [Bridge-Windows-x64.zip](https://github.com/kenji-toyoda-gif/codex-chat-bridge-releases/releases/latest/download/Bridge-Windows-x64.zip) |

ZIP 内の手順書を確認してください。導入済みの方は、アプリ左下の「更新」をご利用ください。v0.3.14 以降は GitHub へのログインなしで新版を確認できます。

## 以前の PC で更新する（v0.3.16 以降）

管理者の「送信状況」に **引き継ぎ準備済み** と出ている案件が対象です。

1. スタッフは、これまで使っていた PC でアプリ左下の **更新** を押します。
2. 再起動したアプリをそのまま開いておきます。登録情報や投稿記録を照合できた案件は、参加コードの再入力なしで Cloudflare の同期に切り替わります。Google ドライブの設定や「報告を同期」の操作は不要です。
3. 管理者は「送信状況」で各端末から届いたバージョンと再投稿結果を確認できます。通常は約1分ごとに同期します。更新しても過去の会話は再投稿されません。

照合できない場合は以前の設定を維持します。PC を交換した場合や新しいメンバーが参加する場合は、管理者から新しい参加コードを受け取ってください。

## 新しい招待制チームを使う（v0.3.15 以降）

プロジェクトごとにチームを作り、招待した人と参加状況を共有できます。参加同期には Google ドライブや GitHub、Cloudflare のアカウントは不要です。

1. 管理者とスタッフの両方でアプリを更新します。
2. 管理者はプロジェクトを保存して「チームを作成」を押します。「スタッフを追加」でメンバーを登録・保存し、各自の「参加コード」を本人だけに渡します。
3. スタッフは「参加コードで登録」から、対象の Codex プロジェクトを選んで保存します。GCB3 で始まるコードの有効期間は7日間で、登録できるのは最初の1台です。再発行すると、その人の古いコードと端末の接続が無効になります。
4. アプリが起動中に、メンバーの名簿、アプリのバージョン、再投稿の結果を自動で同期します。名簿と報告は端末で暗号化します。参加同期のために会話本文や Webhook URL を中継先に送ることはありません。

管理端末が90日間接続しないと同期先のチームは失効します。

## 共有と更新の注意点

Google Chat への招待と送信先の設定は別途必要です。自動投稿をオンにする前に、共有対象のプロジェクト・送信先・共有内容をご確認ください。参加コードや Webhook は公開しないでください。

このリポジトリでは、配布版とその更新情報を公開します。アプリは公開鍵で更新情報の署名を検証し、インストーラーの SHA-256 を照合します。これはアプリ独自の検証です。Apple の公証や Windows のコード署名は含まれません。
