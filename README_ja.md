# RemoteSim

[English README](README.md)

RemoteSimは、Macで動くmacOSアプリと、iPhone / iPadで動くiOSアプリを連携して使うアプリです。iOSアプリから、Mac上のiOSシミュレータの映像を確認・操作できます。

**シミュレータの確認を、もっと手元に。** RemoteSimは、シミュレータのライブ映像と主要な操作をiPhone / iPadに届けます。Macから離れていても、開発中のUIをすばやく確認できます。

RemoteSimを使うには、macOSアプリをHomebrewまたはDMGから、iPhone / iPad用のiOSアプリをApp Storeからインストールします。

## アプリをインストール

### macOSアプリ

#### Homebrew

```bash
brew tap kmatsushita1012/tap
brew install --cask remote-sim
```

インストール済みのアプリを更新する場合：

```bash
brew update
brew upgrade --cask remote-sim
```

#### DMG

最新版の[RemoteSim.dmg](https://github.com/kmatsushita1012/RemoteSim/releases/latest/download/RemoteSim.dmg)をダウンロードして開き、`RemoteSim.app`をアプリケーションへ移動します。

### iPhone / iPad用iOSアプリ

App StoreからRemoteSimをインストールします。

https://apps.apple.com/co/app/remotesim/id6777329399

## クイックスタート

1. MacのmacOSアプリとiPhone / iPadのRemoteSimを起動します。
2. MacとiPhone / iPadを同じネットワークまたはVPNへ接続します。
3. 初回設定ではiCloudによる自動接続を確認します。共有する場合は、macOSアプリの設定画面から「アプリURLを共有」を選び、AirDropでiPhone / iPadへ送信します。
4. シミュレータを選び、表示と操作を始めます。

## できること

- シミュレータ画面をリアルタイムに表示
- iPhone / iPadからタップ、スワイプ、文字入力
- 表示するシミュレータの切り替え
- UI確認に集中できるフルスクリーン表示
- 共有または自動検出した接続情報による再接続

## 接続について

MacとiPhone / iPadが、同じネットワークまたはVPNを通じて互いに到達できる必要があります。Macアプリを起動し、操作したいシミュレータへアクセスできる状態にしてください。

## リリース

最新版は[Releases](https://github.com/kmatsushita1012/RemoteSim/releases)から取得できます。公開ファイルは署名・公証済みで、DMGとHomebrew Caskを利用できます。

## サポート

質問や不具合の報告は、[サポートフォーム](https://forms.gle/zyBMXx3Ganz7zjMC8)からお送りください。
