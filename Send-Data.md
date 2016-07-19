# EdisonからAWS IoTにデータを送信します

## 証明書を保存

AWS IoTのセットアップ時に作成した証明書をEdisonの中に置きます。

### 秘密鍵

ダウンロードした `235e72de22-private.pem.key` をエディタで開いて中身をコピーして、Edison内に貼り付けます。
（先ほどのソースがあるディレクトリで作業します）

```
vi certs/private.key
```

### 証明書

ダウンロードした `235e72de22-certificate.pem.crt` をエディタで開いて中身をコピーして、Edison内に貼り付けます
```
vi certs/cert.crt
```

### CA証明書のダウンロード

[CA証明書について](http://docs.aws.amazon.com/ja_jp/iot/latest/developerguide/identity-in-iot.html#server-authentication)

```
wget https://www.symantec.com/content/en/us/enterprise/verisign/roots/VeriSign-Class%203-Public-Primary-Certification-Authority-G5.pem -O certs/ca.pem
```

## AWS IoT SDKのインストール

```
npm install aws-iot-device-sdk
```

## データ送信プログラムの実行

```
node iot_client.js
```

## CloudWatchを確認

AWS IoTのログはCloudWatch Logsに保存されます。

マネージメントコンソールからCloudWatchを選択します。

![cloudwatch-01.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/cloudwatch-01.png)

Logsを選択

![cloudwatch-02.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/cloudwatch-02.png)

ロググループから` AWSIotLogs` を選択

![cloudwatch-03.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/cloudwatch-03.png)

Thing名のロググループはDevice Shadowのログが出力されます。Thingから送信されるデータやRuleの操作のログは、証明書の名前でログストリーム作成されるので、そちらの方を選択します。

![cloudwatch-04.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/cloudwatch-04.png)

出力されるログ

![cloudwatch-05.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/cloudwatch-05.png)

## DynamoDBを確認

ログを確認して問題がなければ、実際に格納されたデータを確認しましょう。

AWSのマネージメントコンソールからDynamoDBを選択します。

![dynamodb-01.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/dynamodb-01.png)

`Tables`をクリック

![dynamodb-02.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/dynamodb-02.png)

`iot-handson-data`をクリックします。

![dynamodb-03.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/dynamodb-03.png)

`Items`タグを選択し、データをクリックすると詳細が表示されます。

![dynamodb-04.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/dynamodb-04.png)

![dynamodb-05.JPG](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/send-data/dynamodb-05.png)

---

[Home](Home)　　[IoT.Kyotoのアカウント作成〜DynamoDB連携](iot-kyoto)
