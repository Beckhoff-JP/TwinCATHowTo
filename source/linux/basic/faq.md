# 付録：よくあるトラブルと対処法（FAQ）

## 開発PCからSSH接続しようとすると「Connection refused」またはタイムアウトになる

原因：IPアドレスのセグメントが異なる
    : **対処：** 開発PCのIPアドレスとIPCのIPアドレスが同じサブネット（例：`192.168.1.x`）にあるか確認してください。IPC側はモニターとキーボードを直接接続し、`ip a` で現在のIPを確認します。

原因：SSHサービスが停止している、またはケーブルの挿し間違い
    : **対処：** EtherCAT用にバインド済みのポート（`vfio-pci`割り当て済み）にLANケーブルを挿すと、通常のIP通信（SSHやADS）はできません。別のLANポートに挿し替えて試してください。

## TwinCAT XAEから「Add Route（ルート検索）」をしてもターゲットが見つからない

原因：UDPブロードキャストが届いていない（異なるネットワーク間など）
    : **対処：** XAEの「Add Route Dialog」で「Enter Host Name / IP」欄に直接IPCのIPアドレスを入力して検索してください。

原因：TwinCATサービスが停止している
    : **対処：** IPCにSSH接続し、`systemctl status TcSystemServiceUm` でサービスが稼働しているか確認してください。停止している場合は `sudo systemctl start TcSystemServiceUm` で起動します。

## TwinCAT XAEで「Scan（I/Oスキャン）」を実行してもEtherCATスレーブが見つからない

```{warning}
Linux側がLANポートを掴んだまま（`igb` や `r8169` などの通常ドライバ）ではEtherCAT通信ができません。
```

原因：使用するLANポートにリアルタイムドライバがバインドされていない
    : **対処：** `sudo TcRteInstall --list` を実行し、EtherCATケーブルを接続しているポートが `vfio-pci` になっているか確認してください。なっていない場合は `sudo TcRteInstall --bind <NIC名>` を実行します。

## コマンドを実行すると「Permission denied（許可がありません）」と表示される

原因：管理者権限（root）が必要な操作を一般ユーザーのまま実行している
    : **対処：** コマンドの先頭に `sudo ` を付けて再実行してください（例：`sudo nano /etc/network/interfaces`）。パスワードを求められたら、ログイン中のユーザーのパスワードを入力します（画面に文字や `*` は表示されませんが正常に入力されています）。

## `apt update` や `apt install` を実行すると認証エラー（401 Unauthorized）が出る

原因：Beckhoffパッケージサーバーの認証情報（myBeckhoff）が未設定、または期限切れ
    : **対処：** `/etc/apt/auth.conf.d/` 配下の設定ファイルに、有効なmyBeckhoffアカウントのユーザー名とパスワードが正しく記述されているか確認してください。また、IPCがインターネットへ接続できる状態（ゲートウェイやDNS設定）になっているかも併せて確認してください。
