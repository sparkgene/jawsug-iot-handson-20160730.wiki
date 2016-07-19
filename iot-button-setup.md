# IoT ボタンを試す

AWS IoT側のセットアップが終わりましたので、EdisonをIoTボタンにしましょう。

Groveに含まれているボタンのモジュールを利用します。

![iotbtndata-03.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtndata/iotbtndata-03.JPG)

## ボタンを付ける

Edisonの電源を一度切ります。
電源外したら、`A3`コネクタに押しボタンスイッチをつなげます。

![iotbtndata-04.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtndata/iotbtndata-04.JPG)

## プログラムを実行する

Edisonに電源を繋いで少し待ってからSSHで入ります。

以下のコマンドでボタンのプログラムを実行します。
```
cd jawsug-iot-handson-20160730
node iot_button.js
```

ボタンを押します（1秒毎に状態をチェックするので、少し長めに押します）

メールを受け付けるかの確認メールが先ほどLamdaファンクションで指定したメールアドレス宛に送られるので、メール本文に含まれている `Confirm subscription` のリンクをクリックして許可します。

![iotbtndata-01.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtndata/iotbtndata-01.png)

もう一度ボタンを押すと、ボタンを押したことを通知するメールが届きます。

![iotbtndata-02.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtndata/iotbtndata-02.png)

---

[Home](Home)　　[IoT ボタンを実行する](iot-button-setup)
