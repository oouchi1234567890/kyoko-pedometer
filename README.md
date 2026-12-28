<p align="right"><strong>日本語</strong>　·　<a href="https://github.com/oouchi1234567890/kyoko-pedometer-EN">English</a></p>

<h1 align="center"><img src="docs/readme/cover.png" width="100%" alt="京子せんせいの歩数計　毎日の一歩を、安心とともに。"></h1>

<p align="center"><strong>このアプリには広告が一切ありません。<br>安心してお使いください。</strong></p>

<p align="center">
  <a href="https://github.com/oouchi1234567890/kyoko-pedometer/releases/download/v0.1.1/Kyoko-0.1.1-debug.apk"><img src="docs/readme/download-apk.png" width="320" alt="Android版のAPKをダウンロード（検証版0.1.1・約35 MB）"></a><br>
  Android 13以降に対応した動作確認用のAPKです。<br>
  <a href="#install">スマホへのインストール方法</a>　·　<a href="https://github.com/oouchi1234567890/kyoko-pedometer/releases/tag/v0.1.1">リリース情報</a>
</p>

母が歩数を確かめようとして、うっかり広告を押してしまうことがありました。散歩から帰ってきたら、今日の歩数がひと目でわかるように。そんな思いから、**京子せんせいの歩数計**を作りました。

Android 13以降の歩数センサー搭載スマートフォンで使えます。機能はすべて無料です。インストール後はアプリへのアカウント登録もインターネット接続もいりません。

## <img src="docs/readme/icons/footprints.svg" width="30" height="30" align="absmiddle" alt=""> 今日の歩数と、これまでの記録

<sub>画像を選ぶと拡大できます。検証版0.1.0をエミュレーターで撮影しました。歩数と目標は表示例です。</sub>

| 今日の歩数 | 1週間の記録 | 目標達成 |
| :---: | :---: | :---: |
| [![ホームに2,240歩、目標まであと760歩と表示した例](docs/readme/screens/home.png)](docs/readme/screens/home.png) | [![7日間の棒グラフと平均・最高歩数、日付を選べるカレンダー](docs/readme/screens/records.png)](docs/readme/screens/records.png) | [![トロフィーと「おめでとうございます！」のメッセージ](docs/readme/screens/goal.png)](docs/readme/screens/goal.png) |

「記録」では週・月・年を切り替えられます。カレンダーの **点が付いた日** を押すと、その日の歩数と目標を確認できます。平均歩数は、記録がある日だけで計算します。

## <img src="docs/readme/icons/palette.svg" width="30" height="30" align="absmiddle" alt=""> 自分に合った見やすさに

| 目標と文字サイズ | 着せ替え | 桜・特大文字 |
| :---: | :---: | :---: |
| [![目標を500歩ずつ調整できる設定画面](docs/readme/screens/settings.png)](docs/readme/screens/settings.png) | [![歩数の見本と若葉、青空、桜などの配色を表示した着せ替え画面](docs/readme/screens/style.png)](docs/readme/screens/style.png) | [![桜色のシンプルな画面に2,240歩を特大文字で表示](docs/readme/screens/large.png)](docs/readme/screens/large.png) |

- **1日の目標** は初期設定で3,000歩です。500歩から50,000歩まで、500歩ずつ変更できます。
- **文字の大きさ** は「標準」「大」「特大」の3段階。色やレイアウトとは別に選べます。
- **着せ替え** は8色と4つのレイアウトを組み合わせた32通り。最初は「若葉」と「スタンダード」です。

<a name="install"></a>

## <img src="docs/readme/icons/download.svg" width="30" height="30" align="absmiddle" alt=""> スマホにインストールする

Android 13以降のスマホで使えます。以下のAPKは動作確認用のデバッグ版です。

> **すでにお使いの方へ**　まず「設定」→「データ管理」→「記録をバックアップ」で歩数を保存してください。旧版は削除せず、新しいAPKを開いて「更新」を選びます。更新できない場合も、記録を守るためアプリを残したまま開発者にご相談ください。

