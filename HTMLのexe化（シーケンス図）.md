```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant S3 as S3 (Input)
    participant EC2
    participant S3Output as S3 (Output)

    User ->>+ Frontend: HTMLファイルをアップロード
    Frontend ->> S3: HTMLファイルを保存
    S3 ->> EC2: S3の保存トリガーでHTMLを取得
    note right of EC2: Electron実行環境
    EC2 ->> EC2: HTMLファイルをexe化
    EC2 ->> S3Output: exeファイルをアップロード
    EC2 ->> Frontend: exeファイル生成完了通知
    Frontend -->>- User: exeファイルダウンロードリンクを表示
    User ->>+ Frontend: ダウンロードをクリック
    Frontend ->> S3Output: 署名付きURLでリクエスト
    S3Output -->> Frontend: exeファイルを取得
    Frontend -->>- User: exeファイルをダウンロード
```