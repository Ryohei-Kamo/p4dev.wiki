PhpStorm セットアップ手順

ダウンロード

https://www.jetbrains.com/phpstorm/download/download-thanks.html?platform=windows
インストーラは自動的にダウンロードされる

インストール

ダウンロードしたPhpStorm-*.exeを実行する
基本的にはデフォルト設定でよいが、以下の部分は変更する

"Installation Options"で
"Download and install JRE x86 by JetBrains"チェックボックスをオンにする

"Completing PhpStorm Setup"で
"Run PhpStorm"チェックボックスをオンにする

"PhpStorm License Activation"で
"Evaluate for free"を選択して"Evaluate"

プロジェクト設定

PhpStormが起動する
"Open"でC:\Users\[ユーザー名]\vms\dmama\dmama-dev\repositry\dmama-webappを選択する

環境設定

Plugin導入

Preferences > Plugins > Browse repositories
laravel で検索して Laravel Plugin を入れる。
PHPStorm再起動。

IDEヘルパー導入

https://gist.githubusercontent.com/barryvdh/5227822/raw/2c73039cd2b11c2f90f22e829de0231dd3733d62/_ide_helper.php
上記URLから _ide_helper.php を入手してC:\Users[ユーザー名]\vms\dmama\dmama-dev\repository\dmama-webappに配置。

リモートインタプリタの設定

File > Settings から
Preferences > Langueges&Frameworks > PHP
PHP Language Level = 5.6
CLI Interpreter の [...] を押して以下の通り入力

左上の+を押して"From Docker, Vagrant, VM, Remote..."を選択

Remote

Name: mamanowa vagrant php 5.6 (任意)
SSH Credentials を選択
Host: 192.168.33.10
Port: 22
User name: vagrant
Auth type: password
Password: vagrant
Save password にチェック

General

PHP execute: /usr/bin/php (ぐるぐる矢印を押して PHP version5.6.30 と出ればOK）

Laravelプラグインインストール

"File > Settings"を選択して設定画面を開く
"Plugins"を選択し、"Browse repositories"をクリック
上部検索欄にLaravelと入力して"Laravel Plugin"を選択して"Install"
インストール完了後に"Restart PhpStorm"ボタンが出現するのでクリックする
設定画面を閉じるとダイアログが出現して再起動できる

スタイル定義のインポート

cloneしたdmama-webappリポジトリのルートに phpstorm-style.xml があるので、これをインポート。

"File > Settings"を選択して設定画面を開く
Editor > Code Style > manageボタン
Intelij IDEA code style XML を選択
phpstorm-style.xml を選択

改行の設定

ファイル末尾に改行をつけるようにします。

"File > Settings"を選択して設定画面を開く
Editor > General を開く。
Ensure line feed at file end on Save にチェックを入れる。

新規ファイルテンプレートの編集

新規ファイルに不要なコメントが入ってしまうので、テンプレートから削除しておきます。

"File > Settings"を選択して設定画面を開く
Editor > File and code templates を開く。
include タブを開く。
PHP File Header を選ぶ。
右側編集エリアの内容を削除する。

PHPUnit関連の補完が効かない場合の対応

PHPUnit_Framework_TestCase クラスが2重に定義されている状態になることがあるようです。

BaseControllerTest などから継承元をCtrl+Bなどで辿っゆき abstract class TestCase extends PHPUnit_Framework_TestCase で PHPUnit_Framework_TestCase に黄色い波線が出ているのを確認します。 PHPUnit_Framework_TestCase の定義元にジャンプしようとすると、2つの定義元のどちらに飛ぶか選択肢が出ます。

vendor/twig/twig/xxxx となっている方が不要なので、これを以下の手順で除外設定します。

"File > Settings"を選択して設定画面を開く
Directories を選択。
vendor/twig/twig/test を選択して右クリック、Excludeを選択する。
OKボタン。
