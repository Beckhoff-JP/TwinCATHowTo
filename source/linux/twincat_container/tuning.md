(section_docker_tuning)=
# チューニングとカスタマイズ

ここからは、Dockerに関する技術的な情報を示すものです。Dockerの構成について深くご理解いただくことでトラブルが生じた場合の解決にお役立てください。

## TwinCATインスタンスを増やすには

サンプルは tc31-xar 一つのインスタンスしか動作していませんが、これを、tc31-xar-1, tc31-xar-2に名前を分けて2つのTwinCATが同時に動作するコンテナ設定の方法について説明します。

### 永続化ボリュームのディレクトリ準備

現状、各コンテナインスタンスごとに永続化ボリュームが編集不可用、編集可能用で2つ用意されています。これらの名前をインスタンス名に合うように準備します。

既存のインスタンス名に `-1`, `-2` が付加された同じ階層構造のディレクトリを準備します。

```{csv-table}
:header: 現状のディレクトリ, リネーム後, コピーして新規作成

config/tc31-hmi, config/tc31-hmi-1, config/tc31-hmi-2
config/tc31-xar, config/tc31-xar-1, config/tc31-xar-2
persist/tc31-hmi, config/tc31-hmi-1, config/tc31-hmi-2
persist/tc31-xar, config/tc31-xar-1, config/tc31-xar-2
```

### docker-compose.yaml 修正

XAR環境を複数配置するには、`docker-compose.yaml` における services セクションの `tc31-xar` を並立させてください。

imageは、`tc31-xar-motion:latest` で共通ですが、コンテナ名が `tc31-xar-1` とし、 複製して`tc31-xar-2` で二つ作成されます。

container_name, hostnameを差別化し、ネットワークのIPアドレスとAMSNetIDをそれぞれ個別の値を割り当てます。

また、あらかじめ準備した永続化ボリュームのディレクトリパスに合うように、`volumes` 設定を修正します。


```{code-block} yaml
:caption: 2つのTwinCATコンテナインスタンスを定義する
:name: docker-compose_double_twincat

services:
  mosquitto:
      image: eclipse-mosquitto:latest
      :

  tc31-xar-1:                         # baseから1への名称変更
      image: tc31-xar-motion:latest
      container_name: tc31-xar-1　　　　 # 名称変更
      hostname: tc31-xar-1　　　　　　　  # 名称変更
      :
      volumes:
        - /dev/hugepages:/dev/hugepages:rw
        - ./config/tc31-xar-1/SysStartupState.reg:/etc/TwinCAT/3.1/Target/RegFiles/SysStartupState.reg  
        - ./persist/tc31-xar-1/License:/etc/TwinCAT/3.1/Target/License
        - ./config/tc31-xar-1/Boot:/etc/TwinCAT/3.1/Boot
      networks:
      container-network:
          ipv4_address: 192.168.20.3
      :
      environment:
      #- PCI_DEVICES=NONE
      - AMS_NET_ID=15.15.15.15.1.1 
      :
  tc31-xar-2:
      image: tc31-xar-motion:latest
      container_name: tc31-xar-2
      hostname: tc31-xar-2
      :
      volumes:
        - /dev/hugepages:/dev/hugepages:rw
        - ./config/tc31-xar-2/SysStartupState.reg:/etc/TwinCAT/3.1/Target/RegFiles/SysStartupState.reg  
        - ./persist/tc31-xar-2/License:/etc/TwinCAT/3.1/Target/License
        - ./config/tc31-xar-2/Boot:/etc/TwinCAT/3.1/Boot
      networks:
        container-network:
            ipv4_address: 192.168.20.4
      :
      environment:
        #- PCI_DEVICES=NONE
        - AMS_NET_ID=15.15.15.16.1.1 
```

(section_container_logging_relate_with_journal)=
## コンテナのLoggingをホストのjournalにリンクする

コンテナ内のログを、ホスト（物理マシン）側のシステムログ（`journald`）へ直接流し込み、他のシステムログと統合して管理したい場合は、**Docker のロギングドライバー（Logging Driver）を `journald` に変更**します。

### TwinCAT XAR -> Docker container

