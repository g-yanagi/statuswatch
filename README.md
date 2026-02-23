# StatusWatch

Claude Code のタスク完了・入力待ち・権限確認を Slack に通知する仕組み。

## 背景

Claude Code をターミナル（Ghostty + Zellij）で使っていると、タスクが終わったことや権限確認の入力待ちに気づけない問題があった。

## 紆余曲折

### 1. Zellij タブ名を変える（断念）

最初のアプローチは Claude Code の hooks で Zellij のタブ名を `⏳ input waiting` に変え、ユーザーが入力したら `claude` に戻す方法だった。

- `Notification` / `Stop` → `notify.sh` でタブ名を変更
- `UserPromptSubmit` → `clear-notify.sh` でタブ名をリセット

**問題**: フックはサブプロセスとして実行されるため、`$ZELLIJ_SESSION_NAME` や `$ZELLIJ_PANE_ID` が Claude Code 起動時の古い値のまま。`zellij list-sessions -s | head -1` で動的に取得しても、正しいタブを操作できなかった。

### 2. ファイル監視 + タブリネーム（却下）

フックからはステータスファイルに書き込むだけにして、Zellij 内で常駐する watcher スクリプトが監視・タブ名変更する案。Zellij 内で起動すれば正しい環境変数を持てるので問題は回避できるが、常駐プロセスの管理が面倒。

### 3. osascript で macOS 通知のみ（一時採用）

Zellij のタブ操作を諦め、`osascript` で macOS 通知センターに表示する方法。ローカルでは動作するが、リモートホストからは通知できない。

### 4. ntfy.sh（検討）

HTTP pub/sub 通知サービス ntfy.sh を使えばリモートからも curl 1行で通知可能。ただし外部サービスへの依存が増える。

### 5. n8n Webhook（検討）

ローカルで n8n を動かし、Webhook で受けて osascript を実行する案。リモートからも対応可能だが、n8n の常時起動が必要。

### 6. Slack Webhook（採用）

最終的に最もシンプルな方法に落ち着いた。Slack の Incoming Webhook に curl で POST するだけ。ローカルでもリモートでも同じスクリプトで動作し、Slack アプリのデスクトップ通知でプッシュされる。

### 7. 権限確認の通知が来ない問題

Slack 通知は動作したが、ツール使用の権限確認ダイアログ（「Searched for 1 pattern, read 2 files」など）では `Notification` フックが発火しないことが判明。調査の結果、`PermissionRequest` という専用フックが存在することがわかり、これを追加して解決。

## 仕組み

```
Claude Code
  └→ Stop / Notification / PermissionRequest フック発火
  └→ notify.sh
  └→ hook JSON から event, cwd を取得
  └→ hostname + project名 を付けて Slack に POST
```

| フック | 発火タイミング | メッセージ |
|---|---|---|
| Stop | 応答完了 | タスク完了 |
| Notification | AskUserQuestion 等 | 入力待ち |
| PermissionRequest | ツール使用の権限確認 | 権限確認 |

通知メッセージ例: `[macbook / statuswatch] タスク完了`

## ファイル構成

```
~/.claude/hooks/notify.sh     # Slack に通知を送るスクリプト
~/.claude/settings.json        # hooks 設定 + SLACK_WEBHOOK_URL
```

## セットアップ

### 1. Slack Incoming Webhook を作成

Slack App の Incoming Webhooks で Webhook URL を取得する。

### 2. ファイルを設置

`~/.claude/settings.json` の `env` に Webhook URL を設定:

```json
{
  "env": {
    "SLACK_WEBHOOK_URL": "https://hooks.slack.com/services/T.../B.../..."
  },
  "hooks": {
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/notify.sh",
            "timeout": 10
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/notify.sh",
            "timeout": 10
          }
        ]
      }
    ],
    "PermissionRequest": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/notify.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

`~/.claude/hooks/notify.sh` を設置して実行権限を付与:

```bash
chmod +x ~/.claude/hooks/notify.sh
```

### 3. 動作確認

```bash
curl -s -X POST "$SLACK_WEBHOOK_URL" \
  -H 'Content-Type: application/json' \
  -d '{"text":"テスト通知"}'
```

### リモートホストでの利用

同じ `notify.sh` と `settings.json` をリモートホストにも設置すれば、リモートからも Slack 通知が届く。
