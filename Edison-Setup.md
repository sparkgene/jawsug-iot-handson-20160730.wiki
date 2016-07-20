# Intel Edisonのセットアップ

## Edison Firmのダウンロード

https://software.intel.com/en-us/iot/hardware/edison/downloads

![edison firm](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-02.png)

ダウンロードしたらzipを解凍します。

## Flash Toolをインストール

https://01.org/android-ia/downloads/intel-platform-flash-tool-lite

環境に合わせて必要なインストーラーをダウンロードして、インストールしてください。

### Platform Flash Tool Liteを実行

![app](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-01.png)

起動したら`Browse`ボタンで先ほどダウンロードして解凍したEdisonのOSを選択します。
ディレクトリ内の`FlashEdison.json`を選ぶ。

![app](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-02-2.png)

Configurationのドロップダウンは自分の環境を選択してください。

![app](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-03-1.png)

### Edisonを接続

![app](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-03.png)

スイッチをしたに切り替え、USBを`J16`に接続します。接続するとデバイスが認識され表示されます。

### Firmをアップデート

`Start to Flash`ボタンをクリックするとOSをEdisonへ書き込み始めます。

完了するとインジケータが100%になります。

![app](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-04.png)

## シリアルコンソールの接続

もう一つのUSBを接続します。

![app](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-04-1.png)

ターミナルソフトで、認識されたか確認します。

```
ls /dev/tty.usbserial
```
Edisonが認識されてると、上記まで入力してTabキーを押すと`/dev/tty.usbserial-A502P41O`のように補完されます。

最終的に以下のようにscreenコマンドで接続します。
```
screen /dev/tty.usbserial-A502P41O 115200
```
エンターを押すとなにも表示されませんが、再度エンターキーを押すとプロンプトが表示されるので、`root` ユーザーで入ります。

![app](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-05.png)

## Edisonの初期設定

Firmのバージョン確認

```
root@edison:~# cat /etc/version
201606061707
```

##### wifiなどのセットアップ

`configure_edison` コマンドで以下のセットアップが出来ます

1. パスワード
2. 端末名
3. Wi-Fiのセットアップ

セットアップを開始するにか以下のようにコマンドを入力します。
```
configure_edison --setup
```

対話形式でセットアップが進みますので、それぞれを設定してください。

## timezone変更
```
timedatectl set-timezone Asia/Tokyo
```

以上で、Edisonの初期設定は終了です。
wifiとパスワードの設定ができたので、次からはシリアルポート経由ではなく、SSHで接続することが可能です。

```
ssh root@192.x.x.x
```

---

[Home](Home)　　[センサーの接続](Sensor-Setup)
