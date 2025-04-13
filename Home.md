開発メモ：Intelij Ideaのショートカット  
* dependenciesにカーソルをあてて alt + insertでライブラリ追加
* ctrl + N でファイル検索
* ctrl + alt + Oでインポート文整理
* shift2回押しでファイル検索等


```mermaid
sequenceDiagram
    participant C as Client (Thymeleaf)
    participant Ctrl as Controller
    participant Svc as Service
    participant Repo as Repository
    participant DB as Database

    C ->> Ctrl: ボタンアクション実行
    Ctrl ->> Svc: Serviceメソッド呼び出し
    Svc ->> Repo: リポジトリメソッド呼び出し
    Repo ->> DB: Entityの永続化


```