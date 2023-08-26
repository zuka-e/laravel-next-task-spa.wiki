## 概要

通常Laravelを用いたデバッグ時には、[dd()](https://laravel.com/docs/10.x/helpers#method-dd)や[dump()](https://laravel.com/docs/10.x/helpers#method-dump)が便利。  
しかし、独立したフロントエンドからのAPIリクエスト時には`dd()`が使用できない。  
また、`dump()`はTelescopeから値を確認可能だが処理停止も行いたい場合には適さない。  
Xdebugを使用することでこれらの問題に対応する。

## 手順

xdebug.orgが提供するVSCodeの拡張機能で利用することを想定し[記載されたインストール手順](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug#installation)に沿って進める。  

1. DockerイメージにXdebugをインストール  
  cf. https://hub.docker.com/_/php
   ```Dockerfile
    RUN pecl install xdebug-3.2.1 \
        && docker-php-ext-enable xdebug
    ```
2. Dockerイメージに`php.ini`を構成  
    1. ホスト側で`/path/to/php.ini`を作成  
    cf. https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug#installation  
    cf. https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug#remote-host-debugging
        ```ini
        [xdebug]
        xdebug.client_host=host.docker.internal
        xdebug.mode = debug
        xdebug.start_with_request = yes
        ```
    2. Dockerイメージに追加 (コンテナ側のパスはコンテナ内で`php --ini`実行で確認可能)
        ```Dockerfile
        COPY /path/to/php.ini /usr/local/etc/php/conf.d/XXX.ini
        ```
3. `.vscode/launch.json`を構成  
    1. [PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug) VSCode拡張をインストール
    2. [VSCodeのコンフィグ生成](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations)の選択肢にPHPが追加されるので選択
    3. 上記で生成された`.vscode/launch.json`に`pathMappings`設定を追加  
        ```diff
        {
          "version": "0.2.0",
          "configurations": [
            {
              "name": "Listen for Xdebug",
              "type": "php",
              "request": "launch",
              "port": 9003,
        +     "pathMappings": {
        +        "/var/www/html/backend": "${workspaceFolder}",
        +     }
          },
        ...
        ```
4. `.devcontainer/devcontainer.json`を更新し[PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug) VSCode拡張をDevContainerにインストール  
    ```json
    {
      "customizations": {
        "vscode": {
          "extensions": [
            "xdebug.php-debug",
             ...
    ```

以上で完了。Dockerビルドを実行。

```sh
docker-compose build
```

## 動作確認

```sh
docker-compose up
```

※ 以下のメッセージが出力されるが動作に支障なし

```sh
Xdebug: [Step Debug] Could not connect to debugging client. Tried: host.docker.internal:9003 (through xdebug.client_host/xdebug.client_port).
```

1. 適当にブレークポイントを設置
2. サイドバーからデバッグメニューを開き`Listen for Xdebug`でデバッグを開始
3. フロントエンドからブレークポイントに到達するようなリクエストを送信
4. 処理が停止しVSCodeウィンドウに移動することを確認

## 備考

[Laravel SailではXdebugの機能が備わっている](https://laravel.com/docs/10.x/sail#debugging-with-xdebug)ことは認識していた。  
しかし、当時は利用場面や利用方法がそれほど理解できていなかった。  
また、現在使用している`Dockerfile`はSailのデフォルトから改変していることもあり、Sailの手順ではない方法を採用。  

今回は依存パッケージをコンテナ内のみにインストールするDevContainerを使用した環境で導入しており、`sail`コマンドを使用するような環境での動作は未確認。  


