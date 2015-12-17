最近IoT関連でかなり話題となっている **AWS IoT** に、Kiboを接続することに挑戦しました。

Kiboのベース部分のCC3200MOD LaunchPadは、 **AWS IoT スターターキット** のひとつでもありますので、もちろんKibo(CiP-1 & CC3200MOD LaunchPad)としてもAWS IoTに接続できるとのことです。

この情報は、それに挑戦してみた **体験記** です。

![KiboをAWS IoTにつないでみた構成図](img/kibo-awsiot.png)

## いざ挑戦

https://git.ti.com/~clv-iot/iotdev/kibo-cip1-awsiot/blobs/master/README_CC3200.md  
こちらにKibo用の手順の情報が公開されていますので、これをもとにして、以下の流れで作業を進めていきました。  

- [[1. AWS IoT マネジメントコンソールで、Thingを作成し、認証情報を取得]]

- [[2. Prerequisites：Kibo作業環境の準備（SDKなどのインストール）]]

- [[3. Build the sample applications：サンプルアプリのビルド]]

- [[4. Obtain certificate files：認証ファイルの取得]]

- [[5. Build the certificate flasher tool：認証情報書き込みツールのビルド]]

- [[6. Setting up Code Composer Studio before running the samples：サンプルアプリを実行する前のCCSセットアップ]]

- [[7. Running the certificate flasher tool：認証情報書き込みツールの実行]]

- [[8. Running a sample：サンプルアプリの実行]]

- [[9. おまけ：AWS IoT に届いたデータを DynamoDB へ送る]]

## 挑戦結果

無事、AWS IoTへの接続に成功しました。  

* 非接触のひずみセンサ
* 温湿度センサ
* 照度センサ

これらのセンサデータをクラウド側に蓄積するところまでを体験できました。  

次は、温湿度センサの蓄積データと、エアコンの電気料金データを分析したら何か省エネ対策のヒントが見つからないかな？  
などなど、いろいろとアイディアが浮かんできそうです。

## 最後に

使用した認証情報やテーブルなどですが、必要なくなったら削除するのを忘れないよう気を付けたいです。
