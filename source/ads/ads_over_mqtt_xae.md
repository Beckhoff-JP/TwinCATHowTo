(section_ads_over_mqtt)=
# ADS over MQTT による接続

これまでの手順にて、host-Aとhost-Bが相互にルーティングテーブルを保持し合うことでADSルータ同士のソケット通信によるコネクションが作成できることをご説明しました。また、このために相互に通信相手側のAMS NET IDとルータのIPアドレスの対応表のXMLファイルを登録しておく必要がありました。加えて、ホスト間でのADSルータ同士の通信には、ポート48898またはポート8016のTCPポートを使用するため、ファイアウォールについて気にしておく必要がありました。

これが、新しい技術であるTwinCAT コンテナ上でのランタイム運用ちょっとした障壁となります。

これまでのADS通信の多くはハードウェアに紐づいたソフトウェアと接続することが一般的でした。たとえばXAE開発環境であったり、HMIとなるGUIアプリケーションです。このユースケースでは一度設定したルーティング設定を頻繁に変更することはありません。

しかし、TwinCATコンテナで動作させるユースケースではコンピュータハードウェアは固定にはなりません。あるときはIPCであり、あるときはクラウド上のコンピューティングリソースとなる可能性があります。また、ランタイムの通信相手も複数のTwinCATコンポーネント同士を通信させたり、必要な時に立ち上げるIoTアプリケーションコンテナとなるなど、コンピュータ上のホストアドレスが頻繁に変わったり新しく生成することが考えられます。そのために相互のルーティング設定を都度変更しなければならないのは極めて管理が煩雑となります。

代替案として提唱されているのがMQTTブローカーを介してADSプロトコルをトンネリングする、 **ADS-over-MQTT** です。この場合、各TwinCATコンテナがADS接続を行うには相手側のルータへ直接ソケット接続を行うのではなく、MQTTブローカを介して接続します。よって各コンテナが保持しておくべき接続設定はMQTTブローカのホストアドレスとトピック名のみです。このトピックを各TwinCATコンテナは相互にパブリッシュ・サブスクライブすることで、AMS Net IDのみで通信相手を特定し、ADSのメッセージ交換を行うことが可能となります。

![](https://infosys.beckhoff.com/content/1033/tc3_ads_over_mqtt/Images/png/17769411723__en-US__Web.png){align=center}

設定例を {numref}`ADS_routing_definition_for_mqtt` に示します。この例ではMQTTブローカのホストアドレスが `192.168.20.2` で、トピック名が `AdsOverMqtt` となります。

```{code-block} python
:caption: ADS over MQTT で接続する場合のルーティング設定
:name: ADS_routing_definition_for_mqtt

<?xml version="1.0" encoding="utf-8"?>
<TcConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:noNamespaceSchemaLocation="http://www.beckhoff.com/schemas/2015/12/TcConfig">
<RemoteConnections>
    <Mqtt Unidirectional="true">
        <Address Port="1883">192.168.20.2</Address>
        <Topic>AdsOverMqtt</Topic>
    </Mqtt>
</RemoteConnections>
</TcConfig>
```

(xae_ads_over_mqtt_gui_setting)=
## XAEからの設定

XAEからの設定は、XMLファイルを編集することなくGUI上で設定可能です。

1. ターゲットの接続先をいったん `<Local>` へ変更します。
2. ソリューションツリーから、 `Routes` を選び、メイン画面の中から `Static Routes` タブを選択します。
3. 下部のフレームの下にある `Add...` ボタンを押してMQTTブローカの設定を行います。下記以外はデフォルトのままとします。
   ```{csv-table}
   :header: 設定項目, 説明

   Name, ブローカが設置されているホストが分かる任意の名称を定義します。
   Address, ネットワーク上のIPアドレス、またはホスト名を指定します。
   Port, MQTTブローカへ接続するTCPポート番号です。セキュアではないポートの場合は1883のままとします。
   Topic, サブスクライブするトピック名です。 `AdsOverMqtt` と記入してください。
   ```
   ![](assets/ads_over_mqtt_on_xae.png){align=center}
4. `OK` ボタンを押すと、下部フレームに一覧され、TwinCAT XAEにMQTTへの接続が開始されます。
5. MQTTブローカが動作していて、ターゲットIPCがADS-over-MQTTに接続していれば、ターゲット一覧に、IPCが一覧されますので、接続を切り替えてください。
   
   ![alt text](assets/target_select.png){align=center}