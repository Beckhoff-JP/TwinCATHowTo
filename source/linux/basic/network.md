# ネットワーク

```{admonition} 概要
:class: tip
開発PC（TwinCAT XAE）からターゲットIPCへ接続（ADS通信）するためのIPアドレス設定と、EtherCAT通信を行うための準備作業です。リアルタイム性を確保するため、EtherCATで使用するLANポートはLinux OSの管理下から切り離し、TwinCAT専用のリアルタイムドライバへ割り当てる（バインドする）必要があります。
```

ネットワーク状態の確認
    : * `ip a` ：IPCに搭載されているLANポートの一覧（`eth0`、`enp2s0` など）と現在のIPアドレスを確認します。
      * `ping 192.168.1.100` ：開発PCや周辺機器とのネットワーク疎通を確認します（`Ctrl+C` で停止）。

静的IP（Static IP）の設定
    : * `sudo nano /etc/network/interfaces` ：ネットワーク設定ファイルを編集し、固定IPアドレスやサブネットマスクを割り当てます。

EtherCAT用NICのバインド
    : * `sudo TcRteInstall --list` ：認識されているLANポートと、現在割り当てられているドライバの一覧を表示します。
      * `sudo TcRteInstall --bind <NIC名>` ：指定したLANポートをLinux側から切り離し、TwinCATのリアルタイムドライバ（`vfio-pci`）に割り当てます。

## ネットワーク構成と設定

次のコマンドで、現状のネットワーク状態を確認できます。

```{code-block}
:caption: ip a コマンドの出力結果

$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether xx:xx:xx:xx:xx:90 brd ff:ff:ff:ff:ff:ff
    altname enp0s31f6
    altname enxxxxxxxxxxxx90
    inet 192.168.3.54/24 metric 1024 brd 192.168.3.255 scope global dynamic eno1
       valid_lft 79165sec preferred_lft 79165sec
    inet6 2400:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:8590/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 13902sec preferred_lft 12102sec
    inet6 fe80::xxxx:xxxx:xxxx:8590/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
4: enp4s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether xx:xx:xx:xx:xx:92 brd ff:ff:ff:ff:ff:ff
    altname enxxxxxxxxxxxx92
5: tap2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether xx:xx:xx:xx:xx:91 brd ff:ff:ff:ff:ff:ff
    inet 192.168.4.1/24 brd 192.168.4.255 scope global tap2s0
       valid_lft forever preferred_lft forever
    inet6 fe80::xxxx:xxxx:xxxx:8591/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
6: br-2f15f0d4d7ed: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether xx:xx:xx:xx:xx:c6 brd ff:ff:ff:ff:ff:ff
    inet 192.168.20.1/24 brd 192.168.20.255 scope global br-2f15f0d4d7ed
       valid_lft forever preferred_lft forever
    inet6 fe80::xxxx:xxxx:xxxx:25c6/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
7: br-9939f406222b: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether xx:xx:xx:xx:xx:d1 brd ff:ff:ff:ff:ff:ff
    inet 172.18.0.1/16 brd 172.18.255.255 scope global br-9939f406222b
       valid_lft forever preferred_lft forever
8: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether xx:xx:xx:xx:xx:f2 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
17: veth19c41b9@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-2f15f0d4d7ed state UP group default
    link/ether xx:xx:xx:xx:xx:1f brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::xxxx:xxxx:xxxx:301f/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
18: vethb44bb86@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-2f15f0d4d7ed state UP group default
    link/ether xx:xx:xx:xx:xx:4d brd ff:ff:ff:ff:ff:ff link-netnsid 1
    inet6 fe80::xxxx:xxxx:xxxx:f94d/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
19: vethe891b7f@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-2f15f0d4d7ed state UP group default
    link/ether xx:xx:xx:xx:xx:a9 brd ff:ff:ff:ff:ff:ff link-netnsid 2
    inet6 fe80::xxxx:xxxx:xxxx:eaa9/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
20: vethc9914ad@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-2f15f0d4d7ed state UP group default
    link/ether xx:xx:xx:xx:xx:f9 brd ff:ff:ff:ff:ff:ff link-netnsid 3
    inet6 fe80::xxxx:xxxx:xxxx:7ef9/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
```

