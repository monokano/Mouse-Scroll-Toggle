![Mouse Scroll Toggle icon](img/icon.png)

**日本語** | [English](README.en.md)

# Mouse Scroll Toggle

macOS用デスクトップアプリ

## ダウンロード

[Mouse-Scroll-Toggle-141.zip](https://github.com/monokano/Mouse-Scroll-Toggle/releases/download/1.4.1/Mouse-Scroll-Toggle-141.zip)
<br>[更新内容](https://github.com/monokano/Mouse-Scroll-Toggle/releases)

## 用途

Mouse Scroll Toggleは、マウスのスクロールを停止するユーティリティアプリです。メニューバーやDockに常駐して動作します。

## 機能

- **停止対象**：すべてのアプリで停止するか、登録したアプリだけ停止するかを選べます。
- **停止するスクロール方向**：垂直方向のみ、水平方向のみ、両方とも停止を選べます。登録したアプリごとに設定できます。
- **一時解除**：選んだ修飾キーを押している間だけ、停止中でもスクロールできます（デフォルトは⌘キー）。

![設定](img/setting.png)

詳細は、Mouse Scroll Toggleのヘルプを参照してください。

## Macの制御を許可する

Mouse Scroll Toggleがスクロールを停止するには、Macを制御する許可が必要です。スクロールの操作を受け取って停止するために使います。許可がないと、スクロールを停止できません。許可がないときは、次のように知らせます。

- メニューバーのアイコンが警告の三角形になります。
- Dockのアイコンのメニューに「⚠️ Macを制御する許可が必要」が表示されます。

アイコンをクリックするか、メニューの項目を選ぶと、「システム設定」の許可を設定する場所が開きます。初めてのときは、許可を求めるダイアログも表示されます。

![ダイアログ](img/dialog.png)

許可を設定する場所は、macOSのバージョンによって違います。

- macOS 26以前：「プライバシーとセキュリティ」›「アクセシビリティ」
- macOS 27～27.2：「プライバシーとセキュリティ」›「デバイスの制御とデータへのアクセス」
- macOS 27.3以降：「プライバシーとセキュリティ」›「システムとアプリの保護の上書き」

### macOS 27.2以前

一覧のMouse Scroll Toggleをオンにします。これで許可されます。

![システム設定](img/system-setting.png)

### macOS 27.3以降

次のように許可します。

1. 一覧の下の「＋」ボタンをクリックし、Mouse Scroll Toggleを選びます。

2. 表示されたダイアログで「システム保護を上書き」をクリックします。

3. 確認の画面で、すべての「OK」をクリックしてから、「システムとアプリの保護の上書きを許可」をクリックします。

4. 一覧にMouse Scroll Toggleが表示されます。これで許可されます。

   ![システム設定](img/system-setting-273.png)

## 動作環境

macOS 13.5 Ventura 以降（Universal Binary）

## ライセンス

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
