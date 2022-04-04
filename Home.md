## プロジェクト紹介
Welcome to the g_estate wiki!
このプロジェクトを作るのはg-homeと連携して、個人用のプロファイル公式を構築するためだ。
g_estate はバックエンド開発として、いくつの技術を採用しました。
以下はそれについて記述します。
#### 1. データベース：
    docker mysql　
    h2 
　　mysqlのドライブバージョン注意
　　ymlファイルのdatasourceの書き方注意
#### 2. Swaggerの利用

#### 3. jpaの利用
    簡単のCRUDはSpring data jpaを着用
　　複雑なCURDはqueryDSL　を利用する
    queryDSLもできないときは、queryDSL のSQL JARを利用する

## プロジェクト構造
　
　