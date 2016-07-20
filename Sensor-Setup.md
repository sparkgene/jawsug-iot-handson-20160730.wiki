# センサーのセットアップ

EdisonにアダプターとUSBがつながっている場合、一度外して電源を落としてください。

今回利用するセンサーははGrove Starter kit for Arduinoに含まれているものです。

ハンズオンで利用するセンサーは以下のものとなります。


### 温度センサー

![温度センサー](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/sensors/sensor-01.JPG)

### サウンドセンサー

![サウンドセンサー](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/sensors/sensor-02.JPG)

### 照度センサー

![照度センサー](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/sensors/sensor-03.JPG)

## 各センサーを配線

Arduino互換ボードへ、センサーをそれぞれ配線します。
Edisonにのせる前に作業しましょう。

![各センサーを配線](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/sensors/sensor-04.png)

|コネクタ番号|I/O|センサー|
|----------|---|-------|
|A0|アナログ|温度|
|A1|アナログ|照度|
|A2|アナログ|サウンド|
|I2C|I2C|LCDディスプレイ|

## Edisonに拡張ボードを載せます。

センサーをすべて接続したら、Edisonに拡張ボードを載せます。押し込んでもコネクター部分はこれぐらい隙間が開きますが、これで大丈夫です。

![sensor-05.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/sensors/sensor-05.png)

以上で、配線は完了です。

![sensor-06.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/sensors/sensor-06.JPG)

## 動作確認

外したアダプターを繋ぎ直してください。

SSHでEdisonに接続します。

```
ssh root@<ip address>
```

サンプルソースをダウンロードします

```
git clone https://github.com/sparkgene/jawsug-iot-handson-20160730.git
```

サンプルプログラムを実行

```
cd jawsug-iot-handson-20160730
node sensor_test.js
```

![sensor-08.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/sensors/sensor-08.JPG)

プログラムを止めるときは`Ctrl + C`で止めます。
LCDが付いたままですが、特に問題ありません。

---

[Home](Home)　　[データの送信](Send-Data)
