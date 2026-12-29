# リバースプロキシの活用

TF2000などのWEBサービスを提供するコンテナが複数あり、これらをセキュアに公開するためには個別のCSR管理が必要になります。

これらの手間を低減するには、コンテナ内部のWEBサービスのストリームを、フロントエンドとなるプロキシサービスを経由して公開する方法が挙げられます。CSRおよびSSL/TLS証明書はこのプロキシサーバのみに割り当て、コンテナオーケストレーション内部の構成は複数のサーバを隠蔽することができます。

複数のWebサービスコンテナ（TwinCAT HMI Serverなど）を1つのリバースプロキシ（Nginx）配下に集約し、サブドメイン方式でHTTPS公開するための構成・設定手順を説明します。

## システム構成概要

外部（クライアントPC）からのHTTPS通信（TCP 443）をリバースプロキシで一元的に終端し、アクセス先のサブドメインに応じて各WebコンテナのHTTPポートへ通信を振り分けます。

:::{list-table} 対象サービスとルーティング一覧
:header-rows: 1

* - アクセスURL（サブドメイン）
  - 転送先コンテナ名
  - 転送先IPアドレス・ポート
* - `https://hmi1.example.local`
  - `tc31-hmi-1`
  - `http://192.168.20.3:2020`
* - `https://hmi2.example.local`
  - `tc31-hmi-2`
  - `http://192.168.20.4:2020`
:::

:::{note}
本手順では、複数のサブドメインを1枚のSSL/TLSサーバー証明書で運用するため、SAN（Subject Alternative Name）拡張属性を付与したCSR（証明書署名要求）を作成します。
:::

## 秘密鍵およびSAN付きCSRの作成

ホストOS上の作業ディレクトリ（例：`/opt/nginx/certs`）にて、OpenSSLを使用して秘密鍵とCSRを生成します。

### SAN設定ファイルの作成

複数のサブドメインと組織情報（Distinguished Name）を定義した設定ファイル `san.cnf` を作成します。

```ini
[req]
default_bits       = 2048
prompt             = no
default_md         = sha256
req_extensions     = req_ext
distinguished_name = dn

[dn]
C  = JP
ST = Kanagawa
L  = Yokohama-shi
O  = "Beckhoff Automation Co., Ltd."
CN = hmi1.example.local

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1 = hmi1.example.local
DNS.2 = hmi2.example.local
```

:::{tip}
組織名（`O`）にカンマ（`,`）が含まれる場合は、構文エラーを防ぐためにダブルクォーテーションで囲んで記述してください。
:::

### 秘密鍵とCSRの生成

作成した `san.cnf` を指定して秘密鍵（`server.key`）およびCSR（`server.csr`）を生成します。

```bash
# 秘密鍵の生成
openssl genrsa -out server.key 2048

# SAN付きCSRの生成
openssl req -new -key server.key -out server.csr -config san.cnf

# 生成されたCSRの内容確認（SANにDNS.1とDNS.2が含まれていることを確認）
openssl req -text -noout -in server.csr
```

### サーバー証明書の取得

生成した `server.csr` を認証局（または社内CA）へ提出し、サーバー証明書（`server.crt`）を取得します。

検証環境などで自己署名証明書を作成する場合は、以下のコマンドで代替できます。

```bash
openssl x509 -req -in server.csr -signkey server.key -out server.crt -days 365 -extensions req_ext -extfile san.cnf
```

## Nginxリバースプロキシの設定

取得した証明書および秘密鍵を使用してHTTPS通信を受け付け、各Webコンテナへプロキシする設定ファイルを作成します。

### 設定ファイルの作成

Nginxの設定ファイル（例：`/opt/nginx/conf.d/default.conf`）に以下を記述します。TwinCAT HMIのリアルタイム通信に対応するため、WebSocketのアップグレードヘッダー転送設定を含めています。

```nginx
# WebSocketのConnectionヘッダー制御用マップ
map \(http_upgrade\)connection_upgrade {
    default upgrade;
    ''      close;
}

# 1台目: tc31-hmi-1 (hmi1.example.local)
server {
    listen 443 ssl;
    server_name hmi1.example.local;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    location / {
        proxy_pass http://192.168.20.3:2020;

        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;

        # WebSocket通信用設定
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection \$connection_upgrade;
        proxy_read_timeout 86400;
    }
}

# 2台目: tc31-hmi-2 (hmi2.example.local)
server {
    listen 443 ssl;
    server_name hmi2.example.local;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    location / {
        proxy_pass http://192.168.20.4:2020;

        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;

        # WebSocket通信用設定
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection \$connection_upgrade;
        proxy_read_timeout 86400;
    }
}
```

## ネットワークおよび動作確認

設定完了後、名前解決および通信経路の確認を行います。

### 名前解決の設定

クライアントPCから `hmi1.example.local` および `hmi2.example.local` へアクセスした際、どちらもリバースプロキシ（Nginx）が稼働しているホストのIPアドレスへ解決されるよう、DNSサーバーまたはクライアントPCの `hosts` ファイルにレコードを登録します。

### 接続確認手順

1. Nginxの設定構文チェックと再読み込みを実行します。
2. クライアントPCのブラウザから `https://hmi1.example.local` および `https://hmi2.example.local` へアクセスします。
3. それぞれのTwinCAT HMI画面が表示され、SSL証明書エラー（ドメイン不一致）が発生しないこと、およびPLCとのリアルタイム通信が正常に機能することを確認します。

:::{warning}
NginxをDockerコンテナとして稼働させる場合は、転送先の各Webコンテナ（`192.168.20.3` および `192.168.20.4`）と通信可能なDockerネットワークに所属させてください。
:::