デバイス命名規則は以下の順で表記されます。

* en: Ethernet（有線LAN）を示します。
* p/o: PCI（またはPCIe）バス(p)または、オンボード(o)に接続されていることを示します。
* 1: バス番号（Bus）
* s0: スロット番号（Slot）


(section_linux_set_fixed_ipaddr)=
## 固定IPアドレスを設定する

CX82xx の初期納入時はDHCPによる自動IP割り当て設定となっています。前節までの手順でIPv6のIPアドレスを調べましたのでこのアドレスでログインはできていますが、IPv4アドレスを調べたり、固定IPを設定するには Linux のネットワーク設定が必要です。この手順についてご説明します。

### 現在のIPアドレスを調べる

IP層を構成したり設定を調査するネットワークコマンドは、Windowsでは `ipconfig` コマンド、TwinCAT BSDでは、net-tools系の `ifconfig` コマンドですが、Linuxでは `iproute2` 系の `ip` コマンドが主流です。コマンドが無ければ次のとおり `iproute2` をインストールします。

```{code} bash
$ sudo apt install iproute2
```

インストールが終わるとipコマンドが使用できる状態となります。`ip a` コマンドでネットワークのコンフィギュレーションを調べます。

```{code} bash
$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: end0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:01:05:**:**:** brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.10/24 metric 1024 brd 192.168.1.255 scope global dynamic end0
       valid_lft 67246sec preferred_lft 67246sec
    inet6 2400:2653:ca21:7800:201:5ff:fea3:e942/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 14060sec preferred_lft 12260sec
    inet6 fe80::201:5ff:fea3:e942/64 scope link
       valid_lft forever preferred_lft forever
3: tctap0: <BROADCAST,MULTICAST> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether 00:01:05:a4:d3:d6 brd ff:ff:ff:ff:ff:ff
```

上記のとおり、`end0` というネットワークインターフェースカードに `192.168.1.10` が割り当てられていることがわかります。

### 固定IPアドレスの設定

IPアドレスに関する設定は `/usr/lib/systemd/network` 以下にあります。初期状態ではこの下に `020-wired.network` があり、IPアドレスやルーティング設定はDHCPによる自動割り当てが有効となっています。

```{code} toml
$ cat 020-wired.network
[Match]
Name=en* eth*

[Network]
DHCP=yes
LinkLocalAddressing=yes

[DHCPv4]
ClientIdentifier=mac
```

固定IPを設定する場合、このファイルを直接書き換えるのではなく、`/etc/systemd/network` 以下に定義したファイルでカスタム設定を行い、この設定ファイルで設定が上書きされます。

{bdg-link-info}`参考Infosys <https://infosys.beckhoff.com/content/1033/beckhoff_rt_linux/20793625995.html?id=3379311017365700743>`

よって、`touch`コマンドにて定義ファイルを新規作成します。

```{code} bash
$ sudo touch /etc/systemd/network/10-end0-static.network
```

次に`nano`エディタで作成した定義ファイルを編集します。

```{code} bash
$ sudo nano /etc/systemd/network/10-end0-static.network 
```

あらかじめ `ip a` コマンドで一覧させたネットワークカードのうち、設定したい対象のカード（今回の例では `end0` ）を `Match.Name` に指定し、`Network` セクションにIPアドレスとネットワークアドレスセグメント、および、ゲートウェイアドレスを設定します。

```{code-block} ini
:caption: /etc/systemd/network/10-end0-static.network

[Match]
Name=end0

[Network]
Address=192.168.3.45/24
Gateway=192.168.3.1
```

```{admonition} ネットワークアドレスセグメント指定について
:class: tip

`/24` は、ネットワークアドレスを示すbit数を指定しています。`192.168.3.45` は、8bit x 4桁 でIPアドレスを表しますが、上位 24 bit がネットワークアドレス、つまり、`192.168.3` までがネットワークアドレスであることを示します。

このため、上位 24bit が同一のIPアドレス同士であれば、Gatewayで指定したルータを経由せずとも直接通信することができます。
```

