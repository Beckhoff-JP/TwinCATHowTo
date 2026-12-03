# Linux OS の構造

```{admonition} 概要
:class: tip
Windowsとは異なり、Linuxは「OSの中核（カーネル）」と「周辺プログラム群（ディストリビューション）」に分かれた構造を持っています。Beckhoff RT Linuxの成り立ちを理解します。
```

## Linuxカーネルとディストリビューション

Linuxカーネル（OSの中核）
    : 厳密には「Linux」とは、CPU・メモリ・ハードウェア制御・タスクスケジューリングを担う **OSの核（カーネル）** そのものを指します。Beckhoff RT Linuxでは、このLinuxカーネルに **リアルタイムパッチ（`PREEMPT_RT`）** を適用することで、PLC制御に必要な高いリアルタイム性を実現しています。

Linuxディストリビューション（配布形態）
    : カーネル単体では人間が操作できないため、コマンド群・シェル・パッケージ管理（`apt`）・ネットワーク機能などの基本ソフトウェア一式を組み合わせて「すぐに使えるOS」としてまとめたものを **ディストリビューション** と呼びます（代表例：Debian、Ubuntu、Red Hatなど）。

Beckhoff RT Linux のベース環境（Debian Trixie）
    : Beckhoff RT Linuxは、安定性と信頼性に定評のある **Debian 13（開発コードネーム：Trixie）** をベースとしたカスタムディストリビューションです。TF, TC****などのBeckhoff社が提供するパッケージや関連コンポーネント、また、IPCに最適化した設定によりビルドされたLinuxカーネルが提供されます。基本的なコマンド体系や設定ファイルの配置、パッケージ管理（`apt`）などを用いますが、`apt` により提供されるパッケージサーバ（リポジトリと呼びます）は、独自のものとなります。

````{admonition} OS・カーネル情報の確認

一般的に、Debian系のLinuxについて現在インストールされているLinuxカーネルのバージョンは以下のコマンドで確認できますが、ここで表示されるバージョンはあくまでもBeckhoff RT LinuxをベースとするDebian trixieの情報です。

* `cat /etc/os-release` ：OSのディストリビューションやバージョンを表示します。
* `uname -r` ：現在動作しているリアルタイムカーネルのバージョンを確認します。

Beckhoff RT Linuxが提供するカーネルバージョンは以下のコマンドで確認できます。

```
$ sudo apt info os-release-bhf
```

これにより下記の通り表示されます。

```
$ sudo apt info os-release-bhf
[sudo] password for Administrator:
Package: os-release-bhf
Version: 13.0.440542-1
Priority: optional
Section: bhf
Maintainer: Beckhoff Automation GmbH & Co. KG <info@beckhoff.com>
Installed-Size: 33.8 kB
Download-Size: 7792 B
APT-Manual-Installed: yes
APT-Sources: https://deb.beckhoff.com/debian trixie-stable/main amd64 Packages
Description: Contains the build pipeline-id
 Installs /etc/os-release.d/666-bhf which includes the pipeline id the package
 was build from.
```

また、Debianが提供する脆弱性（CVE）の一覧を生成するコマンドラインツール `debsecan` はあくまでもTrixieオリジナルの情報のみが表示され、ここにはBeckhoff社が提供するパッケージ群は含まれませんのでご注意ください。

詳細は、 {ref}`section_linux_os_version_status` をご覧ください。

````
## 基本コマンド

安全な再起動とシャットダウン
    : * `sudo reboot` ：IPCを安全に再起動します。
      * `sudo shutdown -h now` ：IPCのシステムを即時停止し、電源を切れる状態にします。


管理者権限の一時利用（`sudo`）
    : * `sudo <コマンド>` ：一般ユーザーが一時的に管理者（root）権限を借りてコマンドを実行します。

ユーザーの切り替え（`su`：Switch User）
    : * `su - <ユーザー名>` ：現在のログイン状態から別のユーザーへ切り替えます。ハイフン（`-`）を付けることで、切り替え先ユーザーの環境変数やホームディレクトリも同時に読み込まれます。
      * `sudo su - <ユーザー名>` ：切り替え先ユーザーのパスワードが不明な場合やシステム専用ユーザーへ切り替える際、`sudo` 権限を使って切り替える方法です。
      * `exit` ：切り替え後のユーザー操作を終え、元のユーザー（`Administrator` など）に戻ります。

パスワード管理
    : * `passwd` ：現在ログインしているユーザーのパスワードを変更します（出荷時初期パスワードからの変更に使用）。

## ユーザー切り替えの実践例（`Administrator` → `tf1200`）

TwinCAT HMIクライアント（TF1200）などの専用アカウントが用意されている環境で、`Administrator` から `tf1200` ユーザーへ切り替えてホームディレクトリへ移動する一連の流れです。

1. **現在のユーザーとディレクトリを確認する**
   ```bash
   whoami
   # 出力例: Administrator
   pwd
   # 出力例: /home/Administrator
   ```

2. **`tf1200` ユーザーへ切り替える**
   ハイフン（`-`）を付けて実行すると、切り替えと同時に `tf1200` のホームディレクトリへ自動的に移動します。
   ```bash
   sudo su - tf1200
   ```
   ```{note}
   ハイフンを省略して `sudo su tf1200` と実行した場合は、ディレクトリが `/home/Administrator` のままになるため、続いて `cd ~`（または `cd` のみ）を実行してホームディレクトリへ移動します。
   ```

3. **切り替え後のユーザーと場所を確認する**
   プロンプト（入力待ちの表示）の先頭が `tf1200@...` に変わっていることを確認します。
   ```bash
   whoami
   # 出力例: tf1200
   pwd
   # 出力例: /home/tf1200
   ls -la
   ```

4. **作業完了後、元の `Administrator` ユーザーに戻る**
   ```bash
   exit
   ```
