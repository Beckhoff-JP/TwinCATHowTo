# ロギング

TwinCAT RT Linux上でTwinCATのエラーログやメッセージを記録する方法について説明します。

## TwinCATサービスの設定

`TcSystemServiceUm` の設定ファイル `TcRegistry.xml` により、内部で発生したエラーログとメッセージについてDebianのJournal Logに連動させるかどうかを設定します。

### レジストリファイルの編集

TwinCAT システムサービスを一度停止してから、設定ファイルを編集します。

```bash
# TwinCAT サービスの停止
sudo systemctl stop TcSystemServiceUm

# レジストリファイルの編集
sudo nano /etc/TwinCAT/3.1/TcRegistry.xml
```

### 設定項目の追加・変更

`<Registry>` 内の **`\EventLogger\OsEventLog\`** に関連するキーを設定します。

```{code-block} xml
:caption: OSにEventlogを連携するための設定
:name: code_map_event_logger_with_journals
<Key Name="EventLogger">
  <Key Name="OsEventLog">
    <!-- 0: None(無効), 1: Messagesのみ, 2: Alarmsのみ, 3: 両方 -->
    <Value Name="TypesSupported" Type="DWORD">3</Value>
    
    <!-- 必要に応じてJournalDとSysLogの切り替え用(通常はデフォルトで動作) -->
    <!-- <Value Name="BackendSwitch" Type="DWORD">0</Value> -->
  </Key>
</Key>
```
```{tip}
`TypesSupported` を `3` に設定することで、メッセージとアラームの両方が OS 側に転送されるようになります。
```

### 変更の適用

保存してエディタを閉じたら（Nano の場合は `Ctrl+O` > `Enter` > `Ctrl+X`）、TwinCAT サービスを再起動します。

```bash
# TwinCAT サービスの開始
sudo systemctl start TcSystemServiceUm
```

### OS 側でのログ確認方法

Beckhoff RT Linux では、標準のログ管理に **`journald`** が使用されています。転送された TwinCAT のログを確認するには、以下のコマンドを実行します。

```bash
# TwinCAT 関連のログのみをフィルタリングして表示
sudo journalctl | grep -i tc

# TwinCAT サービス（TcSystemServiceUm）に絞ってログを確認する場合
sudo journalctl -u TcSystemServiceUm
```

## Docker container上のTwinCATの場合

{ref}`section_container_logging_relate_with_journal` をご覧ください。