```{warning}
キーはすべて先頭大文字です。大文字小文字を間違えますと認識しなくなりますのでご注意ください。
```

````{admonition} 設定ファイル名と実行順序
:class: important

`/etc/systemd/network` 以下に作成した設定ファイルの中でどの順序で実行されるかはファイル名に依存します。先頭が`10-`から始まるように2桁数字としている理由は、文字列の数値順でソートされた順に定義ファイルが読み込まれるためです。

なお、`[Match]`セクションで定義する`Name`キーに指定するインターフェースデバイス名はワイルドカード`*`が使用できます。たとえば、`end*` とした場合、`end0`や`end1`のどちらにもマッチします。

このようなワイルドカードを用いたデフォルト設定と、特定ネットワークカードに対して特化する設定を混在させる場合、次の通り`10-`のデフォルト設定が反映されたあとに`11-`の設定を反映するようにファイル名を決めていただく必要があることをご留意ください。

```{code-block} bash
10-end-default.network
11-end0-static.network
11-end1-static.network
```
また、あくまでも文字列でのソートとなります。次のケースでは`2`から始まる文字の方が大きいため、`2-end-default.network`の設定が優先されてしまいます。

```{code-block} bash
2-end-default.network
10-end0-static.network
```

このため、`10-end0-static.network` をあとから実行させるには桁数を揃えてゼロサプレスとする必要があります。

```{code-block} bash
02-end-default.network
10-end0-static.network
```

なお、冒頭でご説明したとおり `systemd-networkd` システムの初期化実行順は、まず、`/usr/lib/systemd/network` フォルダ以下の設定ファイル群が処理され、その後、`/etc/systemd/network` 以下の設定ファイル群が処理されます。ディレクトリ毎にバッチ式に処理されますので、ディレクトリ間において実行順を考慮した命名規則としていただく必要はありません。

````


設定が完了したら、次のとおりネットワークサービスを再起動するコマンドを発行して設定を反映させます。

```{code} bash
$ sudo networkctl reload
```

SSH経由では一度ネットワークが切断されますので、設定した新しいIPアドレスにて再度接続を試みてください。

``` powershell
PS > ssh Administrator@192.168.3.45
```

## 外部からIPCのIPアドレスを推測する

IPC側にコンソール（ディスプレー）が無い場合、外部に接続したWindows PCから接続したEthernetポートのIPアドレスを検索します。WindowsのPower shellからコマンドを入力して調べます。

1. IPv6のマルチキャストPingでキャッシュを更新する

    Windowsが対象機器とまだIPv6通信を行っていない場合、キャッシュにエントリが存在しません。リンクローカルの全ノード宛マルチキャストアドレス（ff02::1）にPingを送信して応答を促します。
    ```{code} powershell
    ping -6 ff02::1
    ff02::1 に ping を送信しています 32 バイトのデータ:
    要求がタイムアウトしました。
    要求がタイムアウトしました。

    ff02::1 の ping 統計:
        パケット数: 送信 = 2、受信 = 0、損失 = 2 (100% の損失)、
    Ctrl+C
    ```
   数回の「要求がタイムアウトしました。」を確認してから CTRL + C で中断させてください。

2. Get-NetNeighborを実行してBeckhoff製のIPCのMACアドレスを持つホストを検索します。

    ```{code} powershell
    PS> Get-NetNeighbor -LinkLayerAddress 00-01-05* -AddressFamily IPv6
    ifIndex IPAddress                                          LinkLayerAddress      State       PolicyStore
    ------- ---------                                          ----------------      -----       -----------
    23      ****::***:***:***:***                              00-01-05-**-**-**     Stale       ActiveStore
    ```

## SSHを使った外部からのリモート接続

