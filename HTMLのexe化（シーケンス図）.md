```mermaid
sequenceDiagram

actor User
participant B as Browser
participant API
participant CS as CloudStorage
participant S as Scheduler
participant JapanAI as JapanAI Service

rect rgb(250, 250, 255)
note right of User: プロジェクト作成

opt 「CSV選択」と「音声選択」両方の場合
    User ->> B : CSV選択
end
User ->> B : 音声選択

alt 「CSV選択」と「音声選択」両方の場合
    B ->>+ API : CSV用署名付きURL取得
    API -->>- B : 署名付きURL
    B ->> CS : CSVアップロード

    B ->>+ API : 音声用署名付きURL取得
    API -->>- B : 署名付きURL
    B ->> CS : 音声アップロード

    B ->>+ API : プロジェクト作成API
    API -->>- B : project_id

    B ->>+ API : プロジェクト初期化〜変換ジョブ作成API
    API -->>- B : job_id
end

alt 「音声選択」のみの場合
    B ->>+ API : 音声用署名付きURL取得
    API -->>- B : 署名付きURL
    B ->> CS : 音声アップロード

    B ->>+ API : プロジェクト作成API
      API ->>+ JapanAI: 音声ファイル
      JapanAI -->>- API: result_id
      API ->> API: in_progressのAudioTranscriptionResult作成(result_id)
      loop 「in_progress」のAudioTranscriptionResultのデータを処理
        S ->>+ JapanAI: client.get_data(audio_transcription_result.result_id)
        JapanAI -->>- S: 変換結果のデータ
        S ->>+ S: 変換結果のデータでCSV生成
        S ->>+ S: AudioTranscriptionResultをcompletedにする
        S -->>- CS: CSV保存
      end
      S ->> S: プロジェクト初期化job実行
    API -->>- B : project_id
end

end

rect rgb(250, 250, 255)
note right of User: ダウンロード準備待ち

loop 変換タスク完了までポーリング
  B ->>+ API : プロジェクト初期化〜変換ジョブ結果取得API
  API -->>- B : ジョブ結果 (CSVをCloudStorageから取得)
end

B -->> User : ダウンロードボタン活性化

end

rect rgb(250, 250, 255)
note right of User: ダウンロード

User ->>+ B : ダウンロード
B ->>+ API : アーカイブ作成ジョブ作成API

loop アーカイブタスク完了までポーリング
  B ->>+ API : アーカイブ作成ジョブ結果取得API
  API -->>- B : ジョブ結果
end

B ->>+ API : アーカイブダウンロード用署名付きURL取得API
API -->>- B : 署名URL
B ->>+ CS : アーカイブファイルダウンロードリクエスト
CS -->>- B : ファイル
B -->>- User : アーカイブファイル

end
```