# 付録：Windows版 TwinCAT 3 との操作対比表

Windows環境での操作が、Beckhoff RT Linuxではどのコマンド・パスに対応するかをまとめた早見表です。

```{list-table} Windows版 TwinCAT 3 と Beckhoff RT Linux の操作対比
:header-rows: 1

* - 操作項目
  - Windows (TwinCAT 3)
  - Beckhoff RT Linux
* - **リモート操作**
  - リモートデスクトップ (RDP) / CERHOST
  - `ssh Administrator@<IPアドレス>`
* - **TwinCATフォルダ**
  - `C:\TwinCAT\3.1\`
  - `/etc/TwinCAT/3.1/` および `/usr/lib/TwinCAT/`
* - **ルート設定ファイル**
  - `C:\TwinCAT\3.1\Target\StaticRoutes.xml`
  - `/etc/TwinCAT/3.1/Target/StaticRoutes.xml`
* - **TwinCATサービス再起動**
  - トレイアイコン ＞ System ＞ Restart
  - `sudo systemctl restart TcSystemServiceUm`
* - **IPアドレス確認・変更**
  - コントロールパネル ＞ ネットワーク接続
  - 確認: `ip a` / 設定: `/etc/network/interfaces`
* - **EtherCATドライバ適用**
  - TwinCAT ＞ Show Realtime Ethernet Compatible Devices
  - `sudo TcRteInstall --list` / `--bind <NIC名>`
* - **TF機能の追加・更新**
  - TwinCAT Package Manager / `tcpkg install <パッケージ名>`
  - `sudo apt update && sudo apt install tfxxxx`
* - **システムログ確認**
  - イベントビューア / TwinCAT XAE Error List
  - `journalctl -u TcSystemServiceUm`
* - **CPUコア分離設定**
  - Real-Time ＞ Read from Target ＞ Isolated Cores
  - `sudo TcCoreConf -s <シェアコア数>` （例：先頭3コア共用なら `-s 3`）
* - **OS再起動**
  - スタートメニュー ＞ 再起動
  - `sudo reboot`
```
