
(chapter_vision)=
# Vision

TwinCAT Visionは、画像処理機能をTwinCATのエンジニアリング環境およびリアルタイム環境に統合したソフトウェアです。

OSのカーネルレベルに構築されたTwinCATのリアルタイム環境では、PLCやモーション制御に加えて画像処理も実行できます。
取得した画像をリアルタイム環境内で処理し、その結果を外部装置との通信による遅延を介さず、PLCやモーション制御にフィードバックすることが可能です。

```{figure} assets/twincat_vision_architecture.png
:name: twincat_vision_architecture
:width: 50%
:align: center

TwinCAT Visionアーキテクチャ
```

## TwinCAT Visionの特徴

- **リアルタイム制御との統合**

    撮像・画像処理・機械制御を同一のリアルタイム環境に統合することで、モーション軸と同期した撮像、画像処理結果に基づく位置補正や選別制御等を実現できます。

- **開発環境とコントローラの統合**

    PLC・モーション・画像処理の開発環境をTwinCATに一本化し、ハードウェアも1台のIPCに集約することが可能です。
    これにより開発効率の向上、保守性の向上、および制御周期や処理タイミングの一元管理が可能となります。

- **オンラインモニタとデバッグ**

    PLCプログラムや画像をオンラインでモニタしながら、画像処理パラメータを変更できます。
    ADS Image Watchを利用することで、画像処理の途中経過を確認しながらデバッグやパラメータ調整を行うことが可能です。

- **プログラミング言語の選択と独自アルゴリズムの実装**

    設備制御に用いるPLCのST言語やTwinCAT C/C++でリアルタイム画像処理プログラムを実装できます。
    TwinCAT Visionライブラリに含まれない独自アルゴリズムの実装や、既存のC/C++画像処理プログラムをTwinCATのリアルタイム環境へ移植することも可能です。

- **Windowsアプリケーションとの連携**

    TwinCATのリアルタイム環境で画像の取得や前処理を行い、ADS通信を介してWindows上の画像処理アプリケーションで後続処理を実行するなど、用途に応じた柔軟なシステム構成が可能です。

- **マルチコアによる並列処理**

    Vision Job Poolを利用することで、対応する画像処理アルゴリズムを複数のCPUコアで並列実行できます。

## カメラインターフェース

TwinCAT VisionはGigE Vision規格（Version 2.0）の認証を取得しています。

カメラの検出・設定・画像受信にはTwinCAT Visionに含まれるGigE Vision Driverを使用します。
カメラを接続するネットワークアダプタには、EtherCAT等と同様にTwinCATリアルタイムEthernetドライバをインストールする必要があります。

対応するネットワークアダプタについては、[TwinCATが対応するリアルタイムEthernetドライバの互換性はどのように調べますか？](../faq/133.md) を参照してください。

```{note}
カメラ接続インターフェースはGigE Visionに対応しています。
USB3 VisionやCamera Link等には直接対応していません。

画像伝送に必要な通信帯域を確保するため、カメラ接続専用のEthernetポートの使用を推奨します。
```

```{warning}
画像処理アルゴリズムによっては、画像サイズや画像の内容に応じて実行時間が変動します。
タスク周期やCPUコアの割り当てを適切に設定し、必要に応じてWatchdogを利用することでタスクの周期超過を防止してください。
```

参考InfoSysサイト一覧

- [TwinCAT Vision - System components](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/5509156747.html)
- [TwinCAT Vision - FAQ](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/4331573131.html)
- [TwinCAT Vision - GigE Vision Standard](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/4334292619.html)
- [TwinCAT Vision - Network adapter](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/6802889227.html)
- [TwinCAT Vision - Watchdogs](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/4334275979.html)


```{toctree}
:caption: 目次

lisence
el2596
```