# IoT.kyotoを使ってビジュアライズ

IoT.kyotoはDynamoDBに保存されたデータをリアルタイムでグラフ化してくれるサービスです。

## DynamoDB用のACCESS Keyを作成する。

AWSマネージメントコンソルでIAMサービスを選択します。

![iam-01.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iam-01.png)

ユーザーを作成しますので、左側のメニューから`Users`をクリックします。

![iam-02.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iam-02.png)

新規で作成するので`Create New Users`をクリックします。

![iam-03.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iam-03.png)

わかりやすいユーザー名として`iot_kyoto`を入力し、`Generate an access ky for each user`にチェックが付いた状態で`Create`ボタンをクリックします。

![iam-04.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iam-04.png)

作成されたACCESS KEYをダウンロードするように言われるので、`Download Credentials` をクリックして、保存します。

![iam-05.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iam-05.png)

一覧から作成したユーザーを選択します

![iam-06.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iam-06.png)

`Permissions`タブを選択して、`Attach Policy`をクリックします。

![iam-08.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iam-07.png)

検索ウインドウに`DynamoDBReadOnly`と入録して、表示されたポリシー`AmazonDynamoBDReadOnly`を選択して`Attach Policy`ボタンをクリックします。

![iam-08.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iam-08.png)

ユーザーにポリシーが付与されました。
![iam-09.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iam-09.png)

## IoT.kyotoのアカウント作成

[IoT.Kyoto](http://www.iot.kyoto/)

![iotkyoto-01.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-01.png)

ページ中程の`無料で今すぐ使ってみる`ボタンから認証画面に進みます。

![iotkyoto-02.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-02.png)

`新規登録`ボタンをクリック
![iotkyoto-03.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-03.png)

メールアドレス、パスワード、利用規約にチェックを付けて登録をクリックします。
![iotkyoto-04.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-04.png)


メニューから`ユーザー設定`のタブを選択。
（エラーのポップアップが表示されてますが気にしない）
![iotkyoto-05.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-05.png)

AWSアクセス設定では、先ほど作成したACCESS KEYとSECRET KEYを入力します。リージョンは`ap-northeast-1`を入力。

![iotkyoto-06.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-06.png)

dynamoDBテーブル設定では、最初に作成したテーブル名を入力します。
パーティションキー、ソートキー、日時フォーマットも同様に入力します。
![iotkyoto-07.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-07.png)

グラフ表示数は3に変更して、`選択`をクリックして任意のアイコンを設定します。

![iotkyoto-08.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-08.png)

### グラフの設定

グラフタイトルは表示するデータが分かるような名前を指定します。
パーティションキーがドロップダウンに表示されない場合は `edison-1`と入力し、追加ボタンをクリックするとドロップダウンに追加されるので、選択します。

表示対象キーは以下のいづれかを入力して、追加ボタンをクリックするとドロップダウンに表示されるので、選択します。
- temp
- lux
- sound

![iotkyoto-09.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-09.png)

しばらく待つとデータが表示されます！

![iotkyoto-10.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotkyoto/iotkyoto-10.png)

同じ様に残りの2つのデータも表示させます。

---

[Home](Home)
