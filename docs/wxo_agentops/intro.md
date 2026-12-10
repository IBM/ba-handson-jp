# 事前準備
この Lab では、Control Plane のダッシュボード画面について確認します。  
また、事前準備としてサンプルのエージェントを作成します。  


## 事前準備
UI が英語になっている場合は、日本語に変更します。  
既に日本語になっている場合は、[サンプルエージェントの作成](#create-sample-agent) セクションへ進んでください。  

1\. 画面右上にある自身のイニシャルアイコンをクリックし、**Setting** を選択します。  
   ![alt text](images/事前準備_GoSetting.png)

2\. **Platform Language** のタブを選択します。  
   **Add a language** のプルダウンで「Japanese / 日本語」を選択し、**Defaulf languages for all users** のプルダウンでも「Japanese / 日本語」を選択して **Save** を押下します。  
   ![alt text](images/事前準備_SelectLanguage.png)  
   "You're changing the default language for your users" というメッセージが出るので、**Confirm** を選択します。

3\. 設定が完了すると、上部のバーの **Engligh** と記載されている部分がプルダウンで選べるようになっているので、「Japanese / 日本語」を選択して **Apply** を押下します。  
   ![alt text](images/事前準備_SetJapanese.png)


## サンプルエージェントの作成 {#create-sample-agent}
Control Plane で実際のデータを確認するために、サンプルのエージェントを作成します。

!!! note
    - このセクションでは、Agent Builder の基本的な説明や使い方は省略しています。初めての方は、まず <a href="https://ibm.github.io/ba-handson-jp/wxoagent/">基礎ハンズオン</a> を参照ください。

1\. 左上のメニューを開き、**有効在庫** ＞ **エージェント** を選択し、**エージェントの作成** ボタンを押下します。  
   ![alt text](images/事前準備_CreateAgent02.png) 

&emsp;「最初から作成」を選んで、他と被らない任意のエージェント名(例:XX_financeAgent)と以下の説明を付与したエージェントを作成してください。
&emsp;
``` 
ファイナンスに関するエージェント
``` 
   ![alt text](images/事前準備_CreateAgent03-1.png)  
   ![alt text](images/事前準備_CreateAgent03-2.png)  

2\. 以下のツールを追加し、エージェントを実装します。
&emsp;**ツール**タブを選択し、**ツールの追加**ボタンを押下してください。
&emsp;**ローカル・インスタンス**から**get_stock_quote**(株価の取得ツール)を選択して**エージェントに追加**を押下します。
   ![alt text](images/事前準備_CreateAgent04v2.png)  

3\. 右側の**ドラフト・プレビュー**で、次のメッセージをチャット欄に入力してエージェントとのテスト会話をします。 
``` 
IBMの株価情報をまとめてください。
```
&emsp;エージェントの回答から **理由の表示** を開くと、エージェントがツールの機能を理解し呼び出していることが分かります。
   ![alt text](images/事前準備_CreateAgent04-2.png)  

### オプション(エージェントのデプロイ)
1\. 問題なくエージェントが動くことを確認後、エージェントのデプロイを行います。
&emsp;右上の**バージョンの作成**ボタンを押下します。任意のバージョン名とバージョン番号をつけて、作成してください。
&emsp;**デプロイ**のタブに切り替えて、**本番環境へのデプロイ**ボタンを押下します。先程作成したバージョンを選択し、デプロイを行なってください。
 ![alt text](images/事前準備_CreateAgent05-2.png)  

2\. 実際にエージェントを動かしてみます。
&emsp;左上のメニューからチャットを開きます。プルダウンから作成したエージェントに切り替えて、再度会話します。
   ![alt text](images/事前準備_CreateAgent05.png)  


