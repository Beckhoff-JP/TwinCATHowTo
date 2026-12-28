# アップグレード

コンテナ稼働後もプロジェクトデータの改変は発生します。コンテナの運用のメリットとしては、次の2つのレベルで完全に同じ環境を再現できる点にあります。つまり、開発環境において十分にテストした環境が、本番環境において複雑なインストール手順を経ることなく再現することができます。

コンテナイメージ
    : 同じコンテナイメージを使う限り、コンテナの基本パッケージ集や、TwinCATのコンポーネント（tc31-xar-umやTF2000サーバ等）のパッケージのバージョンが完全に同一であることが保証されます。セキュリティ脆弱性を含むバージョンアップなどが発生した場合、反映するためにはコンテナイメージの書き換えを行うことで対応できます。

TwinCATプロジェクトデータ
    : TwinCAT XARのプロジェクトデータや、HMIの作画データなど、TwinCAT XAE上で生成したデータの更新は、ディレクトリの差し替えで対応できるようにします。ただし、 **コンテナイメージのバージョンとの組み合わせは一致させる必要があります**。開発環境で十分にテストしたコンテナイメージと同じイメージを使用した上で、プロジェクトデータの更新を実施してください。

## 現在稼働中のコンテナイメージにアップグレード可能なパッケージが含まれるか確認する方法

開発環境において配布する前には、コンテナイメージの改変の必要性について調べる必要があります。前回作成したコンテナイメージが現在稼働している状態において、インターネットに接続された環境であれば、どのパッケージが更新可能か調べることができます。

本リポジトリに含まれるlist-upgrable.sh は、これらの更新可能なパッケージを一覧するを次の通り実行可能にするスクリプトです。まずは初回、次のコマンドを発行し、このスクリプトを実行可能な状態にパーミッションを変更してください。

```{code} bash
cd /opt/TC_XAR_HMI_Container_Sample
sudo chmod +x list-upgradable.sh
```

現在稼働中のコンテナ一覧は次のコマンドで確認できます。

```{code} bash
sudo docker ps
[sudo] password for Administrator:
CONTAINER ID   IMAGE                      COMMAND                  CREATED      STATUS                 PORTS                                                                                                                      NAMES
f89baf002570   tc31-hmi:latest            "/bin/sh /app/entryp…"   3 days ago   Up 8 hours (healthy)                                                                                                                              tc31-hmi
353ef2e49ae7   tc31-xar-motion:latest     "/bin/sh /app/entryp…"   3 days ago   Up 8 hours (healthy)   0.0.0.0:2010->2010/tcp, [::]:2010->2010/tcp, 8016/tcp, 0.0.0.0:2020->2020/tcp, [::]:2020->2020/tcp, 48898/tcp, 48899/udp   tc31-xar
ec31b0305fbd   eclipse-mosquitto:latest   "/docker-entrypoint.…"   3 days ago   Up 8 hours (healthy)   0.0.0.0:1883->1883/tcp, [::]:1883->1883/tcp                                                                                mosquitto
633243bce5d5   louislam/dockge:1          "/usr/bin/dumb-init …"   3 days ago   Up 8 hours (healthy)   0.0.0.0:5001->5001/tcp, [::]:5001->5001/tcp                                                                                dockage-dockge-1
```

この **一番右端のNAMES列がコンテナ名** となります。次の通り`list-upgradable.sh <コンテナ名>` でスクリプトを実行してください。

```bash
sudo ./list-upgradable.sh tc31-xar # xarの一覧
sudo ./list-upgradable.sh tc31-hmi # hmiの一覧
```

次のように一覧されます。

```bash
$ sudo ./list-upgradable.sh tc31-xar
=== Upgradable Packages (tc31-xar / image: tc31-xar-motion:latest) ===
adstool                             113.0.35-1 -> 113.0.39-1
libadscomm                          4026.30.35-1 -> 4026.31.13-1
tc31-xar-um                         4026.30.35-1 -> 4026.31.13-1
tcsysconf                           4026.30.35-1 -> 4026.31.13-1
tf5000-nc-ptp-xar                   3.1.5056-1 -> 3.1.5057-1
$ sudo ./list-upgradable.sh tc31-xar
=== Upgradable Packages (tc31-xar / image: tc31-xar-motion:latest) ===
# アップグレードするものが無ければ何も表示されません
```

もし、インストールされている全てを一覧したい場合は、次のとおり `-a` オプションをコンテナ名の前に付加します。

```bash
sudo ./list-upgradable.sh -a tc31-xar
```

つまり、これらのバージョンが全て一致したコンテナイメージを本番環境にも配布する必要があります。

## コンテナイメージのアップグレード

まず、開発用のDocker環境においてコンテナのイメージをアップグレードします。インターネットが接続されている環境で次のコマンドを入力してください。