### APKをスマホに保存する

方法1〜3では、**開発者向けオプションもUSBデバッグも不要**です。

1. **このスマホで直接ダウンロードする（おすすめ）**<br>
   Chromeなどのブラウザでこのページを開き、**[検証版0.1.1のAPKをダウンロード（約35 MB）](https://github.com/oouchi1234567890/kyoko-pedometer/releases/download/v0.1.1/Kyoko-0.1.1-debug.apk)** をタップして保存します。
2. **WindowsパソコンからUSBでコピーする**<br>
   パソコンで上のリンクからAPKを保存します。スマホのロックを解除し、データ転送対応のUSBケーブルでつなぎます。スマホのUSB通知で「ファイル転送」を選び、パソコンのエクスプローラーでスマホの内部ストレージを開き、APKを `Download` フォルダにコピーします。[USB転送の手順](https://support.google.com/android/answer/9064445?hl=ja)
3. **別のAndroidスマホからQuick Shareで送る**<br>
   2台を近づけ、受け取る側で [Quick Share](https://support.google.com/android/answer/9286773?hl=ja) の「受信」を開きます。送る側の「ファイル」でAPKを選び、「共有」→「Quick Share」から相手の端末を選びます。受け取る側で送信元を確認して承認します。

**ダウンロードが始まらないとき**　同じブラウザで[検証版0.1.1のリリースページ](https://github.com/oouchi1234567890/kyoko-pedometer/releases/tag/v0.1.1)を開き、**Assets** から `Kyoko-0.1.1-debug.apk` を選びます。「404」と表示されたら、ログイン中のアカウントとこのリポジトリの閲覧権限を確認してください。

### スマホでの仕上げ（方法1〜3共通）

1. 「ファイル」や「Files」の「ダウンロード」、または受信完了の通知を開き、`Kyoko-0.1.1-debug.apk` をタップします。
2. 許可を求められたら、提供元を確認して「設定」を開き、APKを開いたアプリについてのみ「この提供元のアプリを許可」をオンにして戻ります。
3. **「京子せんせいの歩数計」** と表示されていることを確認し、「インストール」または「更新」を押します。
4. 今回オンにした許可は、スマホの「設定」で「不明なアプリのインストール」を検索し、同じアプリを選んでオフに戻します。[Googleの設定例](https://support.google.com/pixelphone/answer/7391672?hl=ja)

<details>
<summary><strong>方法4　WindowsからADBで直接インストールする（開発・検証用）</strong></summary>

[Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools?hl=ja) のWindows版を展開し、`adb.exe` と同じフォルダにAPKを置きます。

1. スマホの「開発者向けオプション」で「USBデバッグ」をオンにします。項目が見つからない場合、多くの機種では「設定」→「デバイス情報」で「ビルド番号」を7回タップすると表示されます。[機種別の設定例](https://developer.android.com/studio/debug/dev-options?hl=ja)
2. 対象のスマホだけをUSBで接続し、`adb.exe` のあるフォルダでPowerShellを開きます。

```powershell
.\adb.exe devices
```

スマホで接続先が自分のパソコンであることを確認し、USBデバッグを許可します。`unauthorized` の場合は許可後にもう一度実行します。対象が1台だけで、状態が `device` になったら次を実行します。

```powershell
.\adb.exe install -r ".\Kyoko-0.1.1-debug.apk"
```

スマホに確認画面が出たらアプリ名を確認して「インストール」を押します。`Success` と表示されたら完了です。[`-r` は既存のデータを残して更新する指定](https://developer.android.com/tools/adb?hl=ja)です。作業後は今回オンにしたUSBデバッグをオフに戻します。

Xiaomi・POCOでインストールがキャンセルされる場合は、端末の確認画面を見て、「USB経由でインストール」という設定があれば確認します。方法2のファイル転送でもインストールできます。

</details>

## <img src="docs/readme/icons/circle-play.svg" width="30" height="30" align="absmiddle" alt=""> 計測を始める

1. [初回案内](docs/readme/screens/welcome.png) で **「計測を始める」** を押し、「身体活動」を許可します。通知の許可は任意です。
2. スマートフォンを持って歩きます。通知を許可すると、通知欄でも歩数を確認できます。ホーム画面にウィジェットを置くこともできます。
3. 計測を止めるときは「計測を休む」を押します。再開するには、もう一度「計測を始める」を押してください。

> **スマートフォンを再起動したら**、アプリを開いて手動で計測を再開してください。停止中の歩数は加算されません。

## <img src="docs/readme/icons/shield-check.svg" width="30" height="30" align="absmiddle" alt=""> 記録を守る仕組み

歩数はスマートフォンの中に保存し、保存期限は設けていません。位置情報の取得やアクセス解析は行いません。アプリにインターネット通信の権限はありません。

「設定」→「データ管理」から、日付・歩数・目標歩数をファイルに保存できます。歩幅や任意で設定した体重は含みません。

| したいこと | 保存形式 | 使い方 |
| --- | --- | --- |
| 表計算ソフトで記録を見る | CSV | 「表計算用に保存」を選びます。 |
| 機種変更に備える | JSON | 「記録をバックアップ」で保存し、新しい端末で「バックアップから復元」を選びます。 |

**復元すると、今ある歩数記録がファイルの内容に置き換わります。** 先に計測を休み、残しておきたい記録をバックアップしてください。保存先にクラウドを選んだ場合は、そのサービスにファイルが保存されます。

## <img src="docs/readme/icons/smartphone.svg" width="30" height="30" align="absmiddle" alt=""> 動作を確認した端末

| スマートフォン | Android | 確認した検証版 |
| --- | :---: | :---: |
| POCO X3 GT | 13 | 0.1.1 |
| AQUOS wish4 | 15 | 0.1.0 |
| POCO X6 Pro 5G | 16 | 0.1.0 |
| Google Pixel 10a | 17 | 0.1.0 |

上記の端末でアプリの起動と計測開始を確認しました。長時間の画面消灯や省電力設定が計測に及ぼす影響、実際の歩数との差は引き続き確認しています。

## <img src="docs/readme/icons/square-terminal.svg" width="30" height="30" align="absmiddle" alt=""> 開発者向け情報

**検証版 0.1.1** でAndroid 13に対応しました。KotlinとJetpack Composeで画面を作り、日別の歩数はRoom、設定はDataStoreに保存しています。ウィジェットにはJetpack Glanceを使っています。

<details>
<summary>ビルドとテストの手順</summary>

以下の手順はアプリのソースコードを含むプロジェクトで実行してください。Android Studio付属のJBR 25、Android SDK Platform 37.0、Build Tools 36.0.0、Gradle 9.6.0で確認しました。`JAVA_HOME` にJBRの場所を、`ANDROID_HOME` または `local.properties` にSDKの場所を設定します。Windowsでパスが文字化けする場合は、プロジェクトとGradleキャッシュを英数字のパスに置いてください。

プロジェクトのルートで次のコマンドを実行します。

**Windows（PowerShell）**

```powershell
$env:GRADLE_USER_HOME = Join-Path $PWD '.gradle-user'
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

**macOS / Linux**

```sh
./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

検証用APKは `app/build/outputs/apk/debug/app-debug.apk` に出力されます。テスト用の端末またはエミュレーターを接続すると、`:app:connectedDebugAndroidTest` で端末テストを実行できます。

開発記録は `docs/10_progress.md`、テスト計画は `docs/07_test_plan.md`、第三者の権利表示は `THIRD_PARTY_NOTICES.md` にあります。

</details>

## <img src="docs/readme/icons/book-open.svg" width="30" height="30" align="absmiddle" alt=""> 書体とアイコン

書体は「まなび」で使っている M PLUS Rounded 1c と Noto Sans JP の加工版です。READMEとアプリ内の操作アイコンには [Lucide](https://lucide.dev/) を使用しています。起動アイコンと丘のイラストはこのアプリ用に制作しました。

[Lucide のライセンス](docs/readme/Lucide-LICENSE.txt)
