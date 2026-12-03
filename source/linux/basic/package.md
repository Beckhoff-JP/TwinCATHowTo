# ソフトウェアとパッケージ管理（apt）

```{admonition} 概要
:class: tip
WindowsのようにWebサイトからインストーラ（`.exe`）をダウンロードするのではなく、`apt` と呼ばれるパッケージ管理コマンドを使ってソフトウェアの導入・更新を行います。TwinCATの追加機能（TFxxxx）をインストールする際にもこの仕組みを利用します。
```

パッケージ操作の基本
    : * `sudo apt update` ：サーバーから最新のソフトウェア一覧情報を取得し、ローカルのリストを更新します。
      * `sudo apt upgrade` ：インストール済みのソフトウェアを一括で最新版に更新します。
      * `sudo apt install <パッケージ名>` ：指定したソフトウェアやTwinCAT機能（例：`tf1200-ui`）をインストールします。
      * `sudo apt remove <パッケージ名>` ：不要になったソフトウェアをアンインストールします。

Beckhoffリポジトリの認証と検索
    : * `ls /etc/apt/auth.conf.d/` ：myBeckhoffアカウントの認証情報が格納されている設定ディレクトリを確認します。
      * `apt search tf` ：インストール可能なTwinCAT関連パッケージ（TFxxxx）をキーワード検索します。

## パッケージマネージャの設定

