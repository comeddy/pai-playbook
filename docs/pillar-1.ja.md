---
ko_hash: f1cedb558035fe614a397ac1ce06442138ff28e1
---
# Pillar 1 — データ収集 & 処理 (Data Collection & Processing)


_最終更新: 2026-11 · owner: Youngjin · volatility: 中（データセットのバージョン・サイズは高）_
_個別項目は別途表記が無い限りページメタデータ（owner/updated/volatility）を継承。項目別に owner を指定する場合は項目フッターを追加。_
[← index へ](index.md)

> **L0 TL;DR**: ロボット学習が必要な業務では利用権・形式・品質を先に確認します。全顧客にデータ基盤から勧めず、[業務適合性](start.md#fit)と[収集手順](execution.md#data)で範囲を決めます。

---

> **確認範囲**：ページ更新日は全項目の再確認日ではありません。主要訂正の日付・再現/人の確認状態は[根拠](evidence.md)を参照し、既存項目の確認日は従来どおり適用します。

## このピラーで顧客が最も頻繁に問う質問 Top 3

> 質問は探索例であり、実測した問い合わせ頻度順位ではありません。

1. **「ロボット学習データはどこで手に入れますか? オープンデータセットをそのまま使ってもいいですか?」** → [オープンロボットデータセット](#1-オープンロボットデータセット--ga)（⚠️ まずライセンスを見よ）
2. **「実データが不足していますが、合成データで埋められますか?」** → [合成データ生成](#2-合成データ生成--isaac-sim-sdg--replicator--ga)、[Cosmos WFM](#3-nvidia-cosmos-world-foundation-models--gaオープンモデル--aws-はセルフホスティングコンピュート)
3. **「自社ロボットのテレオペレーション/ROS bag[^rosbag] データを AWS でどう学習パイプラインにしますか?」** → [データパイプライン リファレンスアーキテクチャ](#4-ロボット学習データパイプライン-リファレンスアーキテクチャ--ga)、[フォーマット & 変換](#5-データフォーマット--変換--lerobot-v3--rlds--ga)

> **L0/L1**: データ経路は業務ごとに異なります。基準モデルの失敗原因で実演・公開・合成データを選び、利用権と学習評価分離を守ります。

```mermaid
graph LR
    O["オープン/Web データ<br>事前学習"] --> LAKE[(S3 データレイク)]
    SYN["合成/シミュレーション<br>拡張"] --> LAKE
    TEL["テレオペレーション/実データ<br>ファインチューニング"] --> LAKE
    LAKE --> PIPE["変換 · 品質検査<br>Glue / Batch"]
    PIPE --> TRAIN["学習パイプライン<br>SageMaker / HyperPod"]
```

> **規模感 — データピラミッド** `[1]`: 3層の代表的な規模は、(1) インターネット画像・テキスト **~58.5億ペア**（[LAION-5B](https://arxiv.org/abs/2210.08402)）、(2) 人の一人称作業映像 **3,670時間**（[Ego4D](https://arxiv.org/abs/2110.07058) — 931人・74都市・9か国）、(3) ロボットテレオペレーション **~100万エピソード**（[OXE](https://arxiv.org/abs/2310.08864) 合計；単一セットでは DROID 76k）です。単位が層ごとに異なる（ペア・時間・エピソード）ため **桁数の比較としてのみ** 読むこと — 一つの軸に並べると存在しない比率を引用することになります。核心的な洞察は二つ: ① **関節コマンド（joint command）を含む層は最下層（テレオペレーション）だけ** — 上の2層は物体知識・動作の順序は与えますが、action は決して与えられません。② **シミュレーションはこのピラミッドの層ではない** — 収集ではなく生成なので、規模は「人を何時間使えるか」ではなくコンピュートで決まります（→ [pillar-3](pillar-3.md)）。だからこのピラーの実務上の問いは結局「上の層から最下層をどれだけ引き出せるか」なのです。

---

## 1. オープンロボットデータセット  🟢 GA

**L0 TL;DR**: VLA[^vla] 事前学習の事実上の標準コーパス。ただし **各データセットのライセンスが商用配布の可否を左右する** ため、顧客がモデル重みを商用リリースする計画なら、ライセンス監査が最初のステップです。

**顧客ニーズ/課題**: 「ゼロからデータを集める余力は無く、公開されたもので始めたい。でもこれを商用製品に使ってもいいのか?」

**ソリューション概要** `[1]`:

- **[Open X-Embodiment (OXE)](https://robotics-transformer-x.github.io/)** — ~1M+ エピソード[^traj]、22 embodiment[^embodiment]、60余のデータセットを統合。OpenVLA・RT-2-X・π0・GR00T の標準事前学習コーパス。⚠️ **ライセンスはコンポーネントごとに異なる**（多くは CC-BY-4.0/Apache-2.0、一部は research-only）→ 商用ならコンポーネント単位の法務監査が必須。`[1]` arxiv 2310.08864
- **[DROID](https://droid-dataset.github.io/)** — 76,000 テレオペレーション軌跡、350時間、Franka。ライセンス **CC-BY-4.0**（商業フレンドリー）。ファインチューニング段階の標準。`[1]` droid-dataset.github.io
- **[AgiBot World](https://agibot-world.com/)** — ~1,003,672 軌跡（~43.8TB）で最大規模。⚠️ **ライセンス CC BY-NC-SA 4.0 = 非商業**。研究・ベンチマークは可能だが **商用派生重みの配布は不可**。`[1]` arxiv 2503.06669
- **[RoboMIND](https://arxiv.org/abs/2412.13877)** — 107k 軌跡、4 embodiment、失敗デモ 5k を含む（貴重）。ライセンスは HF で再確認が必要。`[1]` arxiv 2412.13877

**AWS マッピング**: S3（データレイク）+ FSx for Lustre（学習時にダウンロード不要の高速チャネル）+ SageMaker/HyperPod。データセットは Hugging Face Hub または原本から S3 にミラーリング後に使用。

**意思決定基準**:

- 商用製品が目標 → **DROID / RoboMIND（ライセンス確認）中心**、AgiBot World は除外、OXE は商用可能なコンポーネントのみフィルタリング。
- 研究・PoC・内部ベンチマーク → 全て使用可能（AgiBot World 含む）。
- 特定の embodiment（自社ロボット）と形態が異なる場合は事前学習用にのみ使い、実デモでファインチューニングする前提。

```mermaid
graph TD
    Q{商用デプロイ計画?} -- はい --> C{データセットライセンス}
    Q -- 研究 · PoC · ベンチマーク --> ALL["全て使用可能<br>AgiBot World 含む"]
    C -- CC-BY-4.0 --> DROID["DROID 🟢<br>商業フレンドリー"]
    C -- コンポーネント別に混在 --> OXE["OXE ⚪<br>商用可分のみフィルタ"]
    C -- CC BY-NC-SA 4.0 --> AGI["AgiBot World ⛔<br>商用配布は不可"]
```

**顧客事例**: 事例待ち（韓国の公開事例は未確認 — 韓国ロボット企業の多くが現在 NVIDIA アライン）。

**➡️ 次のアクション**: 顧客が商用計画なら **① 目標 embodiment の確認 → ② データセットライセンス監査シート（OXE コンポーネント別）の提供 → ③「S3 ミラーリング + FSx Lustre 学習チャネル」PoC の提案**。ライセンスリスクを初回ミーティングで指摘するだけで信頼を確保。

**🔗 関連資産**: （社内データセットライセンス監査テンプレート — 作成が必要 ⚠️）

<details markdown="1"><summary>🔄 揮発性データ（バージョン・サイズ — 更新対象）</summary>

| データセット | 規模 | ライセンス | 商用可能 | 確認日 |
|---|---|---|---|---|
| OXE | ~1M+ ep, 22 embodiment | コンポーネント別に混在 | 一部（監査が必要） | 2026-07 |
| DROID | 76,000 軌跡, 350h | CC-BY-4.0 | ✅ | 2026-07 |
| AgiBot World | ~1.0M 軌跡, 43.8TB | CC BY-NC-SA 4.0 | ❌ 非商業 | 2026-07 |
| RoboMIND | 107k 軌跡, 失敗 5k | HF 確認が必要 | ⚠️ 未確認 | 2026-07 |

_注意: 一部のアグリゲーターが DROID を「92,233 ep/Apache-2.0」と表記するが、これは LeRobot-v3 リパッキングと推定され、公式は 76k/CC-BY-4.0。引用時は公式値を使用。_
</details>

---

## 2. 合成データ生成 — Isaac Sim SDG + Replicator  🟢 GA

**L0 TL;DR**: 実データが不足している認識(perception)・操作タスクにおいて、シミュレーターで **アノテーションまで自動で付いた学習データを大量生成** します。NVIDIA Isaac Sim 5.x が GA かつオープンソースなので参入障壁が低いです。

**顧客ニーズ/課題**: 「自社の工場/倉庫環境のデータがほとんど無い。ラベリングコストも負担できない。シミュレーションで作れるのか?」

**ソリューション概要** `[1]`: [Isaac Sim](https://developer.nvidia.com/isaac/sim) の **Replicator** でドメインランダマイゼーション[^dr]（照明・質感・ポーズ・カメラ）ベースの合成画像/セグメンテーション/バウンディングボックスをプログラム的に（Replicator Functional API）生成。Isaac Sim **5.0 GA（2025-08 SIGGRAPH）**、オープンソース（GitHub）、5.1 GA、6.0 は GTC'26 早期開発者リリース（2026-03/06）。`[1]` developer.nvidia.com, github.com/isaac-sim

- **WFM ベースのデータ増幅 — GR00T-Dreams/DreamGen** `[1]/[3]`: 少数の実デモから「dream」軌跡を生成して学習データを増幅する経路です。NVIDIA は GR00T N1→N1.5 の更新に必要なデータ確保を **手動テレオペレーション ~3か月 → 約36時間** に短縮したと発表しました（[DreamGen, arXiv:2505.12705](https://arxiv.org/abs/2505.12705)）。⚠️ 時間短縮値はベンダー自身の数値 — 方向性の指標としてのみ引用。

**AWS マッピング**: EC2 **G6e**(L40S)・**G7e**(RTX PRO 6000 Blackwell) GPU インスタンスで Isaac Sim を実行 + **AWS Batch** で大規模オフラインデータ生成ジョブを並列化 + S3 保存。NICE DCV でリモートストリーミング（→ [pillar-3](pillar-3.md) 参照）。

**意思決定基準**:

- 認識タスク（検出・分割・ポーズ推定）→ 合成データ ROI は非常に高い（ラベルが無料）。
- 操作ポリシー(manipulation policy) → 合成のみではドメインギャップが大きい。必ず実デモでのファインチューニング + sim-to-real 方法論を併行（→ [pillar-4](pillar-4.md)）。
- Isaac Sim vs オープンソース（Genesis/MuJoCo）の選択 → [decisions](decisions.md)。

**顧客事例**: 事例待ち（韓国の明示的事例は未確認）。

**➡️ 次のアクション**：CAD/USD、センサー・ラベル要件、環境制作期間を先に確認します。[実行手順](execution.md#simulation)で基準方式と品質を比較し、準備と実行を別に見積もります。

**🔗 関連資産**:

- プレイブック: [pillar-3 シミュレーション](pillar-3.md)
- （社内 Isaac-on-AWS ワークショップ deck — 確認が必要 ⚠️）
- [VAMS — Visual Asset Management System](https://github.com/awslabs/visual-asset-management-system) — awslabs。USD シーン·点群·CAD などビジュアルアセットの一元管理（バージョン·リネージ·ビューア）、シミュレーション環境·学習データ管理向け。CDK サーバーレス、near-production-grade · 2026-01 からは Isaac Lab 統合により AWS Batch GPU で RL ポリシーの学習・評価まで対応（[公式ブログ](https://aws.amazon.com/blogs/physical-ai/gpu-accelerated-robotic-simulation-training-with-nvidia-isaac-lab-in-vams/)）、2.6（2026-10）でワークフローオーケストレーションを再設計（[新着情報](news.md#vams-2-6)）
- [スケーラブルな Physical AI データ生成 — Blender レンダリングの分散](https://github.com/aws-samples/sample-scalable-physical-ai-data-generation) — aws-samples. 収集したロボットエピソードを Blender で再構成し、ドメインランダマイゼーションを適用して、AWS Deadline Cloud の GPU ワーカーにレンダリングを分散する CDK アプリです。⚠️ テレオペレーションアプリ（Stage 1）、Blender シーン、ロボット設定はリポジトリに含まれず、既存の Deadline ファームと GPU フリートが必要です（README 記載）
- [エージェント駆動のシミュレーション実演データ生成](https://github.com/aws-samples/sample-agentic-simulation-robot-teleoperation) — aws-samples. Bedrock 上の Strands エージェントが Isaac Lab のシミュレーション SO-101 アームでピック&プレースを行い、LeRobot v3 データセットを生成します。成否はシミュレーターの正解値で別途判定します。⚠️ README では単一ユーザー向け研究インスタンスとされ、環境サーバーは localhost で認証がなく、GPU は稼働中課金されます

---

## 3. NVIDIA Cosmos World Foundation Models  🟢 GA（オープンモデル · AWS はセルフホスティングコンピュート）

**L0 TL;DR**: 物理世界を予測・生成する基盤モデル[^wfm]で、シミュレーション資産・未来フレーム・行動シミュレーションを作ってデータ拡張に使います。オープン重みなので **AWS コンピュート（EKS/Batch/G7e）上でセルフホスティング可能** — ただし ⚠️ AWS は NVIDIA が名指しした Cosmos マネージドホストではありません（→ [pillar-3](pillar-3.md)）。「ワールドモデルで作ったデータで実デプロイ用ポリシーを学習」もまだアーリーアダプター段階です。

**顧客ニーズ/課題**: 「シミュレーターのシーンを一つ一つ作れない。多様な現実的シナリオを自動生成したい。」

**ソリューション概要** `[1]/[3]`: Cosmos WFM が合成ワールド生成 + ビジョン推論 + 行動シミュレーションを提供。**Cosmos 3** が最新（2026-05-31 リリース、GTC Taipei 2026-06 発表）。FieldAI・Skild AI・Generalist AI などがデータ生成に使用。`[1]` nvidianews.nvidia.com

- ⚠️ **Hype 警戒**: 「印象的な生成デモ」と「このデータで学習したポリシーが実デプロイされた」は別物です。後者は現在少数のアーリーアダプター事例のみ存在 → 実戦の成熟度は **Preview レベルとして扱う**。

**AWS マッピング** `[3]`: **セルフホスティング リファレンスアーキテクチャ** — Cosmos NIM コンテナを **Amazon EKS**（リアルタイム）または **AWS Batch**（大規模オフライン合成データ生成）で顧客が自ら実行。GA なのは AWS コンピュートサービス（EKS/Batch/G7e）であって「Cosmos-on-AWS 製品」ではありません。`[3]` aws.amazon.com/blogs/hpc/running-nvidia-cosmos-world-foundation-models-on-aws

**意思決定基準**:

- 大量の多様性が必要な認識・ナビゲーションデータ → 試す価値が高い。
- 精密操作ポリシーの唯一のデータ源とすること → まだリスク。補助的な拡張として位置づけ。

**顧客事例**: **NAVER Labs** — ストリートビュー・空間データで「Seoul World Model」構築に Cosmos を使用（2026-06 NVIDIA 提携）。⚠️ **NVIDIA アライン（AWS ではない）** `[3]`。**Doosan Robotics** — Agentic Robot OS に Cosmos を統合（NVIDIA アライン）`[3]`。

**➡️ 次のアクション**：Cosmosの管理型・セルフホストを運用負担、処理場所、利用権、品質、費用で比較し、要件を満たす場合にAWSを選びます。

**🔗 関連資産**: [pillar-2 モデル学習](pillar-2.md) · [pillar-3 シミュレーション](pillar-3.md)

---

## 4. ロボット学習データパイプライン リファレンスアーキテクチャ  🟢 GA

**L0 TL;DR**: 収集（テレオペレーション/センサー/ROS bag）→ S3 レイク → 変換・品質検査 → FSx Lustre 学習チャネル → HyperPod 学習 → 検証。個別サービスは全て GA ですが、**マニピュレーションロボット向けのエンドツーエンド公開事例はまだありません**（正直な統合検証課題）。

**顧客ニーズ/課題**: 「自分たちが集めたソースデータ（ロボットログ、カメラ、ROS bag）が S3 に溜まっているだけ。これを学習可能な形態で流したい。」

**ソリューション概要** `[1]`:

- **収集/保存**: S3（ソースデータレイク、ティアリングでコスト管理）
- **変換/ラベル**: AWS Glue/Batch（フォーマット変換・品質フィルタ）、必要に応じて SageMaker Ground Truth（ラベリング — ただしロボット特化の公開事例なし）
- **学習チャネル**: FSx for Lustre を SageMaker 学習チャネルとしてマウント → ダウンロード不要で高速 read
- **学習**: SageMaker HyperPod（→ [pillar-2](pillar-2.md)）

```mermaid
graph LR
    SRC["テレオペレーション · センサー<br>ROS bag"] --> S3[(S3 データレイク)]
    S3 --> CONV["変換 · 品質検査<br>Glue / Batch"]
    CONV --> FSX["FSx for Lustre<br>学習チャネル"]
    FSX --> HP["SageMaker HyperPod<br>学習"]
    HP --> VAL["検証"]
```

**各サービスがパイプラインで実際に担うもの** `[1]`（docs 2026-07 確認）:

| サービス | 技術要約 | ロボットデータの観点 |
|---|---|---|
| **S3** | 事実上無限にスケールするオブジェクトストレージ + ストレージクラスの階層化（読まれない原本は低コスト層へ） | テレオペ原本・ROS bag をそのまま貯めるランディングゾーン |
| **FSx for Lustre** | **DRA（data repository association）**で S3 と連携する並列ファイルシステム — 学習ジョブは S3 からの初期ダウンロードなしにファイルシステムとして高速ランダムアクセスでき、反復エポックの S3 リクエスト費用も削減 | 大規模エピソードのシャッフル・反復読み込みのボトルネックを解消 |
| **Glue** | サーバーレス ETL[^etl] — クローラーがスキーマを把握し、ジョブがフォーマット変換・品質フィルタを実行 | rosbag→LeRobot/RLDS カスタムコンバーターを載せる場所（5 節） |
| **Batch** | コンテナバッチジョブのキュー・スケジューリング、マルチノード並列（MNP）・GPU ジョブ、FSx 連携 | 数千エピソードの変換・合成データ生成の大規模並列化 |
| **Ground Truth** | ヒューマンインザループのラベリングワークフォース・ワークフロー | ロボットデータはほぼ自動ラベル — 成功/失敗の検収など補助用途 |
| **HyperPod** | → [pillar-2](pillar-2.md) の学習スタック表を参照 | このパイプラインの最終消費者 |

**AWS マッピング**: S3 · FSx for Lustre · Glue · Batch · SageMaker Ground Truth · HyperPod。（全て GA）

**意思決定基準**:

- データセット < 数 TB、アクセスパターンが単純 → S3 直接ストリーミング（HyperPod/LeRobot streaming）で十分、FSx は省略可能。
- 反復エポック・大規模・ランダムアクセスがボトルネック → **FSx for Lustre** を導入。
- ラベリング物量が大きく人手検収が必要 → Ground Truth。ただしロボットデータは大抵自動ラベル（シミュレーション/テレオペレーション記録）なので必要性は低い。

**顧客事例**: **Zoox** — SageMaker HyperPod でマルチモーダル AV 基盤モデルを学習、64+ GPU で 95% 使用率 `[1]/[3]`。⚠️ **自動運転(AV)であってマニピュレーションロボットではない** — リファレンスアーキテクチャの根拠としてのみ使用、マニピュレーション事例として誇張禁止。

**➡️ 次のアクション**: **リファレンスアーキテクチャ図（S3→FSx→HyperPod）をホワイトボードで描いてあげ**、顧客のデータ規模・アクセスパターンで FSx の必要性を判断。ROS bag がソースなら下記5番（変換ギャップ）と接続。

**🔗 関連資産**: [pillar-2 モデル学習](pillar-2.md) · [decisions: GPU 確保戦略](decisions.md)

---

## 5. データフォーマット & 変換 — LeRobot v3 / RLDS  🟢 GA

**L0 TL;DR**: ロボットデータの二大支配的フォーマット[^fmt]は **RLDS**（TFDS ベース、VLA 学習パイプラインがネイティブに消費）と **LeRobotDataset v3**（Parquet+MP4、HF エコシステムの相互交換標準）です。**ROS 2 bag → 学習フォーマットの変換は標準ツールが無くカスタム** が必要で、これが AWS パイプラインの機会です。

**顧客ニーズ/課題**: 「自分たちのデータは ROS 2 bag だが、VLA 学習コードは RLDS/LeRobot を求める。どう変換する?」

**ソリューション概要** `[1]`:

- **[LeRobotDataset v3.0](https://github.com/huggingface/lerobot)** — エピソード多数を単一の Parquet にまとめ、MP4 ビデオ + メタデータで境界を管理、Hub ネイティブストリーミング。`lerobot >= 0.4.0`、最新は **v0.6.0（2026-07-06）**。NVIDIA もデータセットを LeRobot v3 で再配布中（相互交換の標準化が進行中）。`[1]` github.com/huggingface/lerobot
- **[RLDS](https://github.com/google-research/rlds)** — OpenVLA・RT-2-X・π0・GR00T がネイティブに消費。依然として VLA 学習の標準。
- ⚠️ **ギャップ**: lerobot リポジトリに **ネイティブな ROS 2 bag コンバーターが無い**。rosbag2 → LeRobot/RLDS の大規模変換は DIY。

**AWS マッピング**: **カスタム rosbag2→LeRobot/RLDS コンバーター** をコンテナとして **AWS Glue/Batch** に載せて大規模並列変換 + S3 保存。HyperPod/学習段階は S3 ストリーミングまたは FSx。

**意思決定基準**:

- 学習フレームワークが LeRobot 系 → LeRobotDataset v3。
- OpenVLA/GR00T/π 系の公式レシピ → RLDS。
- ソースが ROS 2 bag → 変換ジョブをパイプライン初期に設計（事後追加はコストが大きい）。

**顧客事例**: 事例待ち。

**➡️ 次のアクション**: 顧客データが ROS bag なら **「Glue/Batch ベースの rosbag2→LeRobot 変換ジョブ」をパイプライン設計1日目に含める** よう提案（SA が先んじて指摘すれば大きな信頼）。再利用可能なコンバーターを社内資産化すること。

**🔗 関連資産**: （社内 rosbag2 変換コンバーター — 新規開発の機会 ⚠️）

---

## 6. テレオペレーションデータ収集パイプライン  🟡 Preview（オープン HW は 🔵 Research-only）

**L0 TL;DR**: 高品質な実デモの源泉。**オープンテレオペレーションハードウェア（ALOHA/GELLO）は研究・DIY 段階** であり、実戦の大規模テレオペレーションはヒューマノイド企業の **非公開データファクトリー** です。SA が扱う地点はハードウェアではなく、**テレオペレーションストリームを AWS へ収集・保存・精製するパイプライン** です。

**顧客ニーズ/課題**: 「人がロボットを遠隔操縦して集めたデモをリアルタイムで収集・保存し、学習キューに入れたい。」

**ソリューション概要** `[1]/[4]`:

- オープン HW: **[ALOHA/Mobile ALOHA](https://tonyzhaozh.github.io/aloha/)**（両腕の低価格テレオペレーション）、**[GELLO](https://wuphilipp.github.io/gello_site/)**（<$300 のリーダーアーム、MIT ライセンス）— ラボで広範に複製されるが商用製品 SKU は無く、**Research-only**。`[1]`
- 実戦: Figure・1X・Physical Intelligence・Tesla が VR リグのテレオペレーションファームを運営（1日数時間）。⚠️ **証拠はメディア・デモレベル、公開パイプラインは無し** `[4]`。
- SA の焦点: テレオペレーションのテレメトリストリーム → S3 収集 → 自動ラベル（成功/失敗、タスクタグ）→ 学習データセット化。

**AWS マッピング**: IoT Core/Kinesis（ストリーム収集）→ S3 → Glue（精製・ラベル）→ [5番のフォーマット変換] → 学習。（エッジ連携は [pillar-4](pillar-4.md)）

**意思決定基準**:

- 少量・高品質デモが目標（ファインチューニング）→ テレオペレーション投資の価値が高い。
- 大量の多様性が目標（事前学習）→ 合成/オープンデータがコスト効率的。テレオペレーションは最後のファインチューニング用に限定。

**顧客事例**: 事例待ち（公開パイプラインの不在）。

**➡️ 次のアクション**: 顧客がテレオペレーションデータを集めているなら **「収集ストリーム → S3 → 自動ラベル → 学習キュー」パイプラインを標準化** してあげよ。オープン HW 自体の推奨は慎重に（research-only を明示）。

**🔗 関連資産**:

- プレイブック: [pillar-4 エッジデプロイ](pillar-4.md) · [radar: ALOHA/GELLO](radar.md)
- [LeRobot テレオペ収集 on Greengrass サンプル](https://github.com/aws-samples/sample-lerobot-data-collection-on-aws-iot-greengrass) — aws-samples。Greengrass v2 カスタムコンポーネントで SO-ARM101（リーダー/フォロワー）+デュアルカメラのテレオペレーションを LeRobot v3 形式で記録→S3 へ自動アップロード。Web コンソールから MQTT リモート制御 + KVS ライブ（WebRTC/HLS）・エピソード再生、Jetson AGX Thor で検証済み。「収集→S3」標準化デモの第一候補。⚠️ README 明記の教育・デモ用 — 本番環境での使用禁止（MIT-0）
- [Android PAI データ収集アプリ](https://github.com/aws-samples/sample-physical-ai-data-collector-app) — aws-samples。現場スマートフォン映像+IMU→S3 オフラインキューアップロード。⚠️ 初期サンプル
- [NVIDIA CloudXR 6 on AWS](https://github.com/aws-samples/sample-cloudxr6-on-aws) — aws-samples。GPU でレンダリングした OpenXR シーンを Quest・Vision Pro ヘッドセットへストリーミング — シミュレーション内の XR テレオペレーションでデモデータを集める経路。レイテンシの根拠は AWS 自身のテスト 1 件（LA Local Zone、pose-to-render 約 35 ms）のみで、韓国のリージョン・Local Zone からのレイテンシは別途実測が必要（[新着情報](news.md#cloudxr-6)）
- [エッジのテレオペレーション収集→LeRobot 変換ワークショップサンプル](https://github.com/aws-samples/sample-physical-ai-edge-data-ingestion-and-preparation) — aws-samples. Greengrass コンポーネントが SO-101 実機（または Isaac Sim のシミュレーションアーム）のテレオペレーションを MCAP で記録して S3 にアップロードし、SageMaker の処理ジョブが LeRobot v3 データセットに変換します。⚠️ README 記載：ワークショップ付属のサンプルで本番ソフトウェアではありません。アカウントあたり 1 スタックのみです
- [Robot Reel — LeRobot エピソードのオフライン再生・検証](https://github.com/aws-samples/sample-physical-ai-robot-reel) — aws-samples. LeRobotDataset のエピソード 1 件を、オフライン HTML 再生ページ（カメラ映像、指令値と実測の関節チャート）と SHA-256 ハッシュ付きで書き出すローカルツールです（AWS アカウント不要）。⚠️ README 記載：学習・実験用のサンプルで、実行の成否判定やファイル作成者の証明は行いません

---

## このピラーの正直な現実（SA 必読）

- **AWS マニピュレーションロボットデータパイプラインの公開エンドツーエンド事例は無い。** 実在の根拠は (a) Cosmos セルフホスティング on EKS/Batch（リファレンスアーキテクチャ）、(b) Zoox HyperPod（AV）、(c) Agility on EC2 G7e のみ。マニピュレーションの S3/Glue/Ground Truth/FSx パイプラインは **検証済みのデプロイではなく設計パターン/機会** です — 顧客にあるかのように言わないこと。
- **韓国ロボットリーダー（NAVER、Doosan）は現在 NVIDIA アライン。** これは脅威であり機会でもある — AWS は「Cosmos/Isaac を動かす最適なコンピュート・データプラットフォーム」としてポジショニングするのが正直で勝算のある角度。
- **ライセンスが最初のリスク。** AgiBot World（最大規模）が非商業だという事実一つを指摘するだけで顧客の信頼を得られます。

---
_owner: Youngjin · updated: 2026-11 · volatility: 中（データセットのバージョン・サイズは折りたたみブロックで高）· sources: [1] 公式/論文, [3] ベンダーブログ, [4] 未検証_

<!-- 용어 각주 -->

[^vla]: **VLA (Vision-Language-Action)** — カメラ映像（Vision）と自然言語の指示（Language）を入力に、ロボットの動作（Action）を直接出力する基盤モデルです。「コップを掴んで」と言えば関節の動きを生成する、という具合です。🎥 [NVIDIA Isaac GR00T N1 紹介](https://www.youtube.com/watch?v=m1CH-mgpdYg)
[^traj]: **エピソード/軌跡（trajectory）** — ロボットが一つのタスクを開始から終了まで遂行した1回分の記録です。観測（カメラ・センサー）と行動（関節コマンド）の時系列の束であり、ロボット学習データの基本単位です。
[^embodiment]: **embodiment（エンボディメント）** — ロボットの物理的形態・自由度・センサー構成のことです。同じモデルでもロボットアームとヒューマノイドでは embodiment が異なり、データ・ポリシーをそのまま移植できません。
[^dr]: **ドメインランダマイゼーション（Domain Randomization）** — シミュレーションの照明・質感・物体位置・カメラ角度・物理パラメータをランダムに変えながらデータ生成・学習を行う技法です。モデルがどんな環境でも通用する特徴を学べるようになります — sim-to-real ギャップを縮める代表的な処方です。
[^wfm]: **ワールド基盤モデル（WFM, World Foundation Model）** — 物理世界の次のシーンを予測・生成するよう学習された大型モデルです。テキスト・映像プロンプトから物理的にもっともらしい映像・シナリオを作り、ロボット学習データを拡張します。🎥 [NVIDIA Cosmos 紹介](https://www.youtube.com/watch?v=9Uch931cDx8)
[^rosbag]: **ROS bag（rosbag2）** — ロボットオペレーティングシステム ROS 2 がトピック（センサー・コマンドのストリーム）を丸ごと録画する標準ログフォーマットです。ロボット企業の元データの事実上のデフォルト形態ですが、そのままでは学習に使えず変換が必要です。
[^fmt]: **RLDS / LeRobotDataset** — ロボット学習データの二大保存フォーマットです。RLDS は TensorFlow Datasets ベースで主要な VLA 学習コードが直接読み込み、LeRobotDataset（v3）は Parquet+MP4 ベースの Hugging Face エコシステム標準です。
[^etl]: **ETL（Extract-Transform-Load）** — ソースデータを抽出し、学習・分析可能な形に変換・格納するデータ処理パターンです。ロボットパイプラインでは「ROS bag → 学習フォーマット変換 + 品質フィルタ」が ETL に当たります。
