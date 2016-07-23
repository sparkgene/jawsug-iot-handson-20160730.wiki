# Intel Edisonのセットアップ

## Windowsの事前準備

[Windows Setup](windows-setup)


## Edisonを接続

![Device-10.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-10.png)

### ポートの確認

#### MacでUSBポートを確認

```
ls /dev/tty.usbserial
```
Edisonが認識されてると、上記まで入力してTabキーを押すと`/dev/tty.usbserial-A502P41O`のように補完されます。

#### WindowsでUSBポートを確認

デバイスマネージャーで `Ports`に存在する `USB Serial Port(COM7)` を調べます。（この例では COM7がポートです）

### Edisonに接続

| 設定 | 値 |
|----|----|
|Port|上記で調べた値|
|Baud Rate|115200|
|Data Bits|8|
|Stop Bits|1|
|Parity|none|

Macの場合は、調べた情報を元に、ターミナルから以下のコマンドで接続します。

```
screen /dev/tty.usbserial-A502P41O 115200
```

＊ Windowsの場合は利用しているターミナルソフトを設定してつなぎます。

エンターを押すとなにも表示されませんが、再度エンターキーを押すとプロンプトが表示されるので、`root` ユーザーで入ります。

![Device-05.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/edison-setup/Device-05.png)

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