まずはTwinCATの[Event logger機能](https://infosys.beckhoff.com/content/1033/tc3_eventlogger/4278578443.html?id=2759979561564329345)をDockerコンテナのログとして出力する設定を行います。

コンテナ内の `/etc/TwinCAT/3.1/TcRegistry.xml` の設定で、TwinCATのEvent LoggerのメッセージやエラーをOsEventLogに出力設定ができます。（{numref}`code_map_event_logger_with_journals`）

コンテナ内にこのレジストリ定義のエントリーを追加するには、 `TC_XAR_HMI_Container_Sample/config/tc31-xar` 以下の `SysStartupState.reg` に追加したいエントリーを定義します。

{numref}`code_sysstartupstate_reg` の最終2行のハイライト箇所の追加した `SysStartupState.reg` を編集し、コンテナビルドを行って反映してください。

```{code-block} ini
:caption: config/tc31-xar/SysStartupState.reg
:name: code_sysstartupstate_reg
:emphasize-lines: 9,10
Windows Registry Editor Version 5.00

; SysStartupState defines the TwinCAT System Service Startup State
; RUN = "SysStartupState"=dword:00000005
; CONFIG = "SysStartupState"=dword:0000000f
[HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Beckhoff\TwinCAT3\System]
"SysStartupState"=dword:00000005
"HeapMemSizeMB"=dword:00000200
[HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Beckhoff\TwinCAT3\EventLogger\OsEventLog]
"TypesSupported"=dword:00000003
```

```{code-block} bash
cd /opt/TC_XAR_HMI_Container_Sample
# 編集
nano config/tc31-xar/SysStartupState.reg
# ビルドしてコンテナ起動
sudo docker compose up -d --build
```

### Docker container -> journal

DockerコンテナをホストLinuxのjournaldとの連携する設定は `docker-compose.yaml` にて行います。`logging:` 以下を追加します。

```{code-block} yaml
:emphasize-lines: 7-10, 16-19
services:
  tc31-xar-1:
    image: tc31-xar-motion:latest
    container_name: tc31-xar-1
    
       :
    logging:
      driver: "journald"
      options:
        tag: "twincat-container1"

tc31-xar-2: # 複数TwinCATコンテナを起動する場合
    image: tc31-xar-motion:latest
    container_name: tc31-xar-2
       :
    logging:
      driver: "journald"
      options:
        tag: "twincat-container2"
```

### ログ確認方法

コンテナを起動すると、ホスト側の `journalctl` でコンテナのログを直接検索できるようになります。

```bash
# タグ名で絞り込んで確認
sudo journalctl CONTAINER_TAG=twincat-container1

# またはコンテナ名で絞り込んで確認
sudo journalctl CONTAINER_NAME=tc31-xar-1
```

また、ログをリアルタイムに表示(`-f`)しつつ、ファイルへ保存するには次のコマンドを発行します。

```bash
journalctl -f --no-pager CONTAINER_NAME=tc31-xar-1 | tee /tmp/journal.log
```

TwinCAT {ref}`chapter_event_logger` をお使いいただくことで、PLC等のアプリケーション上で発生させるアラームやメッセージについてもjournaldと連携することができます。

大規模なシステムにおいては、PrometheusやXabbixなどの統合監視システムなどと組み合わせることで、装置全体の異常検出をより迅速に行うことができます。

## リアルタイムネットワークドライバのコンテナへの割当

1. ホスト側のTwinCATサービスを停止し、イーサネットカードを開放します。

    ```{code} bash
    $ sudo systemctl disable --now TcSystemServiceUm
    ```
2. リアルタイムイーサネットインターフェースカードへvfio-pciドライバの適用
    リアルタイムイーサネット通信には、PCIベースのネットワークデバイス向けにvfio-pciドライバが必要です。コマンドラインツールTcRteInstallを使用して、IPCのネットワークデバイスにvfio-pciドライバを割り当ててください。

    まず、適用可能なネットワークPCIデバイスを`TcRteInstall -l`コマンドで一覧します。

    ```{code} bash
    $ sudo TcRteInstall -l
    +------+------------+----------------------+----------------+------------+------------+------------------------------------+------------+
    | No   | Name       | MAC                  | Location       | Driver     | Override   | Model                              | Link       |
    +------+------------+----------------------+----------------+------------+------------+------------------------------------+------------+
    | 0    | enp2s0     | 00:01:05:45:43:fb    | 0000:02:00.0   | igb        | [-]        | I210 Gigabit Network Connection    | up         |
    | 1    | enp1s0     | 00:01:05:45:43:fa    | 0000:01:00.0   | igb        | [-]        | I210 Gigabit Network Connection    | up         |
    +------+------------+----------------------+----------------+------------+------------+------------------------------------+------------+
    ```

    このうち、`Location` 列に見られるPCIスロット番号を指定し、次のコマンドを発行してコンテナで使用可能な状態にします。たとえば、`enp2s0`のカードにvfio-pciドライバを適用する場合、Locationには、`0000:02:00.0` とあるため、

    ```{code} bash
    $ sudo TcRteInstall -b 0000:02:00.0
    ```
    
    とします。vfio-pciドライバを適用する場合は `-b` を、解除するには、 `-u` を指定します。再度確認します。

    ```{code} bash
    $ sudo TcRteInstall -l
    +------+------------+----------------------+----------------+------------+------------+------------------------------------+------------+
    | No   | Name       | MAC                  | Location       | Driver     | Override   | Model                              | Link       |
    +------+------------+----------------------+----------------+------------+------------+------------------------------------+------------+
    | 0    | enp2s0     | unknown              | 0000:02:00.0   | vfio-pci   | [*]        | I210 Gigabit Network Connection    | up         |
    | 1    | enp1s0     | 00:01:05:45:43:fa    | 0000:01:00.0   | igb        | [-]        | I210 Gigabit Network Connection    | up         |
    +------+------------+----------------------+----------------+------------+------------+------------------------------------+------------+
    ```

    このように、`enp2s0` が `igb` ではなく、`vfio-pci` に切り替わっていることがわかります。

    ```{danger}
    XAEや通常のEthernetに用いるネットワークカードを指定しないでください。Linux OSのネットワークスタックにおける通信が一切できなくなります。
    ```

### コンテナ毎にリアルタイム割り当てるEthernetを排他する

複数のコンテナでTwinCATが動作し、それぞれに個別のEtherCATやEtherNet/IPなどのリアルタイムEthernetドライバを割り当てる場合、次の通り、TwinCAT XARコンテナの environment の `PCI_DEVICES` にて、スペース区切りでPCIアドレスを指定します。個々のTwinCATからは割り当てられたPCIバスのEAthernetポートしか見ることができませんので、誤った設定によるポート競合が避けられます。

```{code} yaml
services:
  tc31-xar-base:
    environment:
    #  - PCI_DEVICES=NONE
    #  - PCI_DEVICES=0000:02:00.0
    #  - PCI_DEVICES=0000:04:00.0 0000:03:00.0
```


## メモリロック制限の解除（ulimits設定）

TwinCATコンテナがリアルタイム用の物理メモリを確保・固定できるよう、各インスタンス定義に `ulimits` の設定を追加します（ {numref}`リスト %s <list-ulimits>` ）。

```{code-block} yaml
:caption: メモリロック制限を無制限にする設定
:name: list-ulimits

services:
  :
  tc31-xar-1:
    :
    ulimits:
      memlock:
        soft: -1
        hard: -1
  tc31-xar-2:
    :
    ulimits:
      memlock:
        soft: -1
        hard: -1
```

## ホスト側のHugePages設定

ホスト側の `TcSystemServiceUm` を無効化すると、OS起動時にリアルタイム用の固定メモリ領域（HugePages）が自動確保されなくなります。コンテナ単体で TwinCAT を起動する際は、あらかじめホストOS側で HugePages を永続的に確保してください。

```{code-block} console
\$ echo "vm.nr_hugepages=256" | sudo tee /etc/sysctl.d/99-twincat-hugepages.conf
\$ sudo sysctl --system
```

設定後、確保されたページ総数を確認します。

```{code-block} console
\$ grep -i huge /proc/meminfo
HugePages_Total:     256
HugePages_Free:      256
```

```{note}
1ページあたり 2MB となるため、`256` を指定すると 512MB の領域が確保されます。`TcRegistry.xml` の `HeapMemSizeMB`（16進数表記）を上回る容量を割り当ててください。
```

## ボリュームも含めた完全消去

以下のコマンドを発行すると、Docker compose以下の全てのコンテナは即座に停止し、コンテナイメージおよび、TwinCATの永続化データなどのボリュームも含めて全てが削除できます。完全アンインストール時はこのコマンドを実行してください。くれぐれも取扱いにご注意ください。

```{code} bash
sudo docker compose down --rmi all --volumes --remove-orphans
```
