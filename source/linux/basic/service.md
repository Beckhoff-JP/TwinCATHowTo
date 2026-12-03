# システムサービスとTwinCAT固有の操作

```{admonition} 概要
:class: tip
Windowsのタスクトレイにある「TwinCATアイコン（Config/Runモード切替や再起動）」に相当する操作をコマンドラインから行います。また、リアルタイム制御の要となる「CPUコアの分離（アイソレーション）」も専用コマンド（`TcCoreConf`）を使って設定・確認します。
```

TwinCATサービスの制御（systemd）
    : * `systemctl status TcSystemServiceUm` ：TwinCATランタイムサービスが正常に稼働しているか状態を確認します。
      * `sudo systemctl restart TcSystemServiceUm` ：TwinCATサービスを再起動します（設定変更の反映やトラブル復旧時に使用）。
      * `journalctl -u TcSystemServiceUm -n 50` ：TwinCATサービスに関する直近50行のシステムログを表示し、エラー原因を調査します。

設定ファイルの格納場所とモード操作
    : * `ls /etc/TwinCAT/3.1/` ：ルート設定（`StaticRoutes.xml`）や現在のプロジェクト構成（`CurrentConfig`）が保存されている重要ディレクトリを確認します。
      * `sudo /usr/bin/TcSystemServiceUm -c /run/TcSystemServiceUm.pid` ：TwinCATをConfigモードへ切り替えます。
      * `sudo /usr/bin/TcSystemServiceUm -r /run/TcSystemServiceUm.pid` ：TwinCATをRunモードへ切り替えます。

CPUコア分離（アイソレーション）の設定と確認
    : * `lscpu` ：IPCの物理CPUコア数やスレッド構成を確認します。
      * `sudo TcCoreConf --help` ：CPUコアの割り当て管理ツール `TcCoreConf` のオプション一覧を表示します。
      * `sudo TcCoreConf -s 3` ：先頭3コアをOSとのシェア（共用）コアに設定し、残りのコアをTwinCATのリアルタイムタスク専用に隔離（Isolated）します（設定反映には再起動が必要）。
