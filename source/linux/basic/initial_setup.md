# Beckhoff RT Linuxのセットアップ

[Beckhoff RT Linuxの導入](https://infosys.beckhoff.com/content/1033/beckhoff_rt_linux/index.html?id=1171886970310160181)のドキュメントに従い、CX82xxシリーズを例に説明します。このドキュメントではOS無しのIPCに対してインストールする個所からの手順となっていますが、CX82xxにはあらかじめBeckhoff RT Linuxがインストール済みの状態で納入されます。ここからTwinCAT XAEで作成したプロジェクトを動作させるまでの手順を説明します。

## x64システムの場合

1. あらかじめUSBストレージをご用意ください。
2. [こちらのサイト](https://www.beckhoff.com/ja-jp/support/download-finder/search-result/?download_group=992954948)からインストーライメージをダウンロードします。
3. USBストレージに、2でダウンロードしたイメージを書き込みます。[rufusというツール](https://rufus.ie/)をあらかじめダウンロードしておき、これを使ってイメージ書き込みを行います。
4. インスインストーライメージを書き込んだUSBストレージをIPCに挿しこみ、USBメディアから起動します。起動しない場合は[こちら](https://infosys.beckhoff.com/content/1033/beckhoff_rt_linux/17350479499.html?id=1630686316916593158) のサイトをご確認ください。
5. [こちらのサイト](https://infosys.beckhoff.com/content/1033/beckhoff_rt_linux/17350491915.html?id=4863220882098761085)に従いインストールを行ってください。

[参考URL](https://infosys.beckhoff.com/content/1033/beckhoff_rt_linux/17350491915.html?id=4863220882098761085)

## ARMシステムの場合

IPC電源がOFFの状態で本体付属のSDカードを取り出し、[こちらの手順](https://infosys.beckhoff.com/content/1033/beckhoff_rt_linux/18419873419.html?id=3406457076941507639) にてSDカードを初期化します。

```{admonition} SDカードの取扱いについて
:class: warning

* SDカードは故障時以外は抜かないでください。
* CX8190のWindowsCEのようにファイルをコピーするだけでは起動可能なディスクとなりません。
```



