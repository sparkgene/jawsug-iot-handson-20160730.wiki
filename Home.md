# AWS IoTハンズオン

## ハンズオンの概要
- センサーデータのビジュアライズ
- Device shadowを試す
- IoT ボタンを作ってみよう

### センサーデータのビジュアライズ

![home-01.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/home-01.png)

Intel Edisonを使ってセンサーから取得したデータを`IoT.kyoto VIS`を利用してビジュアライズする。

[IoT.kyoto VIS](http://www.iot.kyoto/) は、DynamoDBに保存したデータをリアルタイムでグラフ化してくれるサービスです。

#### 手順

- [AWS IoTの設定](AWS-IoT)
- [Intel Edisonのセットアップ](Edison-Setup)
- [センサーの接続](Sensor-Setup)
- [データの送信](Send-Data)
- [IoT.Kyotoのアカウント作成〜DynamoDB連携](iot-kyoto)

---

### Device shadowを試す

#### 手順

- [Device shadowの設定](iot-shadow)

---

### IoT ボタンを作ってみよう

Edisonを使ってIoTボタンを自作します。

[AWS IoTボタン](https://aws.amazon.com/jp/iot/button/)

#### 手順

- [IoT ボタンのの設定](iot-button)
- [IoT ボタンを実行する](iot-button-setup)

---

### 後片付け

今回のハンズオンで利用したのは以下のサービスとなります。
作成したものを消し忘れると課金が続いてしまうサービスも有りますので、忘れずに掃除をしましょう。

- AWS IoT
- DynamoDB
- CloudWatch Logs
- IAM
- Lambda
