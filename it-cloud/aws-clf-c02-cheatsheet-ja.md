# AWS Certified Cloud Practitioner（CLF-C02）日本語チートシート（2027年版）

> 独自の学習用まとめです。AWS・Amazonとは関係ありません。練習問題はすべて独自作成です。

## 1 · 試験の基本

| 項目 | 内容 |
| --- | --- |
| 出題数 | 65問（採点対象50問＋採点対象外15問） |
| 試験時間 | 90分 |
| 合格基準 | 100〜1,000のスケールスコアで **700以上** |
| 出題形式 | 選択式（1つ選ぶ／2つ以上選ぶ）。誤答ペナルティなし |
| 採点 | 合算（ドメインごとの最低点なし） |
| ドメイン | Cloud Concepts 24%・Security and Compliance 30%・Cloud Technology and Services 34%・Billing, Pricing, and Support 12% |

## 2 · 責任共有モデル

| 対象 | AWS | お客様 |
| --- | --- | --- |
| 物理設備・ハードウェア・ネットワーク | ✔ | — |
| ハイパーバイザー・マネージドサービスの基盤 | ✔ | — |
| データ・アカウント・アクセス権限 | — | ✔ |
| 暗号化の設定（S3・EBS・RDS など） | — | ✔ |
| EC2のゲストOSのパッチ適用 | — | ✔ |
| RDS・Lambda・S3の基盤パッチ | ✔ | — |
| セキュリティグループ・NACLの設定 | — | ✔ |

合言葉：**AWSは「クラウドのセキュリティ」、お客様は「クラウド内のセキュリティ」に責任を持つ。**

## 3 · サービスと役割（頻出80%）

| 役割 | サービス |
| --- | --- |
| 仮想サーバー | Amazon EC2 |
| サーバーレス関数 | AWS Lambda |
| コンテナ | Amazon ECS / EKS |
| オブジェクトストレージ | Amazon S3 |
| ブロックストレージ | Amazon EBS |
| 共有ファイル | Amazon EFS |
| マネージド関係DB | Amazon RDS / Aurora |
| マネージドNoSQL | Amazon DynamoDB |
| データウェアハウス | Amazon Redshift |
| DNS | Amazon Route 53 |
| CDN | Amazon CloudFront |
| 仮想ネットワーク | Amazon VPC |
| 負荷分散 | ELB（Elastic Load Balancing） |
| 自動スケーリング | EC2 Auto Scaling |
| 認証・認可 | AWS IAM |
| 鍵管理 | AWS KMS / CloudHSM |
| メトリクス・ログ監視 | Amazon CloudWatch |
| API操作の監査記録 | AWS CloudTrail |
| リソース設定の履歴 | AWS Config |
| ベストプラクティス診断 | AWS Trusted Advisor |
| 複数アカウントの統制 | AWS Organizations / Control Tower |
| コスト分析・予算 | AWS Cost Explorer / AWS Budgets |
| 料金見積もり | AWS Pricing Calculator |
| キュー・通知 | Amazon SQS / Amazon SNS |
| 機械学習・生成AI | Amazon SageMaker / Amazon Bedrock |
| DDoS対策 | AWS Shield |
| Webアプリケーションファイアウォール | AWS WAF |
| VPN | AWS Site-to-Site VPN / Client VPN |

## 4 · 数字の暗記

- **S3ストレージクラス**：Standard → Standard-IA（低頻度・ミリ秒）→ One Zone-IA（1AZ・再作成可能）→ Glacier Instant Retrieval → Glacier Flexible Retrieval（分〜時間）→ Glacier Deep Archive（12時間）。Intelligent-Tieringは自動移動。
- **EBS**＝ブロック・1つのAZのEC2に接続／**EFS**＝AZをまたぐ共有ファイル／**S3**＝オブジェクト。
- **Lambda**＝サーバーレス・イベント駆動・自動スケール。
- **EC2の料金**：オンデマンド／Savings Plans・リザーブド（1〜3年）／スポット（割安・中断あり）／専有ホスト。
- **可用性ゾーン（AZ）**＝リージョン内の1つ以上のデータセンター。
- **Well-Architectedの6本柱**：運用の優秀性・セキュリティ・信頼性・パフォーマンス効率・コスト最適化・持続可能性。
- **CAFの6視点**：ビジネス・人材・ガバナンス・プラットフォーム・セキュリティ・運用。
- **移行の7つのR**：Retire・Retain・Rehost・Relocate・Replatform・Refactor・Repurchase。
- **サポートプラン**：Basic（技術サポートなし）／Developer（営業時間内メール、システム障害12時間以内）／Business（24時間365日・本番障害1時間以内）／Enterprise On-Ramp（重大障害30分以内）／Enterprise（重大障害15分以内＋TAM）。

## 5 · 確認問題（答えは下）

**Q1.** S3に保存したオブジェクトの暗号化設定の責任は誰にあるか？
A. AWS　B. お客様　C. プロバイダー　D. 折半

**Q2.** アクセス頻度が低く、必要時にすぐ取り出せるS3クラスは？
A. Standard　B. Standard-IA　C. Glacier Deep Archive　D. One Zone-IA

**Q3.** 予算を設定してしきい値超過時に通知を受け取りたい。適切なサービスは？
A. Cost Explorer　B. AWS Budgets　C. Pricing Calculator　D. Organizations

**Q4.** 本番環境の重大障害で1時間以内の応答と24時間365日の電話・チャットが必要。最低限のサポートプランは？
A. Basic　B. Developer　C. Business　D. Enterprise

**Q5.** 余剰容量を安く使えるが中断される可能性があるEC2の購入オプションは？
A. オンデマンド　B. リザーブド　C. スポット　D. 専有ホスト

答え：Q1-B（暗号化設定はお客様）／Q2-B／Q3-B／Q4-C／Q5-C。

## 6 · 練習問題と無料サンプル（著者による開示）

- 無料8ページサンプル：https://shinnam.gumroad.com/l/2027-free-sample-pack
- AWS Certified Cloud Practitioner 一問一答100問（日本語・¥399）：https://ko-fi.com/namhoshin ／ https://noby-books.booth.pm/
- The Zero-Dollar AI Playbook（$39、無料AIツールだけで収益を出した25事例）：https://payhip.com/b/TGZWb

※筆者は上記書籍の著者です。問題は独自に作成した練習問題であり、AWSの公式問題ではありません。本まとめはAWSおよびAmazonとは関係ありません。
