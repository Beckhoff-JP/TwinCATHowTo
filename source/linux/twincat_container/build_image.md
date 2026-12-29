(section_tc_container_build_image)=
# TwinCAT Docker 初期イメージの立ち上げ

最初にDockerのイメージ、および、docker-compose のビルドスクリプトを用いてイメージを作成します。composeのデプロイディレクトリは、`/opt/stacks` 以下に作成するものとします。

```{warning}
Dockerはpodman等と異なり、サービスとして管理者権限で動作します。よって、一般ユーザの権限では操作できない場所に配置してください。
```

## 前準備

### Githubからテンプレートをクローン

まず、[TC_XAR_HMI_Container_Sample](https://github.com/Beckhoff-JP/TC_XAR_HMI_Container_Sample.git) をクローンします。

```{code} bash
cd /opt
sudo git clone https://github.com/Beckhoff-JP/TC_XAR_HMI_Container_Sample.git
cd ./TC_XAR_HMI_Container_Sample
```

```{tip}
本手順書では、`/opt` ディレクトリ以下に配置する仕様で説明を進めます。Dockerの場合は管理者権限での実行が必要となりますので、ユーザディレクトリではなく、`/opt` ディレクトリに配置するのが望ましいです。
```

```{note}
Githubに習熟されている方は、上記本家リポジトリをご自分のアカウントにフォークした上でクローンしてください。独自の変更を管理することができます。
```


### ホスト側で動作しているTwinCATを停止する

コンテナ側でサービスするため、ホスト側のTwinCAT XARと、TwinCAT HMIサーバのサービスはあらかじめ停止しておきます。

XARサービスの停止
  : ```bash
    sudo systemctl disable --now TcSystemServiceUm
    ```

HMIサービスの停止
  : ```bash
    sudo systemctl disable --now TcHmiSrv
    ```


## 初期設定

### My beckhoff アカウント情報を登録

[My Beckhoff のログインアカウント](https://www.beckhoff.com/ja-jp/mybeckhoff-login/index.aspx)を作成し、登録したメールアドレスとパスワードを{numref}`code_bhf_conf` に設定してください。

```{code-block}
:caption: /opt/TC_XAR_HMI_Container_Sample/apt-config/bhf.conf
:name: code_bhf_conf

machine deb.beckhoff.com
login MyBeckhoff ユーザ名（メールアドレス）
password MyBeckhoff パスワード

machine deb-mirror.beckhoff.com
login MyBeckhoff ユーザ名（メールアドレス）
password MyBeckhoff パスワード
```

### docker-compose.yamlの編集

次の項目についてdocker-compose.yamlを編集します。


services::tc31-xar::build::EXTRA_PACKAGES
  : にTwinCAT XARイメージに同梱したいパッケージを列挙します。
    ```{code-block} yaml
    :caption: docker-compose.yaml_xar_packages

    services:
      tc31-xar:
        build:
          args:
            EXTRA_PACKAGES: "tc31-xar-um libtcrte adstool tf5000-nc-ptp-xar"
    ```
    ````{tip}
    次のパッケージは必須です。これ以外の任意のものをスペース区切りで指定してください。

    ```{csv-table}
    :widths: 3,7
    **tc31-xar-um**,XAR本体
    **libtcrte**,コンテナ内からリアルタイムイーサネットドライバvfio-pciへアクセスするためのライブラリ
    **adstol**,コンテナが正常に起動しているかhealthチェックする際にADS接続テストするために必要
    ```

    どのようなパッケージがあるのか調べたい場合は次の通り`apt-cache search twincat` コマンドで一覧してここから任意のものを探してください。（例：`tf5000-nc-ptp-xar`）

    ```{code} bash
    $ sudo apt-cache search twincat
    adstool - command line tool to access TwinCAT systems via ADS
    libadscomm - TF6000 ADS Communication Library
    libadscomm-dev - TF6000 ADS Communication Library
    libtceventloggeradsproxy - Beckhoff TwinCAT TcEventLoggerAdsProxy
    libtcrte - Beckhoff TwinCAT realtime Ethernet library
    mdp-bhf - Modular Device Profile component of TwinCAT System Service
    tc31-xar-ethercatsimulation - TwinCAT EtherCAT Simulation driver
    tc31-xar-multiconfigcoupler - TwinCAT MultiConfigCoupler driver
    tc31-xar-um - Beckhoff TwinCAT 3 base runtime
    tcsysconf - Tools for real-time Ethernet and system configuration management
    tcusbsrv - TwinCAT 3 USB Service
    tf1200-ui-client - TF1200 TwinCAT UI Client
    tf1810-plc-hmi-web - TF1810 | TC3 PLC HMI Web
    tf5000-nc-ptp-xar - TF5000 | TwinCAT 3 NC PTP
    tf6100-opc-ua-server - TF6100 | TC3 OPC UA Server
    tf6250-modbus-tcp - Beckhoff TwinCAT Modbus TCP Server
    tf627x-profinet-rt-xar - TwinCAT PROFINET RT driver
    tf628x-ethernetip-xar - TwinCAT EtherNet/IP driver
    tf6310-tcp-ip - Beckhoff TwinCAT TCP/IP Server
    tf6340-serial-communication - TF6340 TC3 Serial Communication
    tf6421-xml-server - Beckhoff TwinCAT XML Data Server
    tf6620-s7-communication-xar - TwinCAT 3 S7 Communication
    tf8020-bacnet-xar - TF8020 | TwinCAT 3 BACnet driver
    ```
    ````


services::tc31-xar::environment
  : XARコンテナのADSに関する設定です。
    ```{code-block} yaml
    :caption: docker-compose.yaml_xar_environment

    services:
      tc31-xar:
        environment:
          - AMS_NET_ID=15.15.15.15.1.1 # 自分のADSルータのAMS Net IDを設定 
          - MQTT_BROKER=mosquitto # MQTTブローカのホストアドレスを定義。コンテナ間通信でmosquittoを参照。
          - MQTT_PORT=1883 # MQTTのTCPポート番号
          - MQTT_TOPIC=AdsOverMqtt # トピック
          - MQTT_ROUTE_NAME=MQTT_Route # 自分のADSルータ名
    ```

services::tc31-xar::environment
  : TwinCAT HMI 関連の設定
    ```{code-block} yaml
    :caption: docker-compose.yaml_hmi_environment
    services:
      tc31-hmi:
        environment:
          # TF2000 server settings
          - HMI_ADMIN_PASSWORD=1 # 管理者パスワード
          - ALLOWED_ORIGINS=["^http://.+:2010", "^https://.+:2020"] # 宛先となるIPCのURLホスト名を定義。クライアントからの接続要求のURLに対して、正規表現でマッチしたものだけを受け付ける。
    ```

### SysStartupState.reg

TwinCATの環境パラメータは、`/etc/TwinCAT/3.1/TcRegistry.xml` に配置されています。このファイルへのエントリを登録する内容は`config/tc31-xar/SysStartupState.reg` で定義することでイメージ生成時に定義が反映されます。ここでは次の内容を定義しています。

System.StartupState
  : 起動時にどのモードで立ち上がるかを設定します。RUNモードの場合は`dword:00000005`、CONFIGモードの場合は`dword:0000000F`を設定します。

System.HeapMemSizeMB
  : ADSルータメモリとして確保可能な上限のメモリを設定です。`"HeapMemSizeMB"=dword:<heapメモリサイズ MByte>` の書式で定義してください。たとえば、512MByteのヒープメモリ領域を確保しておく場合は、`dword:00000200`と記述します。

EventLogger.OsEventLog.TypeSupported
  : TwinCATイベントエラーやメッセージをLinuxのログシステムと連携する設定です。全て連携する場合は`"TypesSupported"=dword:00000003` を定義します。詳細は、 {ref}`section_container_logging_relate_with_journal` をご覧ください。

    ```{code-block} ini
    :caption: config/tc31-xar/SysStartupState.reg
    :name: code_sys_startup_state_reg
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

#### ファイヤウォールの設定

Beckhoff RT Linuxで使用されているファイヤウォールは、nftablesです。ホストOS（コンテナではなくBeckhoff RT Linux本体）の `/etc/nftables.conf.d/` 以下に、conf の拡張子を持つファイルを準備し、この中にプロトコル毎のパケットの通過許可、禁止設定等を行います。

60-mosquitto-container.conf
  : mosquittoコンテナ向けのMQTTプロトコルのTCPポート1883の転送とインバウンドを許可設定します。

    ```{code-block}
    :caption: /etc/nftables.conf.d/60-mosquitto-container.conf
    :name: code_nftables_mqtt

    table inet filter {
      chain input {
        tcp dport 1883 accept
      }
      chain forward {
        type filter hook forward priority 0; policy drop;
        tcp sport 1883 accept
        tcp dport 1883 accept
      }
    }
    ```

20-hmi.conf
  : TwinCAT HMIサーバのSSL/TLSのみの接続を許可します。TCPポート2020への転送とインバウンドを許可設定します。

    ```{code-block}
    :caption: /etc/nftables.conf.d/20-hmi.conf
    :name: code_nftables_tchmi

    table inet filter {
        chain input {
            # accept TcHmi Server
            tcp dport 2020 accept
        }
      chain forward {
        type filter hook forward priority 0; policy drop;
        tcp sport 2020 accept
        tcp dport 2020 accept
      }
    }
    ```

設定反映には次のコマンドを発行してください。

```{code} bash
sudo systemctl reload nftables
```

(section_ads_over_mqtt_xae)=
### コンテナのXARに接続するためのXAEの設定

作成したコンテナは、ADS-over-MQTTを通じてXAEからアクセスすることができます。設定方法は {ref}`xae_ads_over_mqtt_gui_setting` をご覧ください。


## コンテナイメージのビルド

インターネットに接続して元となるコンテナイメージから新たにコンテナを作成する方法と、

```{code} bash
cd /opt/TC_XAR_HMI_Container_Sample
sudo docker compose up -d --build 
```

ビルドが終わったら、いちどコンテナを停止します。

```{code} bash
sudo docker compose down
```

そのあと、システムの docker サービスを再起動します。

```{code} bash
sudo systemctl restart docker
```

再度コンテナを起動します。

```{code} bash
sudo docker compose down
sudo docker compose up -d
```

## プロジェクトの書き込み

ここまでで、新規のTwinCAT XARと、HMIの環境が構築でき、XAEを通じてプロジェクトを書き込みできる準備が整いました。次の手順でプロジェクトを書き込んでください。

TwinCAT XAR
  : 1. ターゲットを `Um- tc-xar` へ変更します。
    1. ライセンスアクティベートを行って下さい。
    2. TwinCATプロジェクトのアクティブコンフィギュレーションを行ってください。

TwinCAT HMI
  : 1. 上部メニューバーの `TwinCAT HMI` から、 `Publish to TwinCAT HMI Server` を選択します。
      ![publish hmi](assets/publish_hmi.png){align=center}
    1. `New` を押して接続プロファイル名を指定してOKボタンを押します。
      ![alt text](assets/hmi_publish_profilename.png){align=center}
    2.  接続設定項目を入力  
      ![alt text](assets/publish_window.png){align=center}
        * Server: TwinCAT HMIサーバが稼働しているIPCのIPアドレスまたはホスト名
        * Password: docker-compose.yaml の `HMI_ADMIN_PASSWORD` で指定したパスワード
        * Certificate(Opt): SSL/TLSで接続する（https）のため、自己署名証明書または、認証局から得た証明書をアップロードしたものを選択  
    3. `Validate Connection` ボタンを押して接続確認  
      接続に成功すると、`Connection attempt successful.` と表示されます。
    4. `Publish` を押してデプロイ


### tc31-hmi サービスの再起動

TwinCAT HMIコンテナは、コンテナの停止処理時に初期状態からユーザプロジェクトを書き込んだことで発生した差分のファイルをバックアップする動作が働きます。このバックアップを取っておくことで、イメージのアップグレード時にコンテナボリュームを初期化してもプロジェクトデータを復活させることができます。

このため、プロジェクトデータ書き込み後は、必ずいちどコンテナを停止、再開させる必要があります。次のコマンドを実行してください。

```{code} bash
cd /opt/TC_XAR_HMI_Container_Sample
sudo docker compose restart tc31-hmi
```

## IPCを再起動して再接続確認

以上で、初期インストールは完了です。いちどIPCを再起動し、自動的にRUNモードで起動し、外部からブラウザにて `https://IPCのIPアドレス:2020/` でTwinCAT HMIへ接続でき、PLCプログラム等の操作ができることを確認してください。