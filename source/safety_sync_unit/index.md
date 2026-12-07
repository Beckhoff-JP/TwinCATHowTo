% TwinCAT開発におけるプログラム標準化マニュアル documentation master file, created by
%  sphinx-quickstart on Tue Feb 21 11:50:42 2023.
%   You can adapt this file completely to your liking, but it should at least
%   contain the root `toctree` directive.

# Safetyと一般IOを分離する

TwinSafeにおいてロジックターミナル EL6910 と IOターミナル EL1904, EL2904 は {numref}`figure_safety_ethercat_connection` のように一般ELターミナルと混在してEtherCATネットワーク内に配置されています。EtherCATの周期データ交換はSafetyロジックターミナルが自発的に行うのではなく、EtherCATメインデバイスによる周期通信を介して行います。したがって、SafetyロジックとSafety IO 間の通信には、少なくとも2回の周期通信が必要です。

```{figure} ./assets/ethercat_connection.svg
:align: center
:name: figure_safety_ethercat_connection

安全ロジックとIOのEtherCAT接続例
```

また、TwinCATのデフォルトの設定では次の事象が発生し得ます。

* 万が一他のELターミナルが故障した場合、EtherCATフレームは破棄されます。これによりFSoEのデータも破棄されます。
* PLCのタスクの同期フレームの場合、ブレークポイントによるPLCのサイクル一次停止により安全データの交換が停止します。

```{tip}
Sync unit についての情報は {ref}`section_whatis_sync_unit` をご覧ください。
```

## Safetyの原則

安全関連部（SRP/CS：Safety-Related Parts of Control Systems）は、危険な故障時に機械を安全な状態（例：緊急停止）にする機能を持つ部分です。一般制御部（非安全）と、安全関連部を分離して安全制御の独立性を図ることが重要です。

```{note}

[ISO 13849-1の概要](https://www.jqa.jp/service_list/fs/robo_trend/10/index.html)参照
```

FSoEではSafetyロジックとIO間をIEC 61784-3 に定められたブラックチャンネルで通信します。ブラックチャンネルを経ても安全を担保するため、Safety ロジックからの周期フレームが規定時間以内に届くことのWDT（ウォッチドッグタイマ）監視を行い、これを超過した場合にSafety IOは強制的に安全状態になる仕様となっています。よって、上記の問題に示すような安全関連部の制御とは関係なく通信が途絶えることにより安全インターロックが働くこととなります。

ブラックチャンネルポリシーにより通信異常によってSafety IOが自発的に安全側に停止することは最低限の安全を担保する方策として認められています。しかし、より望ましい形としては通信異常による安全関連部の動作停止を最小限に抑え、安全制御をなるべく継続できるように設定することが望ましいでしょう。


よって、一般IOなどのEtherCATサブデバイスの故障等でワーキングカウンタが正しく繰り上げられなかった場合に安全関連部が影響を受けないようにするため、次の設定を行います。

* Safetyデータ交換用の専用タスクを作成し、PLCなどの一般制御の状態とは独立した周期でFSoEのデータ交換を行う。
* SafetyロジックとEtherCATメインデバイス、SafetyIOとEtherCATメインデバイス間の周期通信の Sync unitを、それぞれそれ以外の Sync unit から独立する。

上記を対応することで、より安全関連部の制御通信系統が独立させることが可能となります。


次節より具体的な設定手順について説明します。

```{toctree}
:caption: 目次
:hidden:

settings.md
```