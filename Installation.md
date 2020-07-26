# Installation

アプリケーションのインストールについてです。

[Laravel](https://readouble.com/laravel/7.x/ja/installation.html)フレームワークのドキュメントも合わせて参照してください。

# 手順

## 1. コード取得

コードをCloneもしくはDownloadして取得してください。

## 2. 依存関係をインストール

```sh
$ php composer install [--no-dev] [-o|--optimize-autoloader]
```

※ [Composer](https://getcomposer.org/)がインストールされている必要があります。

※ リポジトリにcomposer.lockがあるのでupdateコマンドではなくinstallコマンドを使います。

※ 運用環境ではno-dev、optimize-autoloaderオプションを推奨します。

## 3. 環境変数を設定

`.env.example`ファイルを参考に環境変数を設定します。`.env`ファイルを作成するか、実行環境に合わせて設定してください。

アプリケーションキー（APP_KEY）の設定には`php artisan key:generate [--show]`コマンドを利用してください。
