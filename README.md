# usadamasa

信頼性と開発生産性の向上に軸足を置く Software Engineer。
バックエンド、クラウドインフラ、データ基盤の開発と運用に加え、テックリードとしての技術設計とプラットフォームエンジニアリングに取り組んでいます。

- [@usadamasa](https://twitter.com/usadamasa)
- [GitHub](https://github.com/usadamasa)
- [LinkedIn](https://www.linkedin.com/in/masaru-uchida/)
- [YOUTRUST](https://youtrust.jp/users/usadamasa)
- [HatenaBlog](https://usadamasa.hatenablog.com/)
- [connpass](https://connpass.com/user/usadamasa/)

## 主なロール

- Tech Lead
- Backend Engineer
- SRE
- Cloud Engineer
- Platform Engineer

## 職務経験

各項目の末尾の括弧は、[所属](#所属)の略記です。

### アーキテクチャ設計開発・モダナイゼーション

- マルチテナントのデータ基盤で、顧客ごとに異なるデータ変換を載せられるアーキテクチャを実現するため、実行環境・検査・デプロイを担う共通プラットフォームを設計・構築 (キャディ)
- モノリシックな Rails アプリのマイクロサービス化を含む、モダナイゼーション全般を担当 (マネーフォワード)
- リリースから 10 年の Rails アプリで CoffeeScript の廃止を計画し、変換作業を 1 人で担当。約 250 ファイル、2 万行を 2023-08 から 2024-03 にかけて段階的にリリース (マネーフォワード)
  - [10年もののRailsアプリの持続可能性を求めて -なぜ初手でCoffeeScript廃止を選んだのか- - Money Forward Developers Blog](https://moneyforward-dev.jp/entry/2024/04/10/190149)
- Pub/Sub や Cloud Run を活用したアプリケーション開発で、バックエンド、インフラ、開発プロセスの全般を主導してリリース (リクルート)
- AWS でクラウドネイティブな画像配信サーバを構築 (ナビタイム)
- 銀行メインフレームのオープン化で、メインフレーム DB から Oracle へのデータ移行方式を要件定義から実装、テストまで担当。C++ で高速なデータ変換ツールを提供 (メイン)

### 信頼性・運用

- 属人化し、フレーキーな状態だったサーバを整理・統一し、開発時・リリース時の工数と障害リスクを大幅に削減 (ナビタイム)
- Java 製 API サーバに Sentry などを導入し、オブザーバビリティの向上と運用負荷の軽減を実施 (ナビタイム)
- 計測と実験に基づくパフォーマンスチューニングで、ユーザ体験の向上とコスト削減に貢献 (ナビタイム)
- およそ 40 の GCP プロジェクトの全体管理を担当し、コストと権限のガバナンスを推進 (リクルート)

### 開発生産性・品質

- データ変換をセルフサービスで開発・デプロイできるよう、品質要求を機械で検査する仕組みとデプロイ経路の設計を主導 (キャディ)
- 組織の開発生産性に着目し、Four Keys の計測やトランクベース開発を導入 (マネーフォワード)
- ArchUnit で Java アプリケーションの設計ルールをテストとして記述し、CI で継続的に検証する仕組みを構築 (キャディ)
  - [アプリケーションアーキテクチャをいい感じに検証し続けたい話 - CADDi Tech Blog](https://caddi.tech/2025/04/16/093000)
- C++ とテスト自動化の知識を活用し、レガシーコードの品質を向上 (ナビタイム)
- 自作のデータ変換ツールに Google Test を導入して品質を担保。結合テストでは同ツールを使い、業務アプリケーションの検証自動化に貢献 (メイン)

### データ基盤の開発・運用

- 顧客ごとに異なるデータ変換を扱うマルチテナントのデータ基盤で、テックリードとしてデータ処理レイヤーの技術設計を担当 (キャディ)
- 顧客向けデータレイクハウス基盤の設計・開発・運用を担当。GKE 上で Quarkus、Trino、Iceberg を組み合わせた構成の開発を経験 (キャディ)
- GCP に構築されたデータ分析基盤の運用開発を担当。コンテナを活用したクラウドネイティブなアプリケーションの開発を主導し、以後安定稼働 (リクルート)

## スキル

- Languages: Go, C++, Java, Python
- Frameworks / API: Quarkus, OpenAPI, GraphQL, gRPC
- Infrastructure / Observability: Docker, Kubernetes, Terraform, Datadog
- Google Cloud: Cloud Run, GKE, Cloud Build, IAM
- Databases: MySQL, PostgreSQL, Elasticsearch, MongoDB, Redis
- Data Processing: Hadoop, Iceberg, Trino
- Performance Tuning: Java, C++, SQL, batches
- Test Automation Engineering

## Qualifications

- 基本情報技術者/応用情報技術者
- [Google Cloud Professional Cloud Developer](https://www.credential.net/16baec71-a3b4-40b0-883f-00a2f9dc3e70)
  - Date of issue: 2020-02-07 (失効済み)
- [Google Cloud Professional Data Engineer](https://www.credential.net/2a462aab-b12d-412b-9fd7-f76d1b59902a)
  - Date of issue: 2021-08-28 (失効済み)

## 所属

| 期間 | 所属 | 業務 | 肩書き |
| --- | --- | --- | --- |
| 2024-10 - 現職 | キャディ株式会社 | データレイクハウスの開発運用 | Senior Software Engineer |
| 2022-01 - 2024-09 | 株式会社マネーフォワード | マイクロサービスの設計開発 | Senior Software Engineer |
| 2019-09 - 2021-12 | 株式会社リクルート | データ分析基盤の運用開発 | |
| 2015-04 - 2019-08 | 株式会社ナビタイムジャパン | ナビゲーションシステムの開発 | |
| 2011-04 - 2015-03 | 株式会社メイン | 銀行メインフレームシステムのオープン化案件 | |
