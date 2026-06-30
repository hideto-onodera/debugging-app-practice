# debugging-app-practice

## 概要
COACHTECH 教材 Tutorial 10-4「デバッグ ハンズオン演習」で作成した成果物です。
dd()、dump()、Logファサードを使い、Laravelでデバッグを行う方法を学習しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- デバッグツール（`dd()`, `dump()`, `Log` ファサード）
- Laravel Sail
- Docker
- GitHub

## 学んだこと
- dd()やdump()を使って、変数やリクエストの内容を確認する方法を学びました。
- Logファサードを使って、ログファイルに処理内容を記録する方法を学びました。
- エラーメッセージやログを確認しながら、原因を特定する流れを学びました。

## 動作確認
- プロジェクトディレクトリへ移動します。
- Laravel Sailを起動します。./vendor/bin/sail up -d
- ブラウザで http://localhost/users にアクセスします。
- ユーザー登録などを実行し、storage/logs/laravel.log にログが出力されることを確認します。
