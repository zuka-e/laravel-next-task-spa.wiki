## 手順

1. <https://api.slack.com/apps> にアクセス (要ログイン)
2. `Create New App`を押下し`From scratch`を選択  
    <img src="https://user-images.githubusercontent.com/52391918/222174028-52f85eb9-4396-4de2-b49e-76882e38c9e0.jpg" width="300"  />
3. 適当なApp名(変更可)を入力しワークスペースを選択して作成
4. 作成したAppのページ (`https://api.slack.com/apps/XXX`) から Incoming Webhooks のページ (`https://api.slack.com/apps/XXX/incoming-webhooks?`) にアクセス
5. `Activate Incoming Webhooks`を`On`に変更  
    <img src="https://user-images.githubusercontent.com/52391918/222174398-7f5abc5b-947e-4974-b2b8-92415301a6e4.jpg" width="300"  />
6. `Add New Webhook to Workspace`を押下
7. 通知先として使用するチャンネルを指定して`許可する`を押下しURLを生成
8. 作成されたWebhook URLを`.env`に追加 (cf. `config/logging.php`)  
    ```env
    LOG_SLACK_WEBHOOK_URL=https://hooks.slack.com/services/XXX/YYY/ZZZ
    ```
    <img src="https://user-images.githubusercontent.com/52391918/222176319-9afc9939-6c38-46fa-a4e7-f4992fe8b650.jpg" width="300"  />
9. `config/logging.php`の`slack.level`を`error`に変更 (任意)
10. 明示的な指定(`Log::channel('slack')`)なしで(例外時にも)通知を有効にするため`default`に設定  
    `stack`(`'default' => 'stack'`)であれば`channels`に追加  
    ```diff
    'channels' => [
        'stack' => [
    -       'channels' => ['daily'],
    +       'channels' => ['daily', 'slack'],
    ```



