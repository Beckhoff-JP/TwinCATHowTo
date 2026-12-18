# ライセンス

TwinCAT Visionのライセンスは、カメラを接続するためのライセンスと、PLCプログラムから画像処理機能を利用するためのライセンスで構成されます。
接続するカメラの種類・台数、および実現したい画像処理の要件に応じてライセンスを選択します。

## Camera Connector

### TF700x GigE Vision Connector

GigE Vision規格に対応したカメラを接続するためのライセンスです。
TF7000を基本ライセンスとし、以下の追加ライセンスを組み合わせることで最大16台までカメラを接続できます。

- TF7000：2台接続可能（基本ライセンス）
- TF7001：2台分の追加ライセンス
- TF7002：4台分の追加ライセンス
- TF7003：8台分の追加ライセンス

### TF7020 Beckhoff Camera Connector

Beckhoff製のカメラ専用の接続ライセンスです。
1ライセンスで最大64台まで接続できます。

```{note}
Beckhoff製のカメラのみを使用する場合は、ライセンスコストの観点からTF7020の使用を推奨します。

Beckhoff製のカメラはTF700xでも接続可能です。他社製カメラを使用した検証からBeckhoff製カメラへ切り替える場合などは、購入済みのTF700xライセンスを引き続き使用できます。
```

## Vision Library
TwinCAT Visionの画像処理ライブラリには以下のライセンスが用意されています。
TF7100 Baseを基本ライセンスとし、実現したい要件に応じて拡張ライセンスを選択できます。
- TF7100 Base
  - 画像演算・フィルター処理・フーリエ解析・色空間変換・色判別・セグメンテーション・輪郭抽出・ブロブ解析等の基本的な画像処理機能
  - カメラからの画像取得、トリガー制御、カメラパラメータの読み書き
  - 画像ファイルの読み込み・保存、保存済み画像を利用した画像処理
  - 図形や文字の描画、ADS Image Watch等への画像および処理結果の表示

```{warning}
GigE VisionカメラからPLCプログラムで画像を取得し、画像処理やADS Image Watchでの画像表示を行うには、GigE Vision Connectorライセンスに加えてTF7100 Baseが必要となります。
保存済みの画像ファイルのみを用いた画像処理では、カメラ接続用のライセンスは不要です。
```

- TF7200 Matching 2D
  - 2次元テンプレートマッチング・キーポイント検出・特徴量マッチングによる対象物の検出および識別機能

- TF7250 Code Reading
  - 1Dコード（バーコード）・2Dコード（QRコード、Data Matrix等）の検出および読み取り機能

- TF7255 Code Quality
  - ISO/IEC 15416（1Dコード）およびISO/IEC 15415（2Dコード）に基づくコードの品質評価機能
  - コントラストや印字状態等を評価し、コードの読み取り信頼性を総合的な品質グレードとして数値化

- TF7260 OCR
  - 機械学習を利用した光学文字認識機能

- TF7300 Metrology 2D
  - エッジ・楕円・円弧等のサブピクセル精度での検出、および長さ・距離・直径・角度等の計測機能
  - PLCプログラムから実行可能なカメラキャリブレーション、レンズ歪み補正、画像座標と実世界座標の間の座標変換機能

- TF7800 Machine Learning
  - SVM（サポートベクターマシン）等の古典的な機械学習モデルの生成・学習・推論をTwinCATのリアルタイム環境内で実行
  - 画像処理によって抽出した色・形状・寸法等の特徴量を利用した分類・回帰・クラスタリング・異常検出等の機能

- TF7810 Neural Network
  - CNN（畳み込みニューラルネットワーク）等の学習済みニューラルネットワークを用いた推論をTwinCATのリアルタイム環境内で実行
  - 画像データを入力し、ニューラルネットワーク内部で特徴抽出を行うことで、画像分類・物体検出・セグメンテーション等を実現
  - TF7800 Machine Learningのライセンスを含む

### 機械学習関連ライセンスの比較

画像を用いた機械学習には、TF7800、TF7810に加えてTF3820 Machine Learning Serverを利用する方法があります。

| 項目 | TF7800 | TF7810 | TF3820 |
| --- | --- | --- | --- |
| 対応モデル | 古典的な機械学習 | ニューラルネットワーク | 幅広い機械学習・深層学習モデル |
| 入力データ | 主に抽出済みの特徴量 | 画像・特徴量等 | モデルに依存 |
| 特徴抽出 | 主に画像処理で実施 | モデル内部で実施可能 | モデル内部で実施可能 |
| モデルの学習 | TwinCAT内 | 外部フレームワーク | 外部フレームワーク |
| 推論の実行環境 | TwinCATリアルタイム環境 | TwinCATリアルタイム環境 | OSのユーザーモード |
| リアルタイム性 | ハードリアルタイム | ハードリアルタイム | ニアリアルタイム |
| GPUによる推論 | 非対応 | 非対応 | 対応 |

```{note}
TF7810 Neural Networkで使用するモデルは、Keras、TensorFlow、PyTorch等の外部フレームワークで学習し、ONNX形式に変換してTwinCATに取り込みます。

TF7810で実行可能なモデルは、対応するONNX演算子やデータ型等によって制限されます。CNNの畳み込み演算には対応していますが、Transformer等のAttention機構を用いたモデルでは、ONNX形式に変換できても実行できない場合があります。

このようなモデルには、より幅広いONNXモデルに対応するTF3820 Machine Learning Serverを利用する方法があります。
GPUによる推論の高速化にも対応していますが、OSのユーザーモード上で非同期に推論を実行するため、ハードリアルタイム性は保証されません。
```

参考InfoSysサイト一覧

- [TwinCAT Vision - Licensing model](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/5751572875.html)
- [TwinCAT Vision - Code Quality](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/16926103435.html)
- [TwinCAT Vision - Calibration](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/16926114699.html)
- [TwinCAT Vision - Neural Network Compatibility Check](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/17469981707.html)
- [TwinCAT Machine Learning Server - Overview](https://infosys.beckhoff.com/content/1033/tf3820_tc3_machine_learning_server/17276122123.html)
