(section_ads_routing)=
# ADSルータ

ADSルータは、TwinCAT上のTcCOMモジュール同士を通信するための役割を果たします。



TwinCATランタイムが非リアルタイム層と通信を行う際には、ソケットを通じた接続を行います。このソケット接続を行うソフトウェアをADSルータと呼びます。

場合、双方にADSルータソフトウェアが稼働している必要があり、このルータがホストアドレス（IPアドレスやホスト名）とAMS Net IDとの対応表を参照してルータ同士データの交換を行います。

よって、ADS通信でソケットを通してルータ間のコネクションを確立するためには、事前に相互のホスト同士のIPアドレスを基にルーティング設定をしておく必要があります。例えば次表のようにhost-Aとhost-BがADSで通信するには、相互にADSルータの機能を擁した上で、AMS NET IDを割り振っておく必要があります。

```{csv-table}
:header: ホスト名, IPアドレス, AMS NET ID

localhost, 127.0.0.1, 127.0.0.1.1.1
host-A, 192.168.20.3, 15.15.15.15.1.1
host-B, 192.168.20.4, 15.15.16.15.1.1
```

この上で、ルータ間の通信先を参照する定義ファイル  `StaticRoutes.xml` または、このディレクトリ以下に作成する `Routes` サブディレクトリ以下に配置した同じフォーマットのXMLファイルにてお互いのAMS NET IDとIPアドレスとの対応表を登録しておく必要があります。

```{code-block} XML
:caption: host-A（Windows）のルート設定 `C:\Program Files (x86)\Beckhoff\TwinCAT\3.1\Target\StaticRoutes.xml`

<?xml version="1.0"?>
<TcConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.beckhoff.com/schemas/2009/05/TcConfig">
    <RemoteConnections>
        <Route>
            <Name>host-B</Name>
            <Address>192.168.20.4</Address>
            <NetId>15.15.16.15.1.1</NetId>
            <Type>TCP_IP</Type>
            <Flags>32</Flags>
        </Route>
    </RemoteConnections>
</TcConfig>
```

```{code-block} XML
:caption: host-B（Linux）のルート設定 `/etc/TwinCAT/3.1/Target/StaticRoutes.xml`

<?xml version="1.0"?>
<TcConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.beckhoff.com/schemas/2009/05/TcConfig">
    <RemoteConnections>
        <Route>
            <Name>host-A</Name>
            <Address>192.168.20.3</Address>
            <NetId>15.15.15.15.1.1</NetId>
            <Type>TCP_IP</Type>
            <Flags>32</Flags>
        </Route>
    </RemoteConnections>
</TcConfig>
```

なお、この登録作業はXMLで手動で定義する方法の代わりに、次のとおりTwinCATの機能を用いて設定することができます。{bdg-link-primary-line}`参考：InfoSys <https://infosys.beckhoff.com/content/1033/beckhoff_rt_linux/20793631499.html?id=6625251865097960107>`

![](assets/reg_routes_windows.png){align=center}

なお、この場合どちらもADS通信に使用されるTCP/UDPのポートを通した外部通信ができるように、相互にネットワークフィルタ（ファイアウォール）で開放設定する必要があります。

```{csv-table}
:header: ソケット種別, ポート, 用途

TCP, 48898, セキュアではないADS通信
UDP, 48899, ADSルートのの検出やデバイスの検出に用いる
TCP, 8016, セキュアADS通信
```