1. 応答のあったIPAddress部分を参照して、次の通りSSHで接続を行います。

    初回接続時は自己署名証明書で接続するか確認されます。`yes` を入力して接続してください。

    ```{code} powershell
    PS > ssh Administrator@****::***:***:***:***     <----- Administratorユーザで IPv6 のIPアドレスを指定してSSH接続
    The authenticity of host '****::***:***:***:*** (****::***:***:***:***)' can't be established.
    ED25519 key fingerprint is SHA256:********************************************.
    Are you sure you want to continue connecting (yes/no/[fingerprint])?  <--- "yes" 
    ```

    これにて鍵交換が行われます。登録されたフィンガープリントは下記のファイルで記憶されます。
    
    ```
    %HOMEPATH%\.ssh\kown_hosts
    ```

    つづいてAdministratorのパスワード入力を求められます。工場出荷時は `1` です。

    ``` bash
    Warning: Permanently added '****::***:***:***:***' (ED25519) to the list of known hosts.
    Administrator@****::***:***:***:***'s password: <----- 工場出荷パスワード "1" を入力
    Linux BTN-000tr9xa 6.14.9-rt3-bhf2 #1 SMP PREEMPT_RT Fri May 30 13:39:56 UTC 2025 aarch64

    The programs included with the Debian GNU/Linux system are free software;
    the exact distribution terms for each program are described in the
    individual files in /usr/share/doc/*/copyright.

    Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
    permitted by applicable law.
    Last login: Tue Jul 29 01:48:24 2025 from 192.168.###.###
    Administrator@BTN-000*****:~$
    ```

    上記で接続ができましたので、bash上で様々な操作が可能です。

2. 接続を終えるときは、次のとおり `exit` コマンドを発行してください。

    ``` bash
    Administrator@BTN-000*****:~$ exit
    logout
    Connection to ****::***:***:***:*** closed.
    PS >
    ```

```{tip}
接続後は様々なテキスト形式の設定ファイルを編集してサーバの設定を行います。ターミナル上で利用可能なテキストエディタは、`vi` および、 `nano` です。使い方がより直感的なのは `nano`, キー操作を多用し、操作効率が高いエディタは `vi` です。本ドキュメントでは、主に `nano` を使った例でコマンド紹介します。
```

```{warning}
デフォルトではこのように最初の一度だけ簡易的な鍵交換を行うだけで以後疎通できるようになりますが、sshサーバの設定によってあらかじめ公開鍵交換を行ったノードのみを受け付けることができるセキュリティ設定にすることも可能です。
```

## ファイアウォール

システムの起動時に自動的にルールが読み込まれるよう、systemd サービスを有効化します。

```{code-block} bash
sudo systemctl enable --now nftables
```

サービスの状態は以下のコマンドで確認します。

```{code-block} bash
sudo systemctl status nftables
```

### 基本概念（階層構造）

nftables は以下の3層構造でルールを管理します。

テーブル (Table)
: ルールを格納する最上位のコンテナです。アドレスファミリ（`ip`、`ip6`、`inet` など）を指定します。IPv4 と IPv6 をまとめて扱う場合は `inet` を使用します。

チェイン (Chain)
: テーブル内に作成され、パケットを評価するタイミング（フック：`input`、`forward`、`output`）と優先度（`priority`）、デフォルトポリシー（`accept` または `drop`）を定義します。

ルール (Rule)
: チェイン内に記述する具体的な条件とアクションです（例：SSHポートへのアクセスを許可する）。

(nftables-config)=
### 基本的な設定ファイルの作成

基本設定ファイルは `/etc/nftables.conf` に配置されており、さらにそこから、各サービス向けに用意されたカスタム定義ファイルを配置 `/etc/nftables.conf.d/` が用意されています。ここに必要なファイアウォール設定を定義します。

```{code-block} bash
$ ls /etc/nftables.conf.d/
00-basic.conf  50-ipc-diagnostics.conf  60-grafana.conf              60-plchmiweb-container.conf
20-hmi.conf    50-tcsystemservice.conf  60-iotdb.conf                61-opcua-container.conf
30-loki.conf   60-eoe.conf              60-mosquitto-container.conf  90-mdns.conf
```

Beckhoff RT Linuxインストール時点でデフォルトで有効となっている設定は以下のとおりです。

00-basic.conf
    : IPv6における ping の許可や、localhost に対する全てのアクセス、SSHポート22の外部からのアクセスが許可されています。

