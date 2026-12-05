# Microsoft Defender for Cloud

> 情報時点: 2026-12-05（公式リリースノートの2026-12-02更新版、SC-500学習ガイドの2026-11-30更新版で確認）。SC-500対策を主目的に整理。

## 概要

Defender for Cloudは、Azure・AWS・GCP・オンプレミス（Arc経由）を対象にしたCNAPP（Cloud Native Application Protection Platform）。大きく2つの役割がある。

| 役割 | 略称 | 内容 |
|---|---|---|
| 構成の安全性評価（ポスチャ管理） | CSPM | 設定ミスの検出、推奨事項、セキュアスコア、規制コンプライアンス |
| ワークロード保護 | CWP | Servers/Storage/Databases/Containers/AIなどのDefenderプランによる脅威検知・アラート |

- 2026-05にDefenderポータル（security.microsoft.com）への統合がGA。CSPMと脅威保護、資産インベントリ、Cloud secure scoreをDefenderポータルで一元的に扱える。
- 機能を「無料（Foundational CSPM）」と「有料プラン」に分けて覚えるのが試験対策の基本。

## 基本用語

| 用語 | 説明 |
|---|---|
| MCSB（Microsoft Cloud Security Benchmark） | 既定で割り当てられるセキュリティ標準。推奨事項の元になる |
| 推奨事項（Recommendation） | 標準に対して非準拠のリソースと修復手順。重大度・リスクが付く |
| セキュアスコア / Cloud secure score | 推奨事項の対応度合いを数値化した指標。Defenderポータル側はリスクベースのCloud secure score（2026-05から日次計算） |
| 適用除外（Exemption） | 推奨事項を特定リソースで評価対象外にする。理由は「軽減済み（Mitigated）」「リスク受容（Waiver）」 |
| 規制コンプライアンス | PCI DSS、ISO 27001、NIST SP 800-53などの標準を追加し、準拠状況をダッシュボードで確認 |
| 攻撃パス分析 | 悪用されうる経路を、インターネット露出から重要資産までグラフで示す（Defender CSPM） |
| クラウドセキュリティエクスプローラー | セキュリティグラフに対してクエリで資産やリスクを横断検索する（Defender CSPM） |
| エージェントレススキャン | VMディスクのスナップショットを使い、エージェントなしで脆弱性やシークレットを検出する |
| MDE / MDVM | Defender for Endpoint（EDR）と Defender Vulnerability Management（脆弱性評価）。Servers向けの中核 |
| EASM | Defender External Attack Surface Management。外部から見える未管理資産や脆弱性を発見する |
| ワークフローの自動化 | アラートや推奨事項をトリガーにLogic Appsを実行する |
| 連続エクスポート | アラートや推奨事項をLog Analytics / Event Hubへ継続的に送る |

## プラン・設定

### CSPM（ポスチャ管理）

| 機能 | Foundational CSPM（無料） | Defender CSPM（有料） |
|---|:-:|:-:|
| MCSBの推奨事項・セキュアスコア・資産インベントリ | ○ | ○ |
| マルチクラウド（AWS/GCP）の推奨事項 | ○ | ○ |
| 攻撃パス分析・クラウドセキュリティエクスプローラー | － | ○ |
| エージェントレスのVMスキャン（脆弱性・シークレット） | － | ○ |
| データ認識ポスチャ（機密データの検出） | － | ○ |
| ガバナンスルール（担当者・期限の自動割り当て） | － | ○ |
| DevOpsポスチャ・コードからクラウドまでのマッピング・GHAS連携 | － | ○ |
| API・AIのポスチャ管理、EASM連携 | － | ○ |

- 「Defender CSPMでシークレットをスキャン」はSC-500の出題項目に明記されている。
- Foundational CSPMについて、新規サブスクリプションでの既定有効からオプトインへの移行が第三者情報で報じられているが、公式リリースノートでは確認できなかった（要検証）。

### ワークロード保護プラン（CWP）

