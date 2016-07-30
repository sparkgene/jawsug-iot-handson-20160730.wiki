# AWS IoTの設定

AWSマネージメントコンソールから設定を行います

[マネージメントコンソール](https://ap-northeast-1.console.aws.amazon.com/iot/home?region=ap-northeast-1#/dashboard)

リージョンはTokyoリージョンを選択してからAWS IoTの設定を進めてください。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-00.png)

### Thingの作成

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-20.png)

`Create a resource`ボタンをクリックすると、どのResourceを作成するか幾つか出てくるので、`Create a thing`をクリックします。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-01.png)


Thingの名称は `iot-handson-edison` と入力して `Create` ボタンをクリックします。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-02.png)

Thingが作成されると`View thing`ボタンが表示されるのでクリックすると作成されたThingの情報を見ることが出来ます。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-21.png)



### 証明書とPolicyの作成

`Connect a device` ボタンをクリックして、Thingと実際のデバイスを関連付ける設定を行います。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-03.png)

---

`NodeJS`にチェックを付け、`Generate certificate and policy`ボタンをクリックします。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-04.png)

---

3つの証明書が生成されるので、忘れずにダウンロードします。
この画面を閉じると証明書以外はダウンロードできなくなるため、もしダウンロードし忘れた場合は、証明書を作成し直します。

ダウンロードしたら、`Confirm & start connecting`をクリックして、
![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-05.png)

---

`Return to Thing Detail`をクリックします。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-06.png)



### Ruleの作成

先ほど作成したThingを選択し、`Create a rule`をクリックします。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-07.png)

---

以下の入力項目に設定します。

| 項目名 | 入力値 |
|----|-------|
| Name | iot\_handson_rule |
|Description|わかりやすい内容|
|Attribute|*|
|Topic filter|sensor|

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-08.png)

---

アクションを選びます。

今回はDynamoDBにデータを保存するので、`DynamoDB`を選びます。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-09.png)

---

`DynamoDB`を選択すると、どのテーブルを利用するかドロップダウンが表示されますが、新規でテーブルを用意するので `Create a new resource`

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-10.png)

---

DynamoDBの画面が開くので、`Create Table`をクリックします。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-11.png)

---

テーブルの構造を設定します。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-12.png)

|項目名| 入力値 |
|----|-------|
|Table name|iot-handson-data|
|Primary key|deviceid|
|Add sort key|チェックする|
|(sort key)|timestamp|

---

`Use default settings`はチェックをつけたままにします。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-16.png)

最後に`Create`ボタンをクリックします。
しばらくするとテーブルが作成されます。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-13.png)

---

AWS IoTの画面に戻って再表示ボタンをクリックすると、作成したテーブルがドロップダウンに表示されるので、選択します。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-13-1.png)

---

DynamoDBとRuleの関連付けを行う入力項目が表示されるので、入力してきます。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-14.png)

|項目名| 入力値 |
|----|-------|
|Table name|iot-handson-data|
|Hash key value|${deviceid}|
|Range key value|${timestamp}|

Role nameは`Createa new role`をクリックすると新しいウィンドウが開くので、新しくIAM Roleを作成します。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-15.png)

|項目名| 入力値 |
|----|-------|
|IAM Role|Create a new IAM Role|
|Role Name|iot_handson_dynamoDB|

Policy Documentを見ると`iot-handson-data`テーブルに対して`PutItem`する権限が付与されるのが確認できます。
`Allow`ボタンをクリックすると、元の画面に作成したRoleが選択状態となります。

---

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-17.png)

`Add Action`をクリックして、作成したアクションを追加します。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-18.png)

`DynamoDB Action`が追加されたので、`Create`をクリックします。

---

Resourceの所に作成したRuleとPolicyが表示されます。

![Thing作成](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/aws-iot/aws-iot-19.png)

---

[Home](Home)　　[Intel Edisonのセットアップ](Edison-Setup)