50-ipc-diagnostics.conf
    : ベータ版では未だ未実装ですが、デバイスマネージャのWEBサービスがSSL-http （ポート443）で提供される予定なので、443ポートが許可されています。

50-tcsystemservice.conf
    : XAEとの接続に使うADSポート（TCP 8016, UDP 48899）を許可しています。

#### 基本設定例

設定例として `00-basic.conf` の中身をご紹介します。この設定は、**「必要な通信（SSHとICMP）と自分から始めた通信の戻りだけを許可し、それ以外の外部からのアクセスをすべて遮断する」** という、サーバー向けの非常に標準的で安全なファイアウォール（ステートフル・パケットフィルタリング）のルールです。

```{code-block} nft
:caption: /etc/nftables.conf.d/00-basic.conf
:linenos:

table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;

    # accept traffic originated from us
    ct state {established, related} accept
    iifname "lo" accept

    # ICMP
    ip protocol icmp accept
    ip6 nexthdr icmpv6 accept

    # accept SSH connections (required for a server)
    tcp dport 22 accept
  }

  # Allow all outgoing connections.
  chain output {
    type filter hook output priority 0;
    accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;

    # accept traffic originated from us
    ct state {established, related} accept

    # always forward ICMPv6
    ip6 nexthdr icmpv6 accept
  }
}
```

他にも、IPフォワーディングやNAT設定など、パケットを制限するだけではなく、加工することも可能です。{ref}`section_eoe_on_linux` の応用例をご参考ください。EoE（Ethernet over EtherCAT）はEtherCATに割り当てた仮想ポートのIPアドレスを経由してEoEターミナルの先のホストと通信する設定です。外部からアクセスする際にEoEネットワークのネットワークアドレスに変換する設定などを紹介しています。


### ルールの検証と適用

#### 構文チェック（ドライラン）

設定を適用する前に、文法エラーがないか必ず確認します。何も出力されなければ構文は正常です。

```{code-block} bash
sudo nft -c -f /etc/nftables.conf
```

#### 設定の適用（リロード）

`systemctl` を使用して設定を再読み込みします。

```{code-block} bash
sudo systemctl reload nftables
```

### よく使う運用コマンド

日常の運用やデバッグで使用する主な `nft` コマンドの一覧です。

```{list-table} 主な nft コマンド一覧
:header-rows: 1
:widths: 40 60

* - 操作内容
  - コマンド
* - 現在の全ルールを表示
  - `sudo nft list ruleset`
* - ハンドル番号付きで表示（削除時に便利）
  - `sudo nft -a list ruleset`
* - 特定テーブルのルールを表示
  - `sudo nft list table inet filter`
* - 一時的にルールを追加（例：8080番ポート許可）
  - `sudo nft add rule inet filter input tcp dport 8080 accept`
* - ハンドル番号を指定してルールを削除
  - `sudo nft delete rule inet filter input handle <番号>`
* - 全ルールを一時的にクリア（緊急時）
  - `sudo nft flush ruleset`
```

```{note}
`nft add rule` などでコマンドラインから直接追加したルールは**一時的**なものです。再起動後も維持したい場合は、必ず {ref}`nftables-config` のように `/etc/nftables.conf` へ追記してください。
```

### トラブルシューティング・移行時の注意点

```{warning}
**SSHロックアウトの防止**

リモートサーバーで `policy drop` を適用する際は、必ず `tcp dport 22 accept`（または変更後のSSHポート）と `ct state established,related accept` が含まれていることを `nft -c -f` で確認してから適用してください。
```

```{caution}
**他ツールとの競合について**

* **iptables との競合**: Debian trixie では `iptables` コマンドも内部的に `iptables-nft`（nftablesバックエンド）として動作します。旧来の `iptables` スクリプトや Docker などのツールが独自にルールを追加している場合、`flush ruleset` を実行するとそれらのルールも消去されるため注意が必要です。
* **UFW / firewalld との併用**: `ufw` や `firewalld` を利用している場合、それらが内部で nftables を管理します。`/etc/nftables.conf` を直接編集する運用と混在させないでください。
```