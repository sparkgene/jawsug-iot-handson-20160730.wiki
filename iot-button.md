# IoT ボタンのの設定

[AWS IoTボタン](https://aws.amazon.com/jp/iot/button/)

![iotbtn-00.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-00.png)

この機能をEdisonを使って実現してみます。

## Lambdaファンクションを作成

AWSのマネージメントコンソールで `Lambda`を選択します。

![iotbtn-01.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-01.png)

`Create a Lmabda function`ボタンをクリックします。

![iotbtn-01-1.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-01-1.png)

検索窓に`iot`と入力すると、iot-button-mailのブループリントが表示されるので、クリックします。

![iotbtn-02.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-02.png)

トリガーの設定は後で行うので`Remove`ボタンをクリックします。

![iotbtn-03.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-03.png)

`Next`をクリック

![iotbtn-04.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-04.png)

Lambdaのファンクション名`iot_button`を入力します。

![iotbtn-06.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-06.png)

メールアドレスを入力する場所がありますので、自分のメールアドレスを指定します。

![iotbtn-07.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-07.png)

Roleは新しく作成する必要があるので、`Create a custom role`を選択します。選択すると、Role作成用のウィザードが別のウィンドウで開始します。

![iotbtn-09.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-09.png)

Role Nameに`lambda_iot_button`と入力。

![iotbtn-10.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-10.png)

`View Policy Document`をクリックすると、サンプルのPolicyが表示されます。

![iotbtn-11.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-11.png)

`Edit`をクリックして編集可能な状態にします。
（ダイアログが表示されますが`Ok`をクリックします）

![iotbtn-12.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-12.png)

以下の内容に差し替えて、`Allow`ボタンをクリックします。

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "arn:aws:logs:*:*:*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "sns:ListSubscriptionsByTopic",
                "sns:CreateTopic",
                "sns:SetTopicAttributes",
                "sns:Subscribe",
                "sns:Publish"
            ],
            "Resource": "*"
        }
    ]
}
```

Policyが作成されると先ほどのドロップダウンに反映されます。

![iotbtn-14.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-14.png)

タイムアウトを5秒に設定して`Next`をクリック。

![iotbtn-15.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-15.png)

問題がなければ`Create function`をクリック

![iotbtn-16.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-16.png)

Lambdaファンクションの用意ができました。

![iotbtn-17.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-17.png)

## AWS IoTにRuleを追加

次にAWS IoTの方にいま作成したLambdaファンクションが呼ばれるように設定を追加します。

Thingのリソースを選択します。

![iotbtn-20.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-20.png)

`Create a Rule`をクリックします。

![iotbtn-21.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-21.png)

Ruleの名前と説明を入力します。

![iotbtn-22.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-22.png)

Ruleを入力します。

|名称|値|
|--|--|
|Attribute|*|
|topic filter|button|

![iotbtn-23.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-23.png)

Actionは`Insert this message into a code function and execute it(Lambda)`を選択します。

![iotbtn-24.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-24.png)

Function nameは先ほど作ったLambdaファンクションを選択し、`Add action`をクリックして追加します。

![iotbtn-25.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-25.png)

`Create`ボタンをクリックして、Ruleを追加します。

![iotbtn-26.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-26.png)

LambdaファンクションのTriggerタブを確認すると、Ruleが追加されているのがわかります。

![iotbtn-27.png](https://github.com/sparkgene/jawsug-iot-handson-20160730/wiki/images/iotbtn/iotbtn-27.png)

---

[Home](Home)　　[IoT ボタンを実行する](iot-button-setup)