| プラン | 押さえるポイント |
|---|---|
| Defender for Servers P1 | MDE統合（EDR）、MDVMによる脆弱性評価。Arc経由でオンプレ・AWS・GCPも対象 |
| Defender for Servers P2 | P1の全機能に加え、JIT VMアクセス、ファイル整合性監視（FIM）、エージェントレススキャン、Log Analyticsの無料取り込み枠（500MB/日）。「上位機能が必要ならP2」と覚える |
| Defender for Storage | アクティビティ監視、アップロード時のマルウェアスキャン、機密データの脅威検知。ストレージアカウント単位で有効/無効を上書きできる |
| Defender for Databases | Azure SQL、マシン上のSQL Server、オープンソースRDB（PostgreSQL/MySQL）、Cosmos DB。脆弱性評価（VA）と脅威保護 |
| Defender for Containers | AKS/EKS/GKE/Arc対応Kubernetes。イメージの脆弱性評価、ランタイム保護（Defenderセンサー）、K8sの構成評価（Azure Policyアドオン） |
| Defender for Key Vault | 不審なアクセスやアクセスパターンの異常を検知 |
| Defender for AI Services | Azure OpenAI/Foundry上のAIへのプロンプトインジェクション・脱獄・データ漏えいなどを検知。「データとAIのセキュリティダッシュボード」で監視 |
| Defender for App Service / Resource Manager / APIs | Webアプリ、ARM操作、API（APIM経由）の脅威検知 |

- プランは原則サブスクリプション単位で有効化する（Storage・Serversはリソース単位の上書きも可）。
- 有効化には、サブスクリプションの所有者・共同作成者・セキュリティ管理者のいずれかが必要。閲覧だけならセキュリティ閲覧者で足りる。

### JIT VMアクセス（頻出）

| 項目 | 内容 |
|---|---|
| 前提 | Defender for Servers P2 |
| 仕組み | NSG / Azure Firewallの受信ルールで管理ポートを既定拒否にし、申請時だけ送信元IP・時間を限定して開放する |
| 既定ポート | 22（SSH）、3389（RDP）、5985/5986（WinRM） |
| 既定の最大要求時間 | 3時間 |
| 申請方法 | ポータル（VM画面・Defender for Cloud）、PowerShell、REST API |
| 必要な権限 | 申請者には対象VMとJITポリシーへの読み取り・initiate権限が必要（最小権限のカスタムロールで付与） |

### マルチクラウド・ハイブリッド接続

| 対象 | 接続方法 |
|---|---|
| AWS | Defender for Cloudのセキュリティコネクタ＋CloudFormationテンプレート |
| GCP | セキュリティコネクタ＋Cloud Shellスクリプト（またはTerraform） |
| オンプレミス・他クラウドのサーバー | Azure Arcで接続してDefender for Serversを適用（AWS/GCPのVMはコネクタからArcを自動プロビジョニング可能） |
| GitHub / Azure DevOps / GitLab | DevOpsセキュリティ用のコネクタ（ポスチャ評価はDefender CSPMが必要） |

## 2026年の主な更新

| 時期 | 内容 | 状態 |
|---|---|---|
| 2026-02 | CIEM：非アクティブIDの判定を「未使用のロール割り当て（90日間）」に変更 | GA |
| 2026-02 | Foundryで作ったAIエージェントへの脅威保護 | プレビュー |
| 2026-03 | Azure Machine LearningのAIモデルのセキュリティスキャン | プレビュー |
| 2026-03 | マルウェア検出時の自動修復（BLOBを論理削除して復元可能に） | GA |
| 2026-04 | コンテナのランタイムマルウェア検知・ブロック（AKS/EKS/GKE） | GA |
| 2026-05 | DefenderポータルへのDefender for Cloud統合、Cloud secure scoreの日次計算 | GA |
| 2026-05 | GitHub Advanced Securityとの連携（Defender CSPMが必要） | GA |
| 2026-05 | Azure Filesのオンデマンドマルウェアスキャン | GA |
| 2026-06 | AWS/GCP向けの推奨事項（200件超）をCloud secure scoreに反映 | GA |
| 2026-06 | AWS RDS上のオープンソースDBの保護 | GA |
| 2026-07 | コンテナ単位のKSPM推奨事項、K8sの構成ミスをアドミッション時に監査・ブロック、サーバーレスコンテナのポスチャ管理 | GA |
| 2026-07 | 旧プラン（AKS・ACR・DNS、旧価格モデルのKey Vault・ARM）をAPIで有効化できなくなった。移行先はContainers/Servers/固定価格モデル | 変更 |
| 2026-07 | データベース単位のSQL VA推奨事項 | GA |
| 2026-10 | 対象を絞ったオンデマンドマルウェアスキャン（BLOB・パス単位） | GA |
| 2026-10 | Defenderポータルでのサーバーセキュリティ新UI、プラン管理（Azureポータルは閲覧のみに） | プレビュー |
| 2026-11 | Defender for Serversの課金変更（P1でクライアントOSを課金対象外に、など） | 適用 |
| 2027-08-16 | Defender for SQLの従来API（VA/ATP）を廃止予定 | 予告 |