Beckhoffの各種製品ソフトウェアは、事前にご登録いただきましたログイン名、およびパスワードを通して debian の apt パッケージマネージャを通じて取得できます。従いまして、事前に[my beckhoff](https://www.beckhoff.com/en-en/mybeckhoff-registration/index.aspx)からユーザアカウントを作成してください。その上でパッケージリスト、およびインストール済みパッケージを最新のものに更新します。

パッケージリストとは、取得可能なパッケージと、そのバージョンが定義されたデータベースです。以下に示す `/etc/apt/sources.list.d` に定義したサーバおよびそのリポジトリからインストール可能なパッケージの目録をダウンロードします。この上で、希望する個々のパッケージをインストールすることが可能になります。

まずは、パッケージのサーバ、およびリポジトリの設定を行います。

1. Beckhoffパッケージサーバへの認証ファイルの定義

    ```{code} bash
    $ sudo nano /etc/apt/auth.conf.d/bhf.conf
    ```

    次の2つのサーバそれぞれに、my beckhoff で作成したユーザ名とパスワードを定義します。

    ```{code} yaml
    machine deb.beckhoff.com
    login <my beckhoffのBeckhoff カウント>
    password <my beckhkoffのログインパスワード>

    machine deb-mirror.beckhoff.com
    login <my beckhoffのBeckhoff カウント>
    password <my beckhkoffのログインパスワード>
    ```


```{admonition} これ以後の手順実施にはインターネットへの接続が必要です
:class: important

* 登録したサーバ、リポジトリへ接続する必要があるため、X001に接続したネットワークを通じてインターネットへの接続が必要です。
* インターネットへ接続するために固定IPが必要な場合、先に {ref}`section_linux_set_fixed_ipaddr` を参照してネットワーク設定を実施してください。
```

上記を正しく設定した上で、パッケージリストを最新に更新します。

```{code} bash
$ sudo apt update
```

続いて次のコマンドによってインストール済みのパッケージを更新したパッケージリストに基づいて最新のものにインストールします。

```{code} bash
$ sudo apt upgrade
```

最後に、TwinCATランタイムをIPCにインストールします。ARMプロセッサ搭載のIPCとそれ以外でインストールする必須パッケージが異なります。ARM以外のアーキテクチャでは、 `libtcrte` もインストールしてください。

ARMプロセッサ向け（CX8290等）
    : ```{code} bash
      $ sudo apt install tc31-xar-um
      ```

それ以外
    : ```{code} bash
      $ sudo apt install tc31-xar-um libtcrte
      ```

## インストールされたパッケージのプログラムの配置場所やサービスの探し方

IPC納品時に含まれていないパッケージを追加するまでの手順をご説明します。ここでは `TF1810 PLC HMI Web`
 を追加インストールするまでの手順を例にご説明します。

まず、`tf1810` というキーワードから、パッケージ名を検索します。 `apt search` コマンドを用います。

```{code} bash
$ sudo apt search tf1810
Sorting... Done
Full Text Search... Done
tf1810-plc-hmi-web/trixie-unstable,now 4.0.1.0-1 arm64 [installed]
  TF1810 | TC3 PLC HMI Web
```

上記から、パッケージ名は `tf1810-plc-hmi-web` であることが分かります。次の通りPLC HMI Webをインストールします。

```{code} bash
$ sudo apt install tf1810-plc-hmi-web
```

IPCを再起動して、tf1810が稼働しているかどうかを確認してみましょう。TF1810はWEBサーバを用いたPLC HMIソフトウェアです。したがって何等かのTCPポートでサービスを提供しているのか調べる必要があります。

インストールしたパッケージはどのディレクトリにどのようなファイルが追加されたかを一覧するには、次の通り`dpkg -L`コマンドを入力します。

```{code} bash
$ dpkg -L tf1810-plc-hmi-web
/.
/etc
/etc/TwinCAT
/etc/TwinCAT/3.1
/etc/TwinCAT/3.1/Components
/etc/TwinCAT/3.1/Components/Plc
/etc/TwinCAT/3.1/Components/Plc/Tc3PlcHmiWebService
/etc/TwinCAT/3.1/Components/Plc/Tc3PlcHmiWebService/Tc3PlcHmiWebService
/etc/TwinCAT/3.1/Target
/etc/TwinCAT/3.1/Target/StartManConfig
/etc/TwinCAT/3.1/Target/StartManConfig/tf1810-plc-hmi-web.xml
/usr
/usr/share
/usr/share/doc
/usr/share/doc/tf1810-plc-hmi-web
/usr/share/doc/tf1810-plc-hmi-web/changelog.Debian.gz
/usr/share/doc/tf1810-plc-hmi-web/copyright
```

この中で実行ファイルと思われるファイルは、`/etc/TwinCAT/3.1/Components/Plc/Tc3PlcHmiWebService/Tc3PlcHmiWebService` と思われます。（その他はテキストやディレクトリ）

次にこのプロセスが動作しているかどうか、と、そのプロセスIDを調べます。

```{code} bash
$ ps aux | head -n 1
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
$ ps aux | grep Tc3PlcHmiWebService
root         479  0.0  0.1   2324  1304 ?        S    Jul28   0:00 /bin/sh -c /etc/TwinCAT/3.1/Components/Plc/Tc3PlcHmiWebService/Tc3PlcHmiWebService -umRuntime=ux:/run/ams/tcsyssrv.ams.sock:32784
root         480  0.0  0.5 672364  5136 ?        Sl   Jul28   0:55 /etc/TwinCAT/3.1/Components/Plc/Tc3PlcHmiWebService/Tc3PlcHmiWebService -umRuntime=ux:/run/ams/tcsyssrv.ams.sock:32784
Adminis+   27762  0.0  0.1   3084  1356 pts/0    S+   02:46   0:00 grep Tc3PlcHmiWebService
```

上記によりプロセスIDは480であることがわかります。このプロセスが開いているファイルを一覧してみましょう。これを調べるコマンド `lsof` (LiSt Open Fileの略) がありますが、初期状態ではインストールされていませんのでインストールします。

```{code} bash
$ sudo apt install lsof
```

さっそく、このコマンドを使ってPID 480のプログラムが開いている全てのファイルを一覧してみましょう。

```{code}
$ sudo lsof -p 480
COMMAND   PID USER   FD      TYPE             DEVICE SIZE/OFF  NODE NAME
Tc3PlcHmi 480 root  cwd       DIR               0,28      122   256 /
Tc3PlcHmi 480 root  rtd       DIR               0,28      122   256 /
Tc3PlcHmi 480 root  txt       REG               0,28  1053688 27395 /etc/TwinCAT/3.1/Components/Plc/Tc3PlcHmiWebService/Tc3PlcHmiWebService
Tc3PlcHmi 480 root  mem       REG               0,27          27395 /etc/TwinCAT/3.1/Components/Plc/Tc3PlcHmiWebService/Tc3PlcHmiWebService (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27           3271 /usr/lib/aarch64-linux-gnu/libmd.so.0.0.5 (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27           3219 /usr/lib/aarch64-linux-gnu/libbsd.so.0.11.7 (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27          19099 /usr/lib/aarch64-linux-gnu/libc.so.6 (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27          19037 /usr/lib/aarch64-linux-gnu/libgcc_s.so.1 (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27          19102 /usr/lib/aarch64-linux-gnu/libm.so.6 (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27           4394 /usr/lib/llvm-14/lib/libc++abi.so.1.0 (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27           4395 /usr/lib/llvm-14/lib/libunwind.so.1.0 (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27           4393 /usr/lib/llvm-14/lib/libc++.so.1.0 (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27          27231 /usr/lib/libTcSystemUm.so (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27          27135 /usr/lib/libTcAdsDll.so (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27           3328 /usr/lib/aarch64-linux-gnu/libuuid.so.1.3.0 (path dev=0,28)
Tc3PlcHmi 480 root  mem       REG               0,27          19096 /usr/lib/aarch64-linux-gnu/ld-linux-aarch64.so.1 (path dev=0,28)
Tc3PlcHmi 480 root    0r      CHR                1,3      0t0     4 /dev/null
Tc3PlcHmi 480 root    1u     unix 0x000000000058bd30      0t0  5565 type=STREAM (CONNECTED)
Tc3PlcHmi 480 root    2u     unix 0x000000000058bd30      0t0  5565 type=STREAM (CONNECTED)
Tc3PlcHmi 480 root    3u     unix 0x000000004619dfeb      0t0  5722 type=STREAM (CONNECTED)
Tc3PlcHmi 480 root    4u     unix 0x00000000f3c5e3ee      0t0  5725 type=STREAM (CONNECTED)
Tc3PlcHmi 480 root    5u  a_inode               0,15        0    32 [eventfd:0]
Tc3PlcHmi 480 root    6u  a_inode               0,15        0    32 [eventpoll:5,7,8]
Tc3PlcHmi 480 root    7u  a_inode               0,15        0    32 [timerfd]
Tc3PlcHmi 480 root    8u     IPv4               5728      0t0   TCP *:42341 (LISTEN)
```

さて、もう少し絞りこんで、開いているファイルのうち、ソケット待ち受け（LISTEN）しているものだけを抽出します。

```{code}
$ sudo lsof -p 480 | grep LISTEN
Tc3PlcHmi 480 root    8u     IPv4               5728      0t0   TCP *:42341 (LISTEN)
```

この通り、 **42341** ポートで待ち受けていることがわかります。

次に、このポートが外部からアクセスできるようにするにはファイヤウォールで受信を許可する必要があります。Linuxにおけるファイヤウォールは、 `nftables` と呼ばれています。設定は、`/etc/nftables.conf.d` 以下に個々に`.conf` ファイルを作成し、ポートの許可、禁止設定を行います。

既に、次の通りポートが許可された設定になっています。

00-basic.conf
    : IPv6における ping の許可や、localhost に対する全てのアクセス、SSHポート22の外部からのアクセスが許可されています。

50-ipc-diagnostics.conf
    : ベータ版では未だ未実装ですが、デバイスマネージャのWEBサービスがSSL-http （ポート443）で提供される予定なので、443ポートが許可されています。

50-tcsystemservice.conf
    : XAEとの接続に使うADSポート（TCP 8016, UDP 48899）を許可しています。

以上に加えて、次のファイルを作成します。

```{code-block} nginx
:caption: 99-plchmiweb.conf
table inet filter {
  chain input {
    # accept IPC Diagnostics
    tcp dport 42341 accept
  }
}
```

設定ファイルを保存したら一度IPCを再起動してください。

以上により、URL `http://192.168.3.45:42341/Tc3PlcHmiWeb/Port_851/Visu/webvisu.htm` にて外部からPLC HMI Webにアクセスすることができるようになりました。

```{admonition} セキュリティ上の問題
:class: warning

ここまで示した手順では、PLC HMI Web内臓のWEBサーバを直接外部公開するものです。この方法ではアクセスポートが公開されているため、外部からの攻撃を受けやすくなったり、SSLによる暗号化通信ができません。

そこで、中間にリバースプロキシサーバを設置することでこの問題を解消できます。設置方法は {ref}`chapter_reverse_proxy_nginx` を参照ください。

この設定を行った場合、42341 ポートによるTF1810への直接アクセスは不要となります。 `/etc/nftables.conf.d/99-plchmiweb.conf`　を削除してこのポート開放を停止してください。
```