```bash
cd /opt/TC_XAR_HMI_Container_Sample
sudo docker compose build --no-cache 
```

続いてすべてのコンテナを停止します。

```bash
sudo docker compose down
```

そのあと、一度 docker サービスを再起動します。

```bash
sudo systemctl restart docker
```

再度コンテナを起動します。

```bash
sudo docker compose down
sudo docker compose up -d
```


## コンテナイメージの配布方法

開発用のDocker環境でビルドしたコンテナイメージを配布するには、この節で示す手順のとおりイメージをアーカイブファイルとしてエクスポートし、本番となるDocker環境においてインポートします。

コンテナイメージのエクスポート、インポートは、個々のイメージ毎に独立して行う必要がありますので、ここではXARイメージである `tc31-xar-motion:latest` を例としてとりあげます。

### 開発用Docker環境での操作（イメージエクスポート）

`docker save` コマンドと `gzip` を組み合わせて、コンテナイメージを圧縮ファイル（`tc31-xar-motion.tar.gz`）として保存します。

```bash
docker save tc31-xar-motion:latest | gzip > tc31-xar-motion.tar.gz
```

出力された `tc31-xar-motion.tar.gz` と、起動に必要な `docker-compose.yml`（必要に応じて `.env` などの関連ファイル）を、任意の手段で拠点のコンピュータ環境へ転送します。

### 本番のDocker環境での操作（インポートと起動）

転送した `tc31-xar-motion.tar.gz` と `docker-compose.yml` を配置したディレクトリへ移動し、以下の手順でイメージの読み込みとコンテナの起動を行います。

#### イメージの読み込み

`docker load` コマンドを実行し、圧縮ファイルからDocker環境へイメージを取り込みます。

```bash
docker load -i tc31-xar-motion.tar.gz
```

```{note}
近年のDockerでは `.tar.gz` 形式を `-i` オプションで直接解凍しながら読み込むことができます。もし環境によって解凍エラーが発生する場合は、`gunzip -c tc31-xar-motion.tar.gz | docker load` を実行してください。
```

#### 読み込み結果の確認

`docker images` コマンドで、イメージが正しく登録されたか確認します。

```bash
docker images
```

一覧に `REPOSITORY` が `tc31-xar-motion`、`TAG` が `latest` として表示されていれば読み込みは完了です。

#### コンテナの起動と状態確認

`docker compose` を使用してコンテナをバックグラウンドで起動します。

```bash
docker compose up -d
```

起動後、`docker compose ps` コマンドを実行してコンテナの稼働状態を確認します。

```bash
docker compose ps
```

対象サービスのステータスが `Up`（または `running`）となっていれば、移行および起動は完了です。

## TwinCATプロジェクトデータの配布方法

他のコンテナ環境で十分にテストしたプロジェクトデータを配布してIPC上でアップグレードするには次の手順を踏んでください。

1. `docker compose down` でコンテナを停止する。
2. `config/tc31-xar/Boot/Plc/Port_851.bootdata` ファイルをバックアップ
3. `config` ディレクトリ以下を十分にテストされた開発用Docker環境で生成した同フォルダに差し替えます。
4. 2.でバックアップした `config/tc31-xar/Boot/Plc/Port_851.bootdata` を元の場所へ配置します。
5. `sudo docker compose up -d` でコンテナを起動します。


```{warning}
PLCインスタンスが複数ある場合、`Port_851.bootdata` だけではなく、`Port_852.bootdata` など、Portに続く番号が異なるものが複数存在する可能性があります。拡張子が `bootdata` の全てをバックアップしておいてください。
```

```
/opt/TC_XAR_HMI_Container_Sample
|-- config              # 改変可能なデータを配置するディレクトリ
|   |-- tc31-hmi　　　　 # コンテナインスタンス名　　　　　　　　
|   |  `-- conf                   <移植可 プロジェクトデータ。検証済みの開発マシンのconfディレクトリをそのまま移植
|   `-- tc31-xar        # コンテナインスタンス名
|       |-- Boot                  <移植可 プロジェクトデータ。検証済みの開発マシンのBootディレクトリをそのまま移植
|       |   `-- Plc
|       |       `-- Port_851.bootdata  <保護必要 PERSISTENT変数のデータが保存されているため、移植後のBootフォルダにコピーしておく必要がある。
|       `-- SysStartupState.reg   < 編集可能 HeapメモリサイズなどTwinCATの環境変数定義
```

```{warning}
* `persist`以下にも類似のディレクトリ構成がありますが、こちらは一切の変更行わないでください。
* 開発用のDocker環境のプロジェクトを移植する際には、コンテナイメージも同一でなければなりません。コンテナイメージの移植もセットで行うように運用してください。
```