# Device Shadowを使う

Device Shadowは仮想的な状態を保持できる機能のことで、オフラインになったデバイスに対してステータスを変更しても、デバイスがオンラインになった時にその状態を通知できたりできる機能です。

## EdisonにLedを追加しよう

Edisonの電源を一度切ります。

Ledとソケットを用意します。

![shadow-06.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/shadow/shadow-06.JPG)

そのまま挿すと短いほうがうまく刺さらないので、長い方を少し曲げて長さを揃えます。

![shadow-07.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/shadow/shadow-07.png)

Ledは足が長いほうが＋側になるようにソケットへ刺します。

![shadow-08.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/shadow/shadow-08.JPG)

出来上がったものを、D2のコネクターへつなぎます。

![shadow-09.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/shadow/shadow-09.png)

## AWS IoTの設定を行う

デバイスとどのような情報をやり取りするか、シャドーに設定します。Thingを選択状態にし、画面の右側に表示されている `Update shadow` タブをクリックします。

![shadow-01.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/shadow/shadow-01.png)

テキストエリアに以下を貼り付けて、`Update shadow` をクリックします。

```
{
  "desired": {
    "alarm": "0"
  },
  "reported": {
    "alarm": "0"
  }
}
```

![shadow-02.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/shadow/shadow-02.png)

保存されると、現在の状態が表示されます。

![shadow-03.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/shadow/shadow-03.png)

![shadow-04.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/shadow/shadow-04.png)

## 実行する

Edisonの電源を繋いで、SSHで入ります。

以下のコマンドでLed点灯するか確認します。

```
cd jawsug-iot-handson-20160730
node led_test.js
```

点滅しない場合は、Ledが正しくソケットに刺さっていないか、Ledが壊れている可能性があるので確認します。

shadowのプログラムを実行します。

```
node iot_shadow.js
```

正しく繋がると以下の様なログが出力されます。

```
connected
registered
received accepted on iot-handson-edison: {"state":{"desired":{"alarm":"0"},"reported":{"alarm":"0"}},"metadata":{"desired":{"alarm":{"timestamp":1469264103}},"reported":{"alarm":{"timestamp":1469264114}}},"timestamp":1469264220}
```

AWS IoTの画面で、 `Update shadow`のタブを選び、 `desired.alarm` の値を"1"に変更して、`Update shadow` をクリックします。

Edison側でLedが点灯します。

同じように`desired.alarm`の値を"0"に変更すると、Ledが消灯します。

つぎに、Edison側で実行したプログラムの実行を停止します。

AWS IoTの画面で`desired.alarm`の値を"1"に変更すると、以下のように同期していない表示に変わります。

![shadow-10.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/shadow/shadow-10.png)

Edison側でプログラムを再開すると、同期が行われLedが点灯します。

[Home](Home)
