```mermaid
sequenceDiagram

participant User
participant Frontend
participant InputS3
participant EC2
participant OutputS3

rect rgb(250, 250, 255)
note right of User: プロジェクト作成

User ->> Frontend: HTMLファイルアップロード
Frontend ->> InputS3: HTMLファイルを保存
InputS3 ->> EC2: S3トリガーでHTMLファイルを渡す
EC2 ->> EC2: HTMLファイルをexe化（Electorn環境で実行）
EC2 ->> OutputS3: exeファイルをアップロード
```