- SC-500の問題は「主にGA機能」から出る（プレビューも一部あり）。上の表のプレビュー項目は深追いしなくてよい。

## SC-500で覚えること

### 出題範囲とDefender for Cloudの関連項目

試験: SC-500「Implementing End-to-End Security Controls for Cloud and AI Workloads」／合格点700／120分／日本語受験可。

| 分野（配点） | Defender for Cloud関連の出題項目 |
|---|---|
| ID・アクセス・ガバナンス（20–25%） | Defender CSPMでのシークレットスキャン、Defender for Key Vault、規制コンプライアンス評価、セキュリティ標準と推奨事項の設定 |
| ストレージ・DB・ネットワーク（25–30%） | Defender for Storageの脅威保護設定、Azure各種DBへのDefender for Databases適用 |
| コンピューティング（20–25%） | Defender for AI Servicesの有効化、データとAIのセキュリティダッシュボード、JIT、Defender for Serversのオンボード（ハイブリッド・マルチクラウド）、脆弱性スキャン・EDR設定、エージェントレススキャン、Defender for Containers |
| ポスチャ管理・監視（20–25%） | Defender CSPMでのリスク特定、フレームワーク準拠評価、CWPプランの有効化、AWS/GCP接続、MDVM設定、EASM |

→ Defender for Cloudは全4分野に出る。最重要サービスとして扱う。

### 暗記チェックリスト

- [ ] Foundational CSPM（無料）とDefender CSPM（有料）の機能の違い（攻撃パス・エクスプローラー・エージェントレス・データ認識・ガバナンス・DevOpsはDefender CSPM）
- [ ] Servers P1とP2の違い（JIT・FIM・エージェントレス・500MB/日の無料取り込みはP2）
- [ ] JITの前提（P2）、既定ポート、NSG/Firewallとの連携、最大3時間
- [ ] AWS=CloudFormation、GCP=Cloud Shell、オンプレ=Azure Arc
- [ ] 既定の標準はMCSB。規制標準（PCI DSS、ISO 27001など）は追加して使う
- [ ] 適用除外の理由は「軽減済み」「リスク受容」の2種類
- [ ] ワークフローの自動化はLogic Apps、連続エクスポートはLog Analytics/Event Hub、SIEM連携はSentinel
- [ ] Storageのマルウェアスキャンはアップロード時とオンデマンド。検出後の自動修復は論理削除
- [ ] Containersは「センサー（ランタイム）＋エージェントレス（脆弱性評価・構成評価）＋Azure Policyアドオン（K8sの構成評価）」の組み合わせ
- [ ] Defender for AI Servicesはプロンプト攻撃の検知。ダッシュボード名は「データとAIのセキュリティダッシュボード」
- [ ] 権限：プラン有効化はセキュリティ管理者以上、閲覧はセキュリティ閲覧者

### ひっかけ注意

| よくある誤解 | 正しくは |
|---|---|
| JITはDefender for Serversを有効にすれば使える | P2が必要 |
| 攻撃パス分析は無料で使える | Defender CSPMが必要 |
| AWSのEC2を保護するにはAMAを入れる | セキュリティコネクタ＋Arc（MDEとエージェントレス）を使う。Log Analyticsエージェント（MMA）は廃止済み |
| AKS用・ACR用のDefenderプランを有効にする | 旧プラン。現在はDefender for Containersに統合 |
| Key Vaultの不審アクセス検知はKey Vaultの診断ログだけで足りる | Defender for Key Vaultで検知・アラートを出す |

## 出典

- [SC-500 学習ガイド（Microsoft Learn）](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-500)
- [Cloud and AI Security Engineer Associate 認定ページ](https://learn.microsoft.com/en-us/credentials/certifications/cloud-and-ai-security-engineer-associate/)
- [Defender for Cloud リリースノート](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes)
- [推奨事項・アラートの変更予定](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes-recommendations-alerts)
