(chapter_twincat_container)=
# Beckhoff RT Linux Container 

Linux RT TwinCAT ランタイムは、ユーザモードで動作します。また、Linuxにより提供されているさまざまなコンテナ技術を使ってTwinCATを動作させることもできます。

ここでは、Dockerのコミュニティ版 Docker-CE を使ってTwinCATを動作させる方法をご紹介します。

## システム構成

[Beckhoff本社のGithubで提供されているDockerFile、および、docker-compose のひな型](https://github.com/Beckhoff/TC_XAR_Container_Sample)をベースに次の点を改良したサンプルをお届けします。

```{admonition} サンプルコードの入手先
[https://github.com/Beckhoff-JP/TC_XAR_HMI_Container_Sample](https://github.com/Beckhoff-JP/TC_XAR_HMI_Container_Sample)
```

[Beckhoff本社のTwinCAT Dockerサンプル](https://github.com/Beckhoff/TC_XAR_Container_Sample)からの改良点
    : * TF2000 TwinCAT HMI コンテナに対応
      * docker-compose.yaml にてADS-over-MQTT設定が可能
      * 任意のTFパッケージをdocker-compose.yamlにて指定可能（デフォルトでTF5000 NC PTPを指定）
      * ホストのディレクトリにバインドマッピングされた永続化ボリュームによって、TwinCATのBootイメージや、TwinCAT HMIの作画データ・プラグインデータ等を保持します。保持変数の値や状態を再起動後も再現できるだけではなく、これらのディレクトリを移植することで開発環境と本番環境間で **XAEを使わずにインポート・エクスポートできます** 。

![](assets/setup-overview.drawio.svg){align=center}


```{toctree}
:caption: 目次

install_docker
build_image
upgrade
tuning
reverse_proxy
rebuild
```