[LogCAS](https://github.com/yosshy/logcas/blob/master/README.ja.md) とは私が今年の夏に開発した Nova/Cinder 用のログ解析ツールです。  
[Github上で公開](https://github.com/yosshy/logcas)しており、どなたでも使用する事ができます。

## ログ一覧表示
![スクリーンショット１](https://raw.github.com/yosshy/logcas/master/screenshots/log_index.png)

## リクエスト一覧表示
![スクリーンショット２](https://raw.github.com/yosshy/logcas/master/screenshots/archived_request_index.png)

## 特定リクエストのログ一覧表示
![スクリーンショット３](https://raw.github.com/yosshy/logcas/master/screenshots/request_show.png)

## 個別ログ詳細表示
![スクリーンショット４](https://raw.github.com/yosshy/logcas/master/screenshots/log_show.png)

似たようなシステムとして Fluentd/LogStach + ElasticSearch + Kibana の組み合わせがありますが、LogCAS は Nova/Cinder のログ解析に特化した分、扱いやすいシステムに仕上がっています。

このツールの作成動機は２つあります。
* お客様に提案する物が必要だったから
* **暇だったから**

今年の夏、数週間に渡りLinuxの研修（実習）を受ける機会がありました。  
研修事態は非常に良かったのですが、基本的には Linux 初心者に向けたものでした。  
しかし、私は入社してOSSの担当になって以来、部署に配属された新入社員への Linux/OSS 教育担当を長く務めてきました。  
まじめに研修は受けたのですが…実習が暇だったのです。

目の前にPCはある。開発環境にも繋がる。  
時間はたっぷりある。

…

こうして LogCAS は誕生しました。是非お試し下さい。  
[日本語README](https://github.com/yosshy/logcas/blob/master/README.ja.md)に加え、[英語のREADME](https://github.com/yosshy/logcas/blob/master/README.md)もあります。
