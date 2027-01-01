# Changelog

[![English](https://img.shields.io/badge/lang-English-blue)](#english)
[![한국어](https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-red)](#korean)
[![中文](https://img.shields.io/badge/lang-%E4%B8%AD%E6%96%87-green)](#chinese)
[![日本語](https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-orange)](#japanese)

---

<a id="english"></a>

# English

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Versions are git-tagged (v1.0.0+).

## [Unreleased]

### Added

- aws-samples quarterly survey (2027-01): added 10 related assets — four data generation/capture samples in P1, two training samples in P2, three agent samples plus IoT Bridge for ROS 2 (awslabs) in P5, each with its README caveats, in all four languages
- Workshops & Resources: added the community-built Robot Atlas Physical AI robot workshop (3 tracks, 19 chapters — MuJoCo + Bedrock task planning, AgentCore Runtime·private Fargate·CloudFront deployment, Isaac Sim on EKS Auto Mode GPU Spot) with its live demo, source-stated scope (AI plans only; no policy training or physical robots) and a new MuJoCo term footnote, checked 2026-11-04, also linked from P5 §1 related assets, in all four languages
- Add a re:Invent 2026 section to News, in all four languages: 45 sessions picked from the full 2,415-session event catalog (checked 2026-11-02) across keynotes/panels, Physical AI pipeline, simulation and digital twins, world-model research, model training and data, field operations and edge, and AgentCore — each with PT time, repeat runs, format, a catalog deep link and a one-line focus, plus a scope note that abstracts are advance notices
- Refresh-path registry and source-drift watchdog: every nav page now declares in `refresh.yml` what triggers its refresh and who does it (`routine`/`owner`/`event`), enforced as a deploy gate (`check_refresh_paths.py`); pages mirroring an external source declare it (News ← AWS Physical AI blog RSS, with reasoned `exclude`), and a daily GitHub Actions job (`source-drift.yml`, `check_source_drift.py`) compares them with the real source and opens/closes a `source-drift` issue for posts missing 3+ days after publication or a stalled routine; rule documented in Maintenance Rules, in all four languages
- News: added 4 AWS Physical AI blog posts missing since 2026-09-19 (Physical AI Toolchain 10-07, 3D Gaussian Splatting use cases 10-06, Isaac Lab on AWS 10-02, NVIDIA Cosmos 3 on AWS 09-28) — read against the originals with links checked (HTTP 200), each with scope notes (vendor claims vs. measurements, Isaac Lab on AWS available via account team), new term footnotes 3DGS/WFM/WAM; the daily scan runbook now also adds missing blog posts to News marked `[4]` · ⏳ awaiting source check, in all four languages
- News: 2026-10-16 daily scan found one more gap — "Edge Impulse and AWS" (07-17, between the existing Config 07-15 and OpenUSD 07-31 entries) — added marked `[4]` · ⏳ awaiting source check, with a scope note on the unclear public-repo-vs-account-team code path; link to aws.amazon.com not curl-verified this run (egress blocked for that host), in all four languages
- Add News and Workshops & Resources to the existing navigation, in all four languages: six recent AWS Physical AI articles with publication dates and scope notes, plus eight workshops/guides/samples with prerequisites and source-access notes (checked 2026-09-19).
- Add a "Settings · MCP Connection" page and a single-file stdio MCP server (docs/mcp/pai-playbook-mcp.mjs) so Claude Code, Codex, Kiro CLI/Crew, and Amazon Quick can read Playbook pages, Radar, and evidence records via four tools; client tabs follow the TTOBAK connection-guide structure, HTTP is marked as not configured, in all four languages

- Add customer/staff entry paths, a business-fit/ROI worksheet and budget CSV, three pinned sample walkthroughs, and a four-layer operations/recovery guide. Record source-reviewed scope separately from AWS/robot execution.

- Register AWS Physical AI Recipes (hi-space, Korean, MIT — the code behind the Physical AI E2E workshop: Isaac Lab→GR00T fine-tuning→inference→monitoring E2E via CDK, HyperPod VLA/RL distributed-training infrastructure, a GR00T-N1.6-3B SageMaker fine-tuning pipeline, NVIDIA OSMO on EKS) as a related asset on pillars 2 and 3, with a new OSMO glossary footnote, in all four languages
- Register the robot foundation model paper-review section of the Physical AI on AWS GitBook (Korean; reasoning VLM Cosmos-Reason 1 and VLA papers RT-2, OpenVLA, Gemini Robotics, GR00T N1, π0.6) as a pillar-2 open-VLA-model related asset, in all four languages
- Add training-operation/checkpoint and RFT research guidance, a simulation total-cost framework, installation-specific safety references, and the MHS/Strands Robots research-preview discussion, in four languages.

### Changed

- Start, Total cost and ROI: the formula lines are now a Metric / How to calculate / How to read it table, adding the missing period-benefit definition (monthly benefit × months) the calculator already uses, in all four languages
- Start, Total cost and ROI: replaced the budget CSV template with an in-page calculator (low/base/high unit costs, monthly benefit, period) that computes initial investment, period operating cost, net benefit, payback and period ROI — plus a conservative high-cost × low-benefit mix — keeps blanks as ‘quote pending’ instead of zero, and downloads inputs and results as CSV; `assets/pilot-budget.csv` removed, in all four languages

- Settings · MCP Connection, Kiro Crew card: `command` now uses node's absolute path (`/opt/homebrew/bin/node`, with `command -v node` to find yours) because Crew's MCP runtime does not inherit the shell PATH and a bare `node` fails to start — found in the owner's real-device registration on 2026-11-04, in all four languages
- Settings · MCP Connection, Claude Code and Codex cards: each step now says where to run it — ① download in a 🖥️ terminal, ② register (prefixed with `!`) and ③ verify in the 💬 Claude Code / Codex chat, restarting the session between ② and ③ so the new server loads; the Kiro CLI card labels ① download and ② settings as 🖥️ terminal, in all four languages

- Owner review of the two pages flagged high-volatility · ⏳ review needed (Simulation pillar, Radar), checked against primary sources on 2026-11-04: Isaac Sim latest GA is now 6.2.0 (6.0 GA 2026-06, 7.0 is Alpha) and Isaac Lab 3.0.0 is GA with Newton as the default backend — GPU requirements now split between the Isaac Sim/RTX path (RT Cores, no A100/H100) and the Newton-only Isaac Lab path (CUDA 7.5+, no AWS measurement yet); Isaac Sim AMI 2026.3.0; Cosmos 3 corrected from "not hosted on AWS" to SageMaker JumpStart (2026-08-27); Newton and Isaac Sim 6.x promoted from Radar to P3; Radar rows updated (Genie 4, GR00T N2 still unreleased, LingBot/UnifoLM licenses, Tesla Optimus, Atlas, 1X NEO, Figure, AgentCore Payments/Registry GA but not in Seoul, Greengrass V1 end of support 2026-10-07, ros-mcp-server link) and all intake links re-checked (HTTP 200); FCC procurement-risk note added next to the Unitree mention, in all four languages

- Radar intake (2026-10-14 to 10-24): the daily scan runs could not curl-verify new item links (egress blocked); re-checked all 7 affected items (PRISM, LG×NVIDIA MOU, Physical AI Toolchain incl. the official AWS blog post, FIBER, SimVLA, Agentic Robots survey, EgoVerse) from a networked environment on 2026-10-24 — all HTTP 200 with matching page titles; replaced the ⚠️ unverified notes with dated link-check notes. Link liveness only — no source-content comparison, grades stay [4]; EgoVerse's secondary funding coverage remains unlinked/unverified, in all four languages
- π0 on HyperPod EKS code link (Workshops · News): the article's code link (`3.test_cases/pytorch/pi0-lerobot`) returns 404 because the code was never merged — the entry now explains the cause and links the unmerged PR #1174 (checked 2026-10-14).
- Top navigation: regrouped the 19 flat header tabs into 6 group tabs (Home · Get Started · Technical Pillars · Executives · News & Resources · Reference) — pages within a group now appear in the left sidebar, tabs stay visible on scroll, and the home page list follows the same grouping, in all four languages
- Radar 2026-09-26 intake: re-verified all 10 items on 2026-09-27 with egress available — 20/20 links live (HTTP 200), primary sources compared; corrected the RLDX-1 benchmark margin (+11.1 pts, Table 1(b)) and sourcing (AWS Physical AI blog, GitHub CC BY 4.0), replaced the KIMM link with the 09-07 official V0.7 news and the OpenAI link with the episode page (quote marked secondary), reflected Skild's self-reported benchmarks and ARR post, sourced the Figure Index figures separately, removed the unsupported NEURA IFA live-demo claim; added per-item AWS-angle and Korea-touchpoint tags and 'self-reported, do not quote to customers' markers; fixed header/footer dates (checked 2026-09-27, updated 2026-09), in all four languages

- Correct OpenVLA code/weight licensing, AgentCore data-processing-region assumptions, FleetWise new-customer availability, action-chunking/control-rate claims, and unsupported training-cost/success promises. Replace the 2-of-4 promotion rule with mandatory source/scope/ownership requirements and add a claim registry, four-language rendering validation, and CI/tests.

- Retain data-pyramid/DreamGen, ETH parallel-RL, reality-capture, and Certis references; revise model sizing, deployment boundaries, and sample maturity with explicit evidence scope.
- Expand the pillar-1 "LeRobot teleop collection on Greengrass" related-asset entry with repo details (Greengrass v2 component, SO-ARM101 + dual cameras → LeRobot v3 → S3 auto-upload, MQTT web-console control, KVS live/replay, validated on Jetson AGX Thor) and the README's not-for-production caveat (MIT-0), in all four languages
- Refresh the `updated` metadata to 2026-08 on 9 pages that received substantive August changes (index, exec-guide, maintenance, radar, pillars 1–5), in all four languages


## [1.6.0] - 2026-08-02

### Added

- Register 3 more verified aws-samples Physical AI assets from a full org survey: robotic-cellsim-tools (URDF→Isaac Sim scene primitives, pillar 3), ROS2 OTA firmware updates (Greengrass V2 + IoT Jobs fleet OTA, pillar 4), and the Smart Machines hybrid Physical AI demo (agentic equipment monitoring, pillar 5), each with maturity caveats, in all four languages
- Register VLA Hub (aws-samples, real-time VLA inference hub — six OSS VLAs as per-model gRPC endpoints via CDK/ECS, with a Jetson edge track) as a pillar-4 related asset with maturity caveats, in all four languages
- Register the AgentCore retail agent workshop "Build! Deploy! Observe!" (Korean; three-phase hands-on covering all seven AgentCore services) as a pillar-5 related asset, with a link-persistence caveat on the event guide site, in all four languages
- Introduce glossary footnotes across the five pillar pages — 45 term definitions with oEmbed-verified official video links, identical labels in all four languages
- Add an Executive Brief page (5-question flow with a now/soon/not-yet judgment matrix) and an SA-facing executive conversation guide (pitches, top-10 Q&A, objection handling, industry angles, forbidden claims), in all four languages
- Add iPhone/iPad home-screen PWA support: web app manifest (standalone, deep-orange theme), 4 robot-design app icons, apple-touch meta tags, and a new favicon
- Add a floating font-size control (A−/A+, body text 85–130% in 5% steps, persisted via localStorage) and a light/dark toggle on the intro landing pages
- Attach 37 curl-verified official source shortcuts to every Radar item (papers→arXiv, products→official pages, deprecations→EOL docs) and make the convention part of the scan runbook
- Add an X (@paiplaybook) social link to the footer
- Add bug-report and feature-request issue forms, plus a CLAUDE.md rule that findings discovered during work are recorded as GitHub issues
- Deepen the AWS anchor sections of pillars 1–5 with service-role tables and HyperPod/AgentCore architecture diagrams
- Routinize the quarterly aws-samples org survey (1st of Jan/Apr/Jul/Oct 03:00 UTC, branch+PR gate — never direct to main) with a standard runbook
- Expand the CHANGELOG itself to four languages (Chinese and Japanese sections with full version history)

### Changed

- Point the pillar-3 pai-sim-isaaclab hands-on link to its new aws-samples home (sample-issac-lab-on-aws) — same project, donated upstream; verified public before the swap
- Replace the sim-to-real footnote video with NVIDIA's official sim-to-real showcase; unify footnote translations across pages, normalize definition dashes, and institutionalize the footnote convention (maintenance page · translation glossary · mkdocs comment)
- Switch the Radar auto-scan from weekly to daily (02:00 UTC; intake table now re-evaluate-and-append with a ~10-row cap, no commit on zero new items) and the staleness-badge redeploy from weekly to daily (00:00 UTC)

### Fixed

- Harden the CI scripts after a kiro-cli code review (9 findings): surface conflicting header/footer updated dates as errors, isolate unreadable files instead of crashing, recurse into subdirectories, friendlier --hash errors, distinguish missing-frontmatter from missing-key (tests 9→14)

### Removed

- Remove the inactive custom-domain remnant docs/CNAME (pai.zerojin.art) — no DNS record and no Pages setting existed

## [1.5.0] - 2026-07-24

### Added

- Add a footer link (history icon) to the GitHub changelog on every page in all four languages
- Register 8 verified AWS official Physical AI repos (7 aws-samples + 1 awslabs) as related assets across pillars, each with maturity caveats, in all four languages: AWS Physical AI Toolchain (OSMO on EKS) and Self-improving Physical AI and Agentic AI Robot (pillar 5), Physical AI Scaffolding Kit (pillars 2-3), Embodied AI Platform (pillar 2), VLA Simulator — 1-click benchmarking of 7 VLA models on EC2 (pillar 3), Android PAI data collector app and VAMS visual asset management (pillar 1)

### Changed

- Update the Radar RLDX-1 entry: replace "no AWS connection found" with a simulation-benchmarking-scoped connection (the aws-samples VLA Simulator runs RLDX-1 on EC2 within its non-commercial license; no commercial positioning)
- Record the 2026-07-20 weekly scan intake in the Radar (8 items) and its primary-source verification results (0 promoted, 6 corrected), in all four languages
- Expand the weekly scan runbook scope: add physical AI data (robot data collection and datasets) to the arXiv query, and The Robot Report and IEEE Spectrum Robotics to the news sources

## [1.4.0] - 2026-07-19

### Added

- Add a standalone intro landing page at `/intro/` (self-contained HTML) and expand it to four languages (`/intro/en|zh|ja/`) with hreflang alternates and language switchers in both the header nav and the footer
- Introduce a multi-verifier scheme for primary-source verification: an optional `verified by:` metadata field (the owner stays a single person), a "Verifiers (multiple allowed)" role in the promotion pipeline, and a verifier input on the promotion issue form — applied across all four languages
- Add a bilingual CHANGELOG with git tags (v1.0.0–v1.3.0), GitHub Releases, and a README release badge
- Add `docs/CNAME` groundwork for the `pai.zerojin.art` custom domain (domain not yet activated)

## [1.3.0] - 2026-07-19

### Added

- Register verified AWS official workshops: Bedrock AgentCore Getting Started, AgentCore Deep Dive (pillar 5), and IoT TwinMaker end-to-end (pillar 3)
- Place the Physical AI E2E workshop (Korean) in pillar 2 (GR00T VLA fine-tuning track) and pillar 3 (Isaac Lab RL track)
- Add execution assets: LeRobot teleop data collection on Greengrass sample (aws-samples), Omniverse digital twin hands-on (Korean), and an internal AWS-NVIDIA robotics reference architecture (marked internal-only)

### Fixed

- Disambiguate "국내" (domestic) in all translations to explicit Korean/韩国/韓国 (30 spots) — Chinese readers previously read it as "in China"; add a glossary rule to prevent regression
- Unify spelling 워크샵 → 워크숍 (standard orthography) and 실재 → 실제 after a full 4-language proofreading sweep (40 files, only these findings)

## [1.2.0] - 2026-07-18

### Added

- Add a "Guide" page explaining the full verification pipeline (candidate discovery → Radar → THE FILTER → promotion → monitoring), exposed via top tab navigation
- Expand the FAQ from Top 10 to Top 20 with a source column (items 11–20 from public-community research)
- Add the Radar "latest scan intake" section with a weekly automated scan (cloud routine, Mondays 02:00 UTC) and its runbook
- Add 18 Mermaid diagrams across pillars, decision trees, guide, and maintenance; replace all ASCII diagrams
- Add ~46 curated official links on first occurrences of bold product names (all pre-verified with curl)
- Register verified workshop assets: NVIDIA Isaac Lab on AWS, and the self-built pai-sim-isaaclab hands-on (promoted into the next-action line)
- Add footer social links (GitHub repo, LinkedIn, Bluesky), a bilingual README, and a CC-BY-4.0 LICENSE

### Changed

- Rename the home title to "Physical AI Playbook 안내"; rename the action label "SA 다음 액션" to "다음 액션" (118 spots); rename the promotion-pipeline heading (with all cross-page anchors updated)
- Update radar intake entries after primary-source verification (promote Apptronik Apollo 2, correct the Atlas misnomer, correct AgiBot/1X NEO claims)

### Fixed

- Fix a list-rendering bug where bullets collapsed into paragraphs: insert 160 missing blank lines before lists (5 pillars × 4 languages)

## [1.1.0] - 2026-07-18

### Added

- Publish the site in four languages: English, Chinese (Simplified), and Japanese translations of all pages, with Korean as the source of truth (mkdocs-static-i18n suffix structure, language switcher)
- Add ko_hash-based translation drift detection (`scripts/check_translation_sync.py`, warn-only CI step)
- Add the translation glossary (`i18n/glossary.md`) and the translate-sync skill (detect → glossary → translate changed files → strict-build gate)
- Extend the staleness badge to inject per-language badges into translated pages
- Add multilingual site links to the README

### Changed

- Remove `navigation.instant` (documented incompatibility with the i18n language switcher)

## [1.0.0] - 2026-07-11

### Added

- Initial release: 8 pages (home, pillars 1–5, decision trees, Radar, maintenance) generated from the master prompt with per-page adversarial fact-checking
- MkDocs Material site with GitHub Actions deploy to GitHub Pages (strict-build gate: broken links/anchors fail the deploy)
- Automated staleness badges based on per-page volatility (1/3/6-month review cadence), refreshed by a weekly cron redeploy
- Promotion issue form with the THE FILTER checklist built in
- Owner assignment for pillar pages

[Unreleased]: https://github.com/comeddy/pai-playbook/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/comeddy/pai-playbook/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/comeddy/pai-playbook/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/comeddy/pai-playbook/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/comeddy/pai-playbook/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/comeddy/pai-playbook/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/comeddy/pai-playbook/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/comeddy/pai-playbook/releases/tag/v1.0.0

---

<a id="korean"></a>

# 한국어

이 프로젝트의 주요 변경 사항을 이 파일에 기록합니다.
형식은 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)를 따르고, [Semantic Versioning](https://semver.org/spec/v2.0.0.html)을 준수합니다. 버전은 git 태그(v1.0.0+)로 관리합니다.

## [Unreleased]

### Added

- aws-samples 분기 조사(2027-01): 관련 자산 10건 등재 — P1 데이터 생성·수집 4건, P2 학습 2건, P5 에이전트 3건 + IoT Bridge for ROS 2(awslabs), 각 README 캐비앗 병기(4개 언어)
- 워크숍·자료: 커뮤니티 제작 Robot Atlas Physical AI 로봇 워크숍 추가(3개 트랙·19개 장 — MuJoCo + Bedrock 작업 계획, AgentCore Runtime·Private Fargate·CloudFront 배포, EKS Auto Mode GPU Spot의 Isaac Sim) — 라이브 데모 링크, 원문이 밝힌 범위(AI는 계획만, 정책 학습·실물 로봇 미포함), MuJoCo 용어 각주 신설, 2026-11-04 확인, P5 §1 관련 자산에도 연결(4개 언어)
- 새 소식에 re:Invent 2026 절 추가(4개 언어): 전체 이벤트 카탈로그 2,415개 세션(2026-11-02 확인)에서 키노트·패널, Physical AI 파이프라인, 시뮬레이션·디지털 트윈, 월드 모델 연구, 모델 학습·데이터, 현장 운영·엣지, AgentCore 세션 45개를 골라 PT 일시·반복 회차·형식·카탈로그 바로가기·볼 포인트를 정리하고, 초록은 사전 공지라는 확인 범위를 명시
- 갱신 경로 등록부와 소스 드리프트 감시: nav 모든 페이지가 `refresh.yml`에 갱신을 촉발하는 것과 주체(`routine`/`owner`/`event`)를 선언, 배포 게이트로 강제(`check_refresh_paths.py`); 외부 소스를 따르는 페이지는 소스를 선언(새 소식 ← AWS Physical AI 블로그 RSS, 사유 있는 `exclude`)하고 GitHub Actions 일간 작업(`source-drift.yml`, `check_source_drift.py`)이 실제 소스와 대조해 발행 3일 넘은 미반영 글·루틴 정지를 `source-drift` 이슈로 열고 해소 시 닫음; 유지보수 규칙에 명문화(4개 언어)
- 새 소식: 2026-09-19 이후 누락된 AWS Physical AI 블로그 글 4건 추가(Physical AI Toolchain 10-07, 3D Gaussian Splatting 활용 사례 10-06, Isaac Lab on AWS 10-02, NVIDIA Cosmos 3 on AWS 09-28) — 원문 대조·링크 200 확인, 항목별 확인 범위(벤더 표현과 실측 구분, Isaac Lab on AWS는 계정팀 제공) 명시, 용어 각주 3DGS/WFM/WAM 신설; 일간 스캔 런북에 블로그 미반영 글을 `[4]` · ⏳ 원문 대조 대기로 새 소식에 추가하는 단계 신설(4개 언어)
- 새 소식: 2026-10-16 일간 스캔에서 추가 누락분 1건 발견 — "Edge Impulse와 AWS"(07-17, 기존 Config 07-15와 OpenUSD 07-31 사이) — `[4]` · ⏳ 원문 대조 대기로 추가, 공개 저장소인지 계정팀 경로인지 불명확하다는 확인 범위 명시; aws.amazon.com 링크는 이번 실행 egress 차단으로 curl 미검증(4개 언어)
- 기존 메뉴에 새 소식·워크숍·자료를 4개 언어로 추가: 최근 AWS Physical AI 글 6건의 발행일·범위·필러 연결, 워크숍/가이드/샘플 8건의 준비 조건·접근 상태를 정리(2026-09-19 확인).
- "설정 · MCP 연결" 페이지와 단일 파일 stdio MCP 서버(docs/mcp/pai-playbook-mcp.mjs) 추가 — Claude Code·Codex·Kiro CLI/Crew·Amazon Quick에서 도구 4개로 Playbook 페이지·Radar·근거 기록을 조회, TTOBAK 연결 가이드 구조의 클라이언트 탭, HTTP는 미설정 표기, 4개 언어

- 고객·직원별 진입 경로, 업무 적합성·ROI 양식과 예산 CSV, 고정 커밋 실행 경로 3개, 네 계층 운영·복구 가이드를 추가. 원문 대조 범위와 AWS·실기 실행을 분리 기록.

- AWS Physical AI Recipes(hi-space, 한국어, MIT — Physical AI E2E 워크숍의 코드 저장소: Isaac Lab→GR00T 파인튜닝→추론→모니터링 E2E(CDK), HyperPod VLA/RL 분산 학습 인프라, GR00T-N1.6-3B SageMaker 파인튜닝 파이프라인, NVIDIA OSMO on EKS)를 pillar 2·3 관련 자산으로 등재 — OSMO 용어 각주 신설, 4개 언어 반영
- Physical AI on AWS GitBook의 로봇 파운데이션 모델 페이퍼 리뷰 섹션(한국어 — 추론 VLM Cosmos-Reason 1, VLA 논문 RT-2·OpenVLA·Gemini Robotics·GR00T N1·π0.6)을 pillar-2 오픈 VLA 모델 관련 자산으로 등재, 4개 언어 반영
- 학습 운영·체크포인트·RFT 연구 안내, 시뮬레이션 총비용 프레임, 설치별 안전 참조, MHS/Strands Robots 연구 프리뷰 논의를 4개 언어로 추가.

### Changed

- 시작 · 총비용과 ROI: 수식 나열을 지표 / 계산 방법 / 읽는 법 표로 바꾸고, 계산기가 이미 쓰던 기간 효과 정의(월 기대 효과 × 기간)를 추가, 4개 언어
- 시작 · 총비용과 ROI: 예산 CSV 양식을 페이지 내 계산기로 교체 — 낮음/기준/높음 단가·월 기대 효과·기간을 입력하면 초기 투자·기간 운영비·순편익·회수 기간·기간 ROI(높은 비용 × 낮은 효과 보수적 조합 포함)를 즉시 계산하고, 빈칸은 0이 아닌 ‘견적 대기’로 유지하며, 입력값과 결과를 CSV로 다운로드한다. `assets/pilot-budget.csv` 삭제, 4개 언어

- 설정 · MCP 연결의 Kiro Crew 카드: Crew의 MCP 실행 환경이 셸 PATH를 물려받지 않아 `node`만으로는 기동 실패 → `command`를 node 절대경로(`/opt/homebrew/bin/node`, `command -v node`로 확인)로 변경 — 2026-11-04 owner 실기기 등록에서 확인, 4개 언어
- 설정 · MCP 연결의 Claude Code·Codex 카드: 단계마다 실행 위치 표시 — ①다운로드는 🖥️ 터미널, ②등록(`!` 접두)·③연결 확인은 💬 Claude Code / Codex 대화창, ②와 ③ 사이에 세션 재시작, Kiro CLI 카드도 ①다운로드·②설정에 🖥️ 터미널 표시, 4개 언어

- volatility 높음 · ⏳ 검토 필요로 표시된 두 페이지(시뮬레이션 필러, Radar)의 owner 검토 — 2026-11-04 1차 출처 대조: Isaac Sim 최신 GA 6.2.0(6.0 GA 2026-06, 7.0은 Alpha), Isaac Lab 3.0.0 GA(Newton 기본 백엔드) — GPU 요건을 Isaac Sim/RTX 경로(RT Core 필수, A100/H100 불가)와 Isaac Lab Newton 전용 경로(CUDA 7.5+, AWS 실측 없음)로 분리, Isaac Sim AMI 2026.3.0, Cosmos 3 "AWS 미호스팅"을 SageMaker JumpStart 제공(2026-08-27)으로 정정, Newton·Isaac Sim 6.x를 Radar에서 P3로 승격, Radar 행 갱신(Genie 4, GR00T N2 미출시, LingBot/UnifoLM 라이선스, Tesla Optimus, Atlas, 1X NEO, Figure, AgentCore Payments/Registry GA·서울 미제공, Greengrass V1 지원 종료 2026-10-07, ros-mcp-server 링크) 및 유입 링크 전수 재확인(HTTP 200), Unitree 언급 옆에 FCC 조달 리스크 메모 추가, 4개 언어

- Radar 유입(2026-10-14~10-24): 일간 스캔 세션이 egress 차단으로 신규 항목 링크를 curl 검증하지 못한 7건(PRISM·LG×NVIDIA MOU·Physical AI Toolchain(AWS 공식 블로그 원문 포함)·FIBER·SimVLA·Agentic Robots 서베이·EgoVerse)을 2026-10-24 네트워크 가능한 환경에서 재확인 — 전부 HTTP 200·페이지 제목 일치, ⚠️ 미검증 문구를 확인일이 붙은 링크 확인 문구로 교체. 링크 생존만 확인했고 원문 내용 대조는 하지 않아 등급은 [4] 유지, EgoVerse의 펀딩 2차 매체는 링크 미부착·미검증 그대로, 4개 언어 반영
- π0 HyperPod EKS 코드 링크 (워크숍·새 소식): 블로그 본문의 코드 링크(`3.test_cases/pytorch/pi0-lerobot`)가 404인 원인이 미병합임을 확인 — 원인과 미병합 PR #1174 링크를 명시(2026-10-14 확인).
- 상단 메뉴: 헤더에 평면 나열되던 19개 탭을 6개 그룹 탭(홈·시작하기·기술 필러·경영진·소식 · 자료·참고)으로 재구성 — 그룹 내 페이지는 왼쪽 사이드바로, 스크롤 시 탭 고정, 홈 '페이지 목록'도 같은 그룹으로 정리(4개 언어)
- Radar 2026-09-26 유입분 10건을 2026-09-27 egress 가능 환경에서 재검증 — 링크 20/20 200, 1차 출처 원문 대조; RLDX-1 벤치 마진(+11.1p, 표 1(b))·출처(AWS Physical AI 블로그, GitHub CC BY 4.0) 정정, KIMM 링크를 09-07 공식 V0.7 뉴스로·OpenAI 링크를 에피소드 페이지로 교체(인용은 2차 표기), Skild 자체 벤치·ARR 포스트 반영, Figure Index 수치 출처 분리, 근거 없는 NEURA IFA 실기 전시 삭제; 항목별 AWS 각도·한국 접점 태그와 '자체 공표치, 고객 인용 금지' 표기 추가; 헤더·푸터 날짜 정정(대조일 2026-09-27, updated 2026-09), 4개 언어

- OpenVLA 코드/가중치 라이선스, AgentCore 데이터 처리 리전, FleetWise 신규 가입, action chunking 제어 주파수, 근거 없는 학습 비용·성공 약속을 정정. 4개 중 2개 승격을 필수 출처·범위·소유자 기준으로 바꾸고 주장 레지스트리·4개 언어 표시 검증·CI/테스트 추가.

- 데이터 피라미드·DreamGen·ETH 병렬 RL·Reality Capture·Certis 참조를 유지하고 모델 자원 산정·배포 경계·샘플 성숙도를 근거 범위와 함께 정리.
- pillar-1 "LeRobot 텔레옵 수집 on Greengrass" 관련 자산 항목을 리포 상세(Greengrass v2 컴포넌트, SO-ARM101+듀얼 카메라→LeRobot v3→S3 자동 업로드, 웹 콘솔 MQTT 제어, KVS 라이브·재생, Jetson AGX Thor 검증)와 README의 production 사용 금지 캐비앗(MIT-0)으로 보강, 4개 언어 반영
- 8월 실질 변경이 있었던 9개 페이지(index, exec-guide, maintenance, radar, pillar 1~5)의 `updated` 메타를 2026-08로 갱신, 4개 언어 반영


## [1.6.0] - 2026-08-02

### Added

- aws-samples 조직 전수 조사로 검증된 Physical AI 자산 3종 추가 등재: robotic-cellsim-tools(URDF→Isaac Sim 씬 프리미티브, pillar 3), ROS2 OTA 펌웨어 업데이트(Greengrass V2+IoT Jobs 플릿 OTA, pillar 4), Smart Machines 하이브리드 Physical AI 데모(에이전트 장비 모니터링, pillar 5) — 성숙도 캐비앗 병기, 4개 언어 반영
- VLA Hub(aws-samples, 실시간 VLA 추론 허브 — OSS VLA 6종을 모델별 gRPC 엔드포인트로 CDK/ECS 배포, Jetson 엣지 트랙 포함)를 pillar-4 관련 자산으로 등재, 성숙도 캐비앗 병기, 4개 언어 반영
- AgentCore 리테일 에이전트 워크숍 "Build! Deploy! Observe!"(한국어, AgentCore 7개 서비스 전부를 3단계 핸즈온으로 커버)를 pillar-5 관련 자산으로 등재 — 이벤트 가이드 사이트 링크 지속성 캐비앗 병기, 4개 언어 반영
- 필러 5종 페이지에 용어 각주 도입 — 용어 정의 45개, oEmbed 검증 공식 영상 링크, 4개 언어 동일 라벨
- 경영진 브리핑 페이지(5가지 질문 흐름 + 지금/곧/아직 판단 매트릭스)와 SA용 임원 대화 가이드(피치·Top 10 Q&A·반박 대응·산업 앵글·금지 표현) 추가, 4개 언어 반영
- iPhone/iPad 홈 화면 PWA 지원: 웹 앱 매니페스트(standalone·deep orange 테마), 로봇 디자인 앱 아이콘 4종, apple-touch 메타, 파비콘 교체
- 글자 크기 조절 플로팅 버튼(A−/A+, 본문 85~130% 5% 단계, localStorage 유지)과 intro 랜딩 라이트/다크 토글 추가
- Radar 전 항목에 1차 확인용 공식 출처 바로가기 37개 부착(논문→arXiv, 제품→공식 페이지, 폐기→EOL 문서 — 전수 curl 200 검증), 스캔 런북에 관례화
- 푸터에 X(@paiplaybook) 소셜 링크 추가
- 버그 제보·기능 개선 이슈 폼 2종 추가 + 작업 중 발견 사항을 GitHub 이슈로 기록하는 관례를 CLAUDE.md에 명문화
- pillar 1~5의 AWS 앵커 섹션 기술 깊이 보강 — 서비스 역할 표와 HyperPod·AgentCore 아키텍처 다이어그램
- aws-samples 조직 분기 전수 조사 루틴화(1·4·7·10월 1일 03:00 UTC, 브랜치+PR 게이트 — main 직푸시 금지) + 표준 런북
- CHANGELOG 자체를 4개 언어로 확장(중국어·일본어 섹션, 전 버전 이력 포함)

### Changed

- pillar-3 pai-sim-isaaclab 핸즈온 링크를 aws-samples 이관 주소(sample-issac-lab-on-aws)로 변경 — 동일 프로젝트의 업스트림 기증, 공개 전환 확인 후 교체
- sim-to-real 각주 영상을 NVIDIA 공식 sim-to-real 쇼케이스로 교체, 페이지 간 각주 번역 통일·정의 대시 정규화, 각주 관례 제도화(maintenance 페이지·번역 용어집·mkdocs 주석)
- Radar 자동 스캔을 주간→일간(매일 02:00 UTC — 유입 표는 재평가+추가 방식·~10행 상한·신규 0건 시 무커밋)으로, staleness 배지 재배포를 주간→일간(매일 00:00 UTC)으로 전환

### Fixed

- kiro-cli 코드 리뷰(9건) 반영으로 CI 스크립트 견고성 강화: 헤더/푸터 updated 불일치를 에러로 표면화, 손상 파일 격리, 하위 디렉터리 재귀 검사, --hash 친화적 에러, frontmatter 부재/키 누락 구분 (테스트 9→14)

### Removed

- 미활성 커스텀 도메인 잔재 docs/CNAME(pai.zerojin.art) 제거 — DNS 레코드·Pages 설정 모두 부재였음

## [1.5.0] - 2026-07-24

### Added

- 모든 페이지 푸터에 GitHub CHANGELOG 링크(history 아이콘) 추가, 4개 언어 공통 적용
- 검증된 AWS 공식 Physical AI 리포 8종(aws-samples 7 + awslabs 1)을 필러별 관련 자산으로 등재, 각각 성숙도 캐비앗 명시, 4개 언어 반영: AWS Physical AI Toolchain(OSMO on EKS)·Self-improving Physical AI·Agentic AI Robot(pillar 5), Physical AI Scaffolding Kit(pillar 2~3), Embodied AI Platform(pillar 2), VLA Simulator — 7개 VLA 모델 원클릭 EC2 벤치마킹(pillar 3), Android PAI 데이터 수집 앱·VAMS 시각 자산 관리(pillar 1)

### Changed

- Radar RLDX-1 항목 갱신: "AWS 연계 근거 없음" 표기를 시뮬레이션 벤치마킹 한정 연계로 교체(aws-samples VLA Simulator가 비상업 라이선스 허용 범위 내에서 RLDX-1을 EC2에서 구동, 상업 포지셔닝 불가)
- Radar에 2026-07-20 주간 스캔 유입(8건)과 1차 출처 검증 결과(승격 0건, 정정 6건) 기록, 4개 언어 반영
- 주간 스캔 런북 범위 확장: arXiv 쿼리에 physical AI data(로봇 데이터 수집·데이터셋) 추가, 뉴스 소스에 The Robot Report·IEEE Spectrum Robotics 추가

## [1.4.0] - 2026-07-19

### Added

- `/intro/` 독립 랜딩 페이지 추가(단일 HTML) 및 4개 언어 확장(`/intro/en|zh|ja/`) — hreflang 대체 링크와 header nav·footer 양쪽 언어 전환기 포함
- 1차 출처 검증자 다인 체계 도입: 선택 `검증:` 메타데이터 필드(owner는 1명 유지), 승격 파이프라인 "검증 담당(복수 가능)" 역할, 승격 이슈 폼 검증자 입력 필드 — 4개 언어 반영
- 이중 언어 CHANGELOG·git 태그(v1.0.0~v1.3.0)·GitHub Releases·README 릴리스 뱃지 추가
- `pai.zerojin.art` 커스텀 도메인용 `docs/CNAME` 기반 작업 추가(도메인 미활성)

## [1.3.0] - 2026-07-19

### Added

- 검증된 AWS 공식 워크숍 등재: Bedrock AgentCore 시작·Deep Dive(pillar 5), IoT TwinMaker E2E(pillar 3)
- Physical AI E2E 워크숍(한국어)을 pillar 2(GR00T VLA 파인튜닝 트랙)와 pillar 3(Isaac Lab RL 트랙)에 배치
- 실행 자산 추가: LeRobot 텔레옵 수집 on Greengrass 샘플(aws-samples), Omniverse 디지털 트윈 핸즈온(한국어), 사내 AWS·NVIDIA 로보틱스 참조 아키텍처(사내 전용 표기)

### Fixed

- 번역본의 "국내" 모호함을 Korean/韩国/韓国으로 명시(30곳) — 중국어 독자에게 중국으로 읽히던 문제, 용어집 규칙으로 재발 방지
- 4개 언어 전수 교정(40개 파일) 결과 반영: 워크샵 → 워크숍 표기 통일, 실재 → 실제 수정

## [1.2.0] - 2026-07-18

### Added

- 검증 파이프라인 전과정(후보 발견 → Radar → THE FILTER → 승격 → 감시)을 설명하는 "가이드" 페이지 신설, 상단 탭 내비게이션으로 노출
- FAQ를 Top 10에서 Top 20으로 확장하고 출처 열 추가(11~20번은 공개 커뮤니티 조사 기반)
- Radar "최신 스캔 유입" 섹션 + 주간 자동 스캔(클라우드 루틴, 매주 월 02:00 UTC) + 런북 추가
- 필러·의사결정 트리·가이드·유지보수에 Mermaid 다이어그램 18개 추가, ASCII 다이어그램 전량 대체
- 굵은 제품명 첫 등장에 선별 공식 링크 약 46곳 추가(전수 curl 사전 검증)
- 검증된 워크숍 자산 등재: NVIDIA Isaac Lab on AWS, 자체 개발 pai-sim-isaaclab 핸즈온(다음 액션으로 승격)
- 푸터 소셜 링크(GitHub 저장소·LinkedIn·Bluesky), 이중 언어 README, CC-BY-4.0 LICENSE 추가

### Changed

- 홈 제목을 "Physical AI Playbook 안내"로 변경, 액션 라벨 "SA 다음 액션"을 "다음 액션"으로 변경(118곳), 승격 파이프라인 제목 변경(교차 페이지 앵커 일괄 갱신)
- 1차 출처 검증 결과를 Radar 유입 항목에 반영(Apptronik Apollo 2 승격, Atlas 오칭 정정, AgiBot·1X NEO 주장 정정)

### Fixed

- 불릿이 문단으로 뭉개지던 목록 렌더링 버그 수정: 목록 앞 빈 줄 160곳 삽입(필러 5개 × 4개 언어)

## [1.1.0] - 2026-07-18

### Added

- 사이트 4개 언어 발행: 전 페이지의 영어·중국어(간체)·일본어 번역, 한국어를 원본으로 유지(mkdocs-static-i18n suffix 구조, 언어 전환기)
- ko_hash 기반 번역 표류 감지 추가(`scripts/check_translation_sync.py`, 경고 전용 CI 스텝)
- 번역 용어집(`i18n/glossary.md`)과 translate-sync 스킬 추가(탐지 → 용어집 → 변경분 번역 → strict 빌드 게이트)
- staleness 배지를 번역 페이지에도 언어별로 주입하도록 확장
- README에 다국어 사이트 링크 추가

### Changed

- `navigation.instant` 제거(i18n 언어 전환기와의 문서화된 비호환)

## [1.0.0] - 2026-07-11

### Added

- 최초 릴리스: 마스터 프롬프트로 생성한 8페이지(홈·필러 1~5·의사결정 트리·Radar·유지보수), 페이지별 적대적 사실 검증 수행
- MkDocs Material 사이트 + GitHub Actions의 GitHub Pages 배포(strict 빌드 게이트: 깨진 링크·앵커는 배포 실패)
- 페이지별 변동성 기반 staleness 배지 자동화(1/3/6개월 검토 주기), 주간 cron 재배포로 갱신
- THE FILTER 체크리스트를 내장한 승격 이슈 폼 추가
- 필러 페이지 owner 지정

[Unreleased]: https://github.com/comeddy/pai-playbook/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/comeddy/pai-playbook/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/comeddy/pai-playbook/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/comeddy/pai-playbook/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/comeddy/pai-playbook/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/comeddy/pai-playbook/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/comeddy/pai-playbook/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/comeddy/pai-playbook/releases/tag/v1.0.0

---

<a id="chinese"></a>

# 中文

本项目的所有重要变更均记录在此文件中。
格式遵循 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)，并遵守 [Semantic Versioning](https://semver.org/spec/v2.0.0.html)。版本以 git 标签管理（v1.0.0+）。

## [Unreleased]

### Added

- aws-samples 季度调查（2027-01）：新增 10 项相关资产——P1 数据生成与采集 4 项、P2 训练 2 项、P5 智能体 3 项及 IoT Bridge for ROS 2（awslabs），均附 README 注意事项（四种语言）
- 工作坊与资料：新增社区制作的 Robot Atlas Physical AI 机器人工作坊（3 条路线·19 章——MuJoCo + Bedrock 任务规划、AgentCore Runtime·Private Fargate·CloudFront 部署、EKS Auto Mode GPU Spot 上的 Isaac Sim），附在线演示链接、原文说明的范围（AI 仅做规划，不含策略训练与实体机器人）、新增 MuJoCo 术语脚注，2026-11-04 确认，并在 P5 §1 相关资产中链接（四种语言）
- 在新消息中新增 re:Invent 2026 一节（四种语言）：从完整活动目录 2,415 个场次（2026-11-02 确认）中挑选主题演讲与座谈、Physical AI 管线、仿真与数字孪生、世界模型研究、模型训练与数据、现场运营与边缘、AgentCore 共 45 个场次，列出 PT 时间、重复场、形式、目录直达链接与关注点，并注明摘要仅为预告
- 更新路径登记表与来源漂移监视：nav 所有页面在 `refresh.yml` 中声明触发更新的因素与执行者（`routine`/`owner`/`event`），作为部署门禁强制执行（`check_refresh_paths.py`）；跟随外部来源的页面声明来源（新消息 ← AWS Physical AI 博客 RSS，附理由的 `exclude`），GitHub Actions 每日任务（`source-drift.yml`、`check_source_drift.py`）与实际来源比对，对发布 3 天以上仍未收录的文章或停止的例程开启 `source-drift` 议题并在解决后关闭；写入维护规则（四种语言）
- 新消息：补充 2026-09-19 以来遗漏的 4 篇 AWS Physical AI 博客文章（Physical AI Toolchain 10-07、3D Gaussian Splatting 应用案例 10-06、Isaac Lab on AWS 10-02、NVIDIA Cosmos 3 on AWS 09-28）——已核对原文、链接 200，逐条注明阅读范围（区分厂商表述与实测，Isaac Lab on AWS 通过客户团队提供），新增术语脚注 3DGS/WFM/WAM；每日扫描运行手册新增将博客遗漏文章以 `[4]` · ⏳ 待原文核对 标记加入新消息的步骤（四种语言）
- 新消息：2026-10-16 日常扫描又发现一篇遗漏文章——"Edge Impulse 与 AWS"（07-17，位于现有 Config 07-15 与 OpenUSD 07-31 之间）——以 `[4]` · ⏳ 待原文核对 标记添加，并注明阅读范围中公开仓库还是客户团队路径尚不明确；aws.amazon.com 链接本次因出网受限未做 curl 验证（四种语言）
- 在现有菜单添加四语言“新消息”“工作坊与资料”：六篇近期 AWS Physical AI 文章的发布日期、范围及支柱链接，八项工作坊/指南/样本的准备条件和访问说明（2026-09-19 确认）。
- 新增"设置 · MCP 连接"页面与单文件 stdio MCP 服务器（docs/mcp/pai-playbook-mcp.mjs），Claude Code、Codex、Kiro CLI/Crew、Amazon Quick 可通过 4 个工具读取 Playbook 页面、Radar 与证据记录；客户端标签沿用 TTOBAK 连接指南结构，HTTP 标记为未配置，四种语言

- 新增客户/员工入口、业务适配/ROI 表和预算 CSV、三个固定提交执行路径及四层运营恢复指南。区分原文对照与 AWS/实机执行。

- 将 AWS Physical AI Recipes（hi-space，韩语，MIT — Physical AI E2E 研讨会的代码仓库: Isaac Lab→GR00T 微调→推理→监控 E2E（CDK）、HyperPod VLA/RL 分布式训练基础设施、GR00T-N1.6-3B SageMaker 微调管道、NVIDIA OSMO on EKS）登记为 pillar 2·3 相关资产 — 新增 OSMO 术语脚注，四种语言同步
- 将 Physical AI on AWS GitBook 的机器人基础模型论文评读部分（韩语 — 推理 VLM Cosmos-Reason 1，VLA 论文 RT-2、OpenVLA、Gemini Robotics、GR00T N1、π0.6）登记为 pillar-2 开放 VLA 模型相关资产，四种语言同步
- 新增训练运营/checkpoint、RFT 研究指导、仿真总成本框架、按安装类型的安全参考及 MHS/Strands Robots 研究预览，四语言同步。

### Changed

- 开始 · 总成本与 ROI：将公式列表改为“指标 / 计算方法 / 如何解读”表格，并补充计算器已使用的期间收益定义（月预期收益 × 期间），四种语言
- 开始 · 总成本与 ROI：以页面内计算器替换预算 CSV 模板 — 输入低/基准/高单价、月预期收益与期间后即时计算初始投资、期间运营费用、净收益、回收期与期间 ROI（含高费用 × 低收益的保守组合），空白保持为“待报价”而非零，并可将输入值与结果下载为 CSV；删除 `assets/pilot-budget.csv`，四种语言

- 设置 · MCP 连接的 Kiro Crew 卡片: Crew 的 MCP 运行环境不继承 shell PATH，只写 `node` 会启动失败 → `command` 改为 node 绝对路径（`/opt/homebrew/bin/node`，用 `command -v node` 确认）—— 2026-11-04 owner 实机注册中确认，4 种语言
- 设置 · MCP 连接的 Claude Code·Codex 卡片: 各步骤标注执行位置 —— ①下载在 🖥️ 终端，②注册（加 `!` 前缀）·③确认连接在 💬 Claude Code / Codex 对话框，②与③之间重启会话；Kiro CLI 卡片的①下载·②设置也标注 🖥️ 终端，4 种语言

- 对标记为 volatility 高 · ⏳ 需要复核 的两个页面（仿真支柱、Radar）进行 owner 复核 —— 2026-11-04 对照一手来源: Isaac Sim 最新 GA 为 6.2.0（6.0 于 2026-06 GA，7.0 为 Alpha），Isaac Lab 3.0.0 GA（Newton 为默认后端）—— GPU 要求拆分为 Isaac Sim/RTX 路径（必须 RT Core，不支持 A100/H100）与 Isaac Lab 仅 Newton 路径（CUDA 7.5+，尚无 AWS 实测）；Isaac Sim AMI 2026.3.0；Cosmos 3 由“AWS 未托管”更正为 SageMaker JumpStart 提供（2026-08-27）；Newton·Isaac Sim 6.x 从 Radar 升格至 P3；更新 Radar 各行（Genie 4、GR00T N2 尚未发布、LingBot/UnifoLM 许可、Tesla Optimus、Atlas、1X NEO、Figure、AgentCore Payments/Registry GA 但首尔未提供、Greengrass V1 于 2026-10-07 终止支持、ros-mcp-server 链接）并全面复查流入链接（HTTP 200）；在 Unitree 提及处补充 FCC 采购风险备注，4 种语言

- Radar 流入（2026-10-14〜10-24）：每日扫描会话因 egress 封锁无法对新项目链接做 curl 验证的 7 项（PRISM、LG×NVIDIA MOU、Physical AI Toolchain（含 AWS 官方博客原文）、FIBER、SimVLA、Agentic Robots 综述、EgoVerse）于 2026-10-24 在可联网环境中复查 —— 全部 HTTP 200 且页面标题一致，将 ⚠️ 未验证说明替换为带确认日期的链接确认说明。仅确认链接可用，未做原文内容核对，等级保持 [4]；EgoVerse 的融资二手报道仍未附链接、未验证，四种语言同步
- **π0 HyperPod EKS 代码链接**（工作坊·新动态）：确认正文代码链接（`3.test_cases/pytorch/pi0-lerobot`）404 的原因是代码未合并——注明原因并链接未合并 PR #1174（2026-10-14 确认）。
- 顶部导航：将页眉中平铺的 19 个标签页重组为 6 个分组标签（首页·快速开始·技术支柱·高管·新闻与资料·参考）——组内页面显示在左侧边栏，滚动时标签保持可见，首页页面列表采用相同分组（四种语言）
- Radar 2026-09-26 流入的 10 项于 2026-09-27 在可出网环境重新验证 —— 链接 20/20 存活（HTTP 200）、对照一手来源；更正 RLDX-1 基准差距（+11.1 分，表 1(b)）与出处（AWS Physical AI 博客、GitHub CC BY 4.0），KIMM 链接更换为 09-07 官方 V0.7 新闻、OpenAI 链接更换为节目页（引语标为二手），反映 Skild 自报基准与 ARR 文章，Figure Index 数字单独注明出处，删除无依据的 NEURA IFA 实机展示说法；为各项添加 AWS 角度·韩国触点标签及"自行公布数据，禁止向客户引用"标记；修正页眉/页脚日期（核对日 2026-09-27，updated 2026-09），四种语言

- 修正 OpenVLA 代码/权重许可证、AgentCore 数据处理区域、FleetWise 新客户限制、action chunking 控制频率及无依据的费用成功承诺。以必需来源/范围/owner 条件替代四项取二，新增主张记录、四语言显示检查及 CI/测试。

- 保留数据金字塔、DreamGen、ETH 并行 RL、Reality Capture、Certis 参考，按证据范围修订模型资源、部署边界和样本成熟度。
- 以仓库详情（Greengrass v2 组件、SO-ARM101+双摄像头→LeRobot v3→S3 自动上传、Web 控制台 MQTT 控制、KVS 直播·回放、已在 Jetson AGX Thor 上验证）及 README 的禁止生产使用注意事项（MIT-0）充实 pillar-1 "LeRobot 遥操作采集 on Greengrass" 相关资产条目，四种语言同步
- 将 8 月发生实质变更的 9 个页面（index、exec-guide、maintenance、radar、pillar 1~5）的 `updated` 元数据刷新为 2026-08，四种语言同步


## [1.6.0] - 2026-08-02

### Added

- 通过对 aws-samples 组织的全面调查，追加登载 3 项经验证的 Physical AI 资产：robotic-cellsim-tools（URDF→Isaac Sim 场景原语，pillar 3）、ROS2 OTA 固件更新（Greengrass V2+IoT Jobs 机群 OTA，pillar 4）、Smart Machines 混合 Physical AI 演示（智能体设备监控，pillar 5）—— 均标注成熟度注意事项，覆盖 4 种语言
- 将 VLA Hub（aws-samples，实时 VLA 推理中心 — 用 CDK/ECS 把 6 个 OSS VLA 部署为按模型的 gRPC 端点，含 Jetson 边缘轨道）登记为 pillar-4 相关资产，标注成熟度注意事项，四种语言同步
- 将 AgentCore 零售智能体研讨会 "Build! Deploy! Observe!"（韩语，三阶段动手实验覆盖 AgentCore 全部 7 个服务）登记为 pillar-5 相关资产 — 标注活动指南站点链接持久性注意事项，四种语言同步
- 在五个支柱页面引入术语脚注 — 45 条术语定义，附经 oEmbed 验证的官方视频链接，四种语言标签一致
- 新增高管简报页面（5 问题流程 + 现在/即将/尚未 判断矩阵）与面向 SA 的高管对话指南（电梯演讲·Top 10 问答·异议应对·行业切入点·禁用表述），覆盖 4 种语言
- 新增 iPhone/iPad 主屏幕 PWA 支持：Web 应用清单（standalone·深橙主题）、4 款机器人设计应用图标、apple-touch 元标签及新网站图标
- 新增浮动字号控制（A−/A+，正文 85~130% 按 5% 步进，localStorage 保持）及 intro 落地页明暗模式切换
- 为 Radar 全部条目附加 37 个经 curl 200 全量验证的官方出处快捷链接（论文→arXiv、产品→官方页面、废弃→EOL 文档），并写入扫描运行手册成为惯例
- 页脚新增 X（@paiplaybook）社交链接
- 新增缺陷报告·功能改进两种 issue 表单，并在 CLAUDE.md 明文化“工作中发现的事项记录为 GitHub issue”的惯例
- 加深 pillar 1~5 的 AWS 锚点章节技术深度 —— 服务职责表与 HyperPod·AgentCore 架构图
- 将 aws-samples 组织季度全面调查例行化（1·4·7·10 月 1 日 03:00 UTC，分支+PR 关卡 —— 禁止直推 main）并配标准运行手册
- CHANGELOG 本身扩展为 4 种语言（新增中文·日文章节，含全部版本历史）

### Changed

- 将 pillar-3 的 pai-sim-isaaclab 实操链接指向其 aws-samples 新地址（sample-issac-lab-on-aws）— 同一项目捐赠至上游，确认公开后替换
- 将 sim-to-real 脚注视频更换为 NVIDIA 官方 sim-to-real 展示；统一跨页脚注翻译并规范定义破折号，将脚注惯例制度化（maintenance 页面·翻译术语表·mkdocs 注释）
- Radar 自动扫描由每周改为每日（02:00 UTC —— 流入表改为重估+追加方式·约 10 行上限·无新增则不提交），staleness 徽章重新部署也由每周改为每日（00:00 UTC）

### Fixed

- 依据 kiro-cli 代码评审（9 项）加固 CI 脚本：将页眉/页脚 updated 不一致显式报错、隔离损坏文件、递归检查子目录、--hash 友好报错、区分缺 frontmatter 与缺键（测试 9→14）

### Removed

- 移除未启用的自定义域名残留 docs/CNAME（pai.zerojin.art）—— DNS 记录与 Pages 设置均不存在

## [1.5.0] - 2026-07-24

### Added

- 在所有页面页脚添加指向 GitHub CHANGELOG 的链接（history 图标），四种语言统一应用
- 将 8 个经验证的 AWS 官方 Physical AI 仓库（aws-samples 7 个 + awslabs 1 个）登记为各支柱的相关资产，逐一标注成熟度注意事项，四种语言同步：AWS Physical AI Toolchain（OSMO on EKS）·Self-improving Physical AI·Agentic AI Robot（pillar 5），Physical AI Scaffolding Kit（pillar 2~3），Embodied AI Platform（pillar 2），VLA Simulator —— 在 EC2 上一键基准测试 7 个 VLA 模型（pillar 3），Android PAI 数据采集应用·VAMS 视觉资产管理（pillar 1）

### Changed

- 更新 Radar 中 RLDX-1 条目：将"未发现 AWS 关联"改为仅限仿真基准测试的关联（aws-samples VLA Simulator 在非商业许可允许范围内于 EC2 上运行 RLDX-1，不可用于商业定位）
- 在 Radar 中记录 2026-07-20 周扫描流入（8 条）及其一手来源验证结果（晋升 0 条、更正 6 条），四种语言同步
- 扩展周扫描 runbook 范围：在 arXiv 查询中加入 physical AI data（机器人数据采集·数据集），新闻来源加入 The Robot Report·IEEE Spectrum Robotics

## [1.4.0] - 2026-07-19

### Added

- 新增 `/intro/` 独立着陆页（单文件 HTML）并扩展为四种语言（`/intro/en|zh|ja/`）—— 含 hreflang 替代链接及 header nav·footer 双处语言切换器
- 引入一手来源多人验证机制：可选的 `验证:` 元数据字段（owner 保持 1 人）、晋升管道中的"验证负责人（可多人）"角色、晋升议题表单的验证者输入项 —— 四种语言同步
- 新增双语 CHANGELOG·git 标签（v1.0.0~v1.3.0）·GitHub Releases·README 发布徽章
- 为自定义域名 `pai.zerojin.art` 添加 `docs/CNAME` 基础工作（域名尚未启用）

## [1.3.0] - 2026-07-19

### Added

- 登记经验证的 AWS 官方研讨会：Bedrock AgentCore 入门·Deep Dive（pillar 5）、IoT TwinMaker 端到端（pillar 3）
- 将 Physical AI E2E 研讨会（韩语）配置到 pillar 2（GR00T VLA 微调赛道）与 pillar 3（Isaac Lab RL 赛道）
- 新增执行资产：LeRobot 遥操作采集 on Greengrass 示例（aws-samples）、Omniverse 数字孪生实操（韩语）、内部 AWS·NVIDIA 机器人参考架构（标注仅限内部）

### Fixed

- 消除译文中"国内"的歧义，明确改为 Korean/韩国/韓国（30 处）—— 此前中文读者会误读为中国，并新增术语表规则防止回归
- 反映四种语言全量校对（40 个文件）结果：统一 워크샵 → 워크숍 的拼写，修正 실재 → 실제

## [1.2.0] - 2026-07-18

### Added

- 新设讲解完整验证管道（候选发现 → Radar → THE FILTER → 晋升 → 监控）的"指南"页面，通过顶部标签导航露出
- 将 FAQ 从 Top 10 扩展为 Top 20 并增加来源列（第 11~20 条基于公开社区调研）
- 新增 Radar"最新扫描流入"栏目 + 周自动扫描（云例程，每周一 02:00 UTC）+ runbook
- 在支柱·决策树·指南·维护页新增 18 个 Mermaid 图，全面替换 ASCII 图
- 在加粗产品名首次出现处添加约 46 个精选官方链接（全部经 curl 预先验证）
- 登记经验证的研讨会资产：NVIDIA Isaac Lab on AWS、自研 pai-sim-isaaclab 实操（晋升为后续行动）
- 新增页脚社交链接（GitHub 仓库·LinkedIn·Bluesky）、双语 README、CC-BY-4.0 LICENSE

### Changed

- 首页标题改为"Physical AI Playbook 안내"，行动标签"SA 다음 액션"改为"다음 액션"（118 处），晋升管道标题变更（跨页锚点一并更新）
- 将一手来源验证结果反映到 Radar 流入条目（晋升 Apptronik Apollo 2、更正 Atlas 误称、更正 AgiBot·1X NEO 的主张）

### Fixed

- 修复列表项被压成段落的渲染缺陷：在列表前插入 160 处缺失的空行（5 个支柱 × 4 种语言）

## [1.1.0] - 2026-07-18

### Added

- 网站以四种语言发布：全部页面的英语·中文（简体）·日语翻译，韩语保持为源文本（mkdocs-static-i18n suffix 结构、语言切换器）
- 新增基于 ko_hash 的翻译漂移检测（`scripts/check_translation_sync.py`，仅警告的 CI 步骤）
- 新增翻译术语表（`i18n/glossary.md`）与 translate-sync 技能（检测 → 术语表 → 翻译变更文件 → strict 构建门禁）
- 扩展 staleness 徽章，使其按语言注入到翻译页面
- 在 README 中添加多语言站点链接

### Changed

- 移除 `navigation.instant`（与 i18n 语言切换器存在已文档化的不兼容）

## [1.0.0] - 2026-07-11

### Added

- 首次发布：由主提示生成的 8 个页面（首页·支柱 1~5·决策树·Radar·维护），逐页执行对抗性事实核查
- MkDocs Material 站点 + GitHub Actions 部署到 GitHub Pages（strict 构建门禁：损坏的链接·锚点导致部署失败）
- 基于页面易变性的 staleness 徽章自动化（1/3/6 个月复核周期），由每周 cron 重新部署刷新
- 新增内置 THE FILTER 清单的晋升议题表单
- 指定支柱页面 owner

[Unreleased]: https://github.com/comeddy/pai-playbook/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/comeddy/pai-playbook/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/comeddy/pai-playbook/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/comeddy/pai-playbook/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/comeddy/pai-playbook/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/comeddy/pai-playbook/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/comeddy/pai-playbook/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/comeddy/pai-playbook/releases/tag/v1.0.0

---

<a id="japanese"></a>

# 日本語

このプロジェクトの主要な変更点をこのファイルに記録します。
形式は [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) に従い、[Semantic Versioning](https://semver.org/spec/v2.0.0.html) を遵守します。バージョンは git タグ（v1.0.0+）で管理します。

## [Unreleased]

### Added

- aws-samples 四半期調査（2027-01）：関連アセット 10 件を追加 — P1 のデータ生成・収集 4 件、P2 の学習 2 件、P5 のエージェント 3 件と IoT Bridge for ROS 2（awslabs）。各 README の注意事項を併記（4 言語）
- ワークショップ・資料：コミュニティ制作の Robot Atlas Physical AI ロボットワークショップを追加（3 トラック・19 章 — MuJoCo + Bedrock 作業計画、AgentCore Runtime・Private Fargate・CloudFront デプロイ、EKS Auto Mode GPU Spot の Isaac Sim）— ライブデモリンク、原文が示す範囲（AI は計画のみ、ポリシー学習・実機は含まない）、MuJoCo 用語脚注を新設、2026-11-04 確認、P5 §1 関連アセットにもリンク（4 言語）
- 新着情報に re:Invent 2026 の節を追加（4 言語）：全イベントカタログ 2,415 セッション（2026-11-02 確認）からキーノート・パネル、Physical AI パイプライン、シミュレーション・デジタルツイン、ワールドモデル研究、モデル学習・データ、現場運用・エッジ、AgentCore の 45 セッションを選び、PT 日時・再演回・形式・カタログ直リンク・見どころを整理し、概要は事前告知である旨の確認範囲を明記
- 更新経路の登録簿とソースドリフト監視：nav の全ページが `refresh.yml` に更新のきっかけと担い手（`routine`/`owner`/`event`）を宣言し、配備ゲートで強制（`check_refresh_paths.py`）；外部ソースを追うページはソースを宣言（新着情報 ← AWS Physical AI ブログ RSS、理由付きの `exclude`）し、GitHub Actions の日次ジョブ（`source-drift.yml`、`check_source_drift.py`）が実際のソースと照合して、公開 3 日超の未反映記事やルーチン停止を `source-drift` Issue で開き、解消時に閉じる；メンテナンスルールに明文化（4 言語）
- 新着情報：2026-09-19 以降に漏れていた AWS Physical AI ブログ記事 4 件を追加（Physical AI Toolchain 10-07、3D Gaussian Splatting 活用事例 10-06、Isaac Lab on AWS 10-02、NVIDIA Cosmos 3 on AWS 09-28）— 原文照合・リンク 200 確認、項目ごとの確認範囲（ベンダー表現と実測の区別、Isaac Lab on AWS はアカウントチーム経由で提供）を明記、用語脚注 3DGS/WFM/WAM を新設；日次スキャンのランブックにブログ未反映記事を `[4]` · ⏳ 原文照合待ち で新着情報に追加する手順を新設（4 言語）
- 新着情報：2026-10-16 の日次スキャンでさらに漏れ 1 件を発見 — 「Edge ImpulseとAWS」（07-17、既存の Config 07-15 と OpenUSD 07-31 の間）— `[4]` · ⏳ 原文照合待ち で追加、公開リポジトリかアカウントチーム経由か不明という確認範囲を明記；aws.amazon.com リンクは今回 egress 制限で curl 未検証（4 言語）
- 既存メニューに4言語の新着情報・ワークショップ資料を追加。最近のAWS Physical AI記事6件に公開日・範囲・ピラー接続、実習/ガイド/サンプル8件に前提・アクセス状態を記載（2026-09-19確認）。
- 「設定 · MCP 接続」ページと単一ファイル stdio MCP サーバー（docs/mcp/pai-playbook-mcp.mjs）を追加 — Claude Code・Codex・Kiro CLI/Crew・Amazon Quick から 4 つのツールで Playbook ページ・Radar・根拠記録を参照、TTOBAK 接続ガイド構造のクライアントタブ、HTTP は未設定と表記、4 言語

- 顧客・担当者別入口、業務適合性・ROI用紙と予算CSV、固定コミットの実行手順3件、4階層の運用復旧ガイドを追加。原文照合とAWS・実機実行の範囲を分離。

- AWS Physical AI Recipes（hi-space、韓国語、MIT — Physical AI E2E ワークショップのコードリポジトリ: Isaac Lab→GR00T ファインチューニング→推論→モニタリング E2E（CDK）、HyperPod VLA/RL 分散学習インフラ、GR00T-N1.6-3B SageMaker ファインチューニングパイプライン、NVIDIA OSMO on EKS）を pillar 2·3 の関連資産として登録 — OSMO 用語脚注を新設、4言語反映
- Physical AI on AWS GitBook のロボット基盤モデル論文レビューセクション（韓国語 — 推論 VLM Cosmos-Reason 1、VLA 論文 RT-2・OpenVLA・Gemini Robotics・GR00T N1・π0.6）を pillar-2 オープン VLA モデルの関連資産として登録、4言語反映
- 学習運用・チェックポイント・RFT研究案内、シミュレーション総費用、設置別安全参照、MHS/Strands Robots研究プレビューを4言語で追加。

### Changed

- 開始 · 総費用とROI：数式の列挙を「指標 / 計算方法 / 読み方」の表に変更し、計算機が既に使っていた期間効果の定義（月間期待効果 × 期間）を追加、4言語
- 開始 · 総費用とROI：予算CSVテンプレートをページ内計算機に置き換え — 低・基準・高の単価、月間期待効果、期間を入力すると初期投資・期間運用費・純便益・回収期間・期間ROI（高費用 × 低効果の保守的な組合せを含む）を即時計算し、空欄はゼロではなく「見積待ち」のまま扱い、入力値と結果をCSVでダウンロードできる。`assets/pilot-budget.csv` を削除、4言語

- 設定 · MCP 接続の Kiro Crew カード: Crew の MCP 実行環境はシェルの PATH を引き継がず `node` だけでは起動に失敗するため、`command` を node の絶対パス（`/opt/homebrew/bin/node`、`command -v node` で確認）に変更 —— 2026-11-04 owner の実機登録で確認、4 言語
- 設定 · MCP 接続の Claude Code・Codex カード: 各ステップに実行場所を表示 —— ①ダウンロードは 🖥️ ターミナル、②登録（`!` 付き）・③接続確認は 💬 Claude Code / Codex のチャット、②と③の間でセッションを再起動、Kiro CLI カードも①ダウンロード・②設定に 🖥️ ターミナルを表示、4 言語

- volatility 高 · ⏳ 要レビュー と表示された 2 ページ（シミュレーション柱、Radar）の owner レビュー —— 2026-11-04 一次情報と照合: Isaac Sim 最新 GA は 6.2.0（6.0 は 2026-06 GA、7.0 は Alpha）、Isaac Lab 3.0.0 GA（Newton がデフォルトバックエンド）—— GPU 要件を Isaac Sim/RTX 経路（RT Core 必須、A100/H100 不可）と Isaac Lab の Newton のみの経路（CUDA 7.5+、AWS 実測なし）に分離、Isaac Sim AMI 2026.3.0、Cosmos 3 の「AWS 非ホスト」を SageMaker JumpStart 提供（2026-08-27）に訂正、Newton・Isaac Sim 6.x を Radar から P3 へ昇格、Radar 各行を更新（Genie 4、GR00T N2 未リリース、LingBot/UnifoLM ライセンス、Tesla Optimus、Atlas、1X NEO、Figure、AgentCore Payments/Registry は GA だがソウル未提供、Greengrass V1 サポート終了 2026-10-07、ros-mcp-server リンク）、流入リンクを全件再確認（HTTP 200）、Unitree への言及の横に FCC 調達リスクメモを追加、4 言語

- Radar 流入（2026-10-14〜10-24）: 日次スキャンのセッションが egress 制限で新規項目リンクを curl 検証できなかった 7 件（PRISM・LG×NVIDIA MOU・Physical AI Toolchain（AWS 公式ブログ原文を含む）・FIBER・SimVLA・Agentic Robots サーベイ・EgoVerse）を 2026-10-24 にネットワーク接続可能な環境で再確認 —— すべて HTTP 200・ページタイトル一致、⚠️ 未検証の注記を確認日付きのリンク確認注記に置き換え。リンクの生存確認のみで原文内容の照合はしておらず等級は [4] 維持、EgoVerse の資金調達の二次報道はリンク未添付・未検証のまま、4 言語に反映
- **π0 HyperPod EKS コードリンク**（ワークショップ・新着）：本文のコードリンク（`3.test_cases/pytorch/pi0-lerobot`）が404の原因は未マージと確認——原因と未マージのPR #1174へのリンクを明記（2026-10-14確認）。
- 上部メニュー：ヘッダーに平置きされていた 19 個のタブを 6 つのグループタブ（ホーム・はじめに・技術ピラー・経営層・ニュース・資料・リファレンス）に再編 — グループ内ページは左サイドバーに表示、スクロール時もタブを固定、ホームのページ一覧も同じグループに整理（4 言語）
- Radar 2026-09-26 流入分 10 件を 2026-09-27 に egress 可能な環境で再検証 —— リンク 20/20 生存（HTTP 200）、一次ソース原文照合；RLDX-1 ベンチマーク差（+11.1pt、表 1(b)）・出典（AWS Physical AI ブログ、GitHub CC BY 4.0）を訂正、KIMM リンクを 09-07 公式 V0.7 ニュースに・OpenAI リンクをエピソードページに差し替え（引用は二次表記）、Skild 自社ベンチ・ARR 記事を反映、Figure Index 数値の出典を分離、根拠のない NEURA IFA 実機展示を削除；項目別に AWS 角度・韓国接点タグと「自社公表値、顧客への引用禁止」表記を追加；ヘッダー/フッター日付を訂正（照合日 2026-09-27、updated 2026-09）、4 言語

- OpenVLAコード・重み条件、AgentCore処理地域、FleetWise新規受付、action chunking制御頻度、根拠のない費用・成功保証を訂正。4つ中2つの昇格を必須出典・範囲・owner条件に変更し、主張台帳・4言語表示検証・CI/テストを追加。

- データピラミッド・DreamGen・ETH並列RL・Reality Capture・Certis参照を保持し、資源見積・配備境界・サンプル成熟度を根拠範囲とともに改訂。
- pillar-1 の「LeRobot テレオペ収集 on Greengrass」関連資産項目を、リポジトリ詳細（Greengrass v2 コンポーネント、SO-ARM101+デュアルカメラ→LeRobot v3→S3 自動アップロード、Web コンソール MQTT 制御、KVS ライブ・再生、Jetson AGX Thor 検証済み）と README の本番使用禁止の注意（MIT-0）で拡充、4言語反映
- 8月に実質的な変更があった 9 ページ（index、exec-guide、maintenance、radar、pillar 1~5）の `updated` メタデータを 2026-08 に更新、4言語反映


## [1.6.0] - 2026-08-02

### Added

- aws-samples 組織の全数調査により検証済み Physical AI アセット 3 種を追加掲載：robotic-cellsim-tools（URDF→Isaac Sim シーンプリミティブ、pillar 3）、ROS2 OTA ファームウェア更新（Greengrass V2+IoT Jobs フリート OTA、pillar 4）、Smart Machines ハイブリッド Physical AI デモ（エージェント設備監視、pillar 5）— 成熟度の注意書き付き、4 言語対応
- VLA Hub（aws-samples、リアルタイム VLA 推論ハブ — OSS VLA 6 種をモデルごとの gRPC エンドポイントとして CDK/ECS でデプロイ、Jetson エッジトラックを含む）を pillar-4 の関連資産として登録、成熟度の注意書きを明記、4 言語に反映
- AgentCore リテールエージェントワークショップ「Build! Deploy! Observe!」（韓国語、AgentCore 7 サービスすべてを 3 フェーズのハンズオンでカバー）を pillar-5 の関連資産として登録 — イベントガイドサイトのリンク持続性の注意書きを明記、4 言語に反映
- 5 つのピラーページに用語脚注を導入 — 用語定義 45 件、oEmbed 検証済み公式動画リンク、4 言語で同一ラベル
- 経営層ブリーフィングページ（5 つの質問フロー + 今/まもなく/まだ 判断マトリクス）と SA 向け経営層対話ガイド（ピッチ・Top 10 Q&A・反論対応・業界別アングル・禁止表現）を追加、4 言語対応
- iPhone/iPad ホーム画面 PWA 対応：Web アプリマニフェスト（standalone・ディープオレンジテーマ）、ロボットデザインのアプリアイコン 4 種、apple-touch メタ、ファビコン刷新
- フローティング文字サイズコントロール（A−/A+、本文 85~130% を 5% 刻み、localStorage 保持）と intro ランディングのライト/ダーク切替を追加
- Radar 全項目に一次確認用の公式出典ショートカット 37 件を付与（論文→arXiv、製品→公式ページ、廃止→EOL ドキュメント — 全数 curl 200 検証）、スキャン運用手順書に慣例化
- フッターに X（@paiplaybook）ソーシャルリンクを追加
- バグ報告・機能改善の issue フォーム 2 種を追加し、作業中の発見事項を GitHub issue に記録する慣例を CLAUDE.md に明文化
- pillar 1~5 の AWS アンカー節の技術深度を強化 — サービス役割表と HyperPod・AgentCore アーキテクチャ図
- aws-samples 組織の四半期全数調査をルーチン化（1・4・7・10 月 1 日 03:00 UTC、ブランチ+PR ゲート — main 直接プッシュ禁止）+ 標準運用手順書
- CHANGELOG 自体を 4 言語に拡張（中国語・日本語セクション、全バージョン履歴込み）

### Changed

- pillar-3 の pai-sim-isaaclab ハンズオンリンクを aws-samples 移管先（sample-issac-lab-on-aws）に変更 — 同一プロジェクトのアップストリーム寄贈、公開転換を確認して差し替え
- sim-to-real 脚注動画を NVIDIA 公式 sim-to-real ショーケースに差し替え、ページ間の脚注翻訳を統一・定義ダッシュを正規化、脚注慣例を制度化（maintenance ページ・翻訳用語集・mkdocs コメント）
- Radar 自動スキャンを週次→日次（毎日 02:00 UTC — 流入表は再評価+追加方式・約 10 行上限・新規 0 件ならコミットなし）へ、staleness バッジ再デプロイも週次→日次（毎日 00:00 UTC）へ切替

### Fixed

- kiro-cli コードレビュー（9 件）を反映し CI スクリプトを堅牢化：ヘッダー/フッターの updated 不一致をエラーとして表面化、破損ファイルの隔離、サブディレクトリ再帰検査、--hash の親切なエラー、frontmatter 欠如とキー欠如の区別（テスト 9→14）

### Removed

- 未有効のカスタムドメイン残骸 docs/CNAME（pai.zerojin.art）を削除 — DNS レコード・Pages 設定とも不在だった

## [1.5.0] - 2026-07-24

### Added

- 全ページのフッターに GitHub CHANGELOG へのリンク（history アイコン）を追加、4言語共通で適用
- 検証済みの AWS 公式 Physical AI リポジトリ 8 種（aws-samples 7 + awslabs 1）をピラー別の関連資産として登録、それぞれ成熟度の注意書きを明記、4言語に反映：AWS Physical AI Toolchain（OSMO on EKS）・Self-improving Physical AI・Agentic AI Robot（pillar 5）、Physical AI Scaffolding Kit（pillar 2～3）、Embodied AI Platform（pillar 2）、VLA Simulator — 7 つの VLA モデルを EC2 でワンクリック・ベンチマーク（pillar 3）、Android PAI データ収集アプリ・VAMS 視覚資産管理（pillar 1）

### Changed

- Radar の RLDX-1 項目を更新：「AWS 連携の根拠なし」表記をシミュレーションベンチマーク限定の連携に置き換え（aws-samples VLA Simulator が非商用ライセンスの許容範囲内で RLDX-1 を EC2 上で実行、商用ポジショニングは不可）
- Radar に 2026-07-20 週次スキャン流入（8 件）と一次ソース検証結果（昇格 0 件・訂正 6 件）を記録、4言語に反映
- 週次スキャン runbook の範囲を拡張：arXiv クエリに physical AI data（ロボットデータ収集・データセット）を追加、ニュースソースに The Robot Report・IEEE Spectrum Robotics を追加

## [1.4.0] - 2026-07-19

### Added

- `/intro/` 独立ランディングページを追加(単一 HTML)し、4言語へ拡張（`/intro/en|zh|ja/`）— hreflang 代替リンクと header nav・footer 両方の言語スイッチャーを含む
- 一次ソース検証の複数検証者体制を導入：任意の `検証:` メタデータフィールド（owner は 1 名を維持）、昇格パイプラインの「検証担当（複数可）」役割、昇格イシューフォームの検証者入力欄 — 4言語に反映
- バイリンガル CHANGELOG・git タグ（v1.0.0～v1.3.0）・GitHub Releases・README リリースバッジを追加
- カスタムドメイン `pai.zerojin.art` 用の `docs/CNAME` 基盤作業を追加（ドメインは未有効化）

## [1.3.0] - 2026-07-19

### Added

- 検証済みの AWS 公式ワークショップを登録：Bedrock AgentCore 入門・Deep Dive（pillar 5）、IoT TwinMaker エンドツーエンド（pillar 3）
- Physical AI E2E ワークショップ（韓国語）を pillar 2（GR00T VLA ファインチューニングトラック）と pillar 3（Isaac Lab RL トラック）に配置
- 実行資産を追加：LeRobot テレオペ収集 on Greengrass サンプル（aws-samples）、Omniverse デジタルツインハンズオン（韓国語）、社内 AWS・NVIDIA ロボティクス参照アーキテクチャ（社内限定と表記）

### Fixed

- 翻訳における「国内」の曖昧さを Korean/韩国/韓国 に明示（30 箇所）— 中国語読者に中国と読まれていた問題、用語集ルールで再発防止
- 4言語の全数校正（40 ファイル）の結果を反映：워크샵 → 워크숍 の表記統一、실재 → 실제 の修正

## [1.2.0] - 2026-07-18

### Added

- 検証パイプラインの全工程（候補発見 → Radar → THE FILTER → 昇格 → 監視）を説明する「ガイド」ページを新設、上部タブナビゲーションで公開
- FAQ を Top 10 から Top 20 へ拡張し出典列を追加（11～20 番は公開コミュニティ調査に基づく）
- Radar「最新スキャン流入」セクション + 週次自動スキャン（クラウドルーチン、毎週月曜 02:00 UTC）+ runbook を追加
- ピラー・意思決定ツリー・ガイド・メンテナンスに Mermaid 図 18 個を追加、ASCII 図を全量置き換え
- 太字の製品名の初出箇所に厳選した公式リンクを約 46 箇所追加（全数 curl で事前検証）
- 検証済みワークショップ資産を登録：NVIDIA Isaac Lab on AWS、自作 pai-sim-isaaclab ハンズオン（次のアクションへ昇格）
- フッターのソーシャルリンク（GitHub リポジトリ・LinkedIn・Bluesky）、バイリンガル README、CC-BY-4.0 LICENSE を追加

### Changed

- ホームのタイトルを「Physical AI Playbook 안내」に変更、アクションラベル「SA 다음 액션」を「다음 액션」に変更（118 箇所）、昇格パイプラインの見出しを変更（ページ横断アンカーを一括更新）
- 一次ソース検証の結果を Radar 流入項目に反映（Apptronik Apollo 2 を昇格、Atlas の誤称を訂正、AgiBot・1X NEO の主張を訂正）

### Fixed

- 箇条書きが段落に潰れるリストレンダリング不具合を修正：リスト前の空行 160 箇所を挿入（ピラー 5 × 4言語）

## [1.1.0] - 2026-07-18

### Added

- サイトを 4言語で公開：全ページの英語・中国語（簡体字）・日本語翻訳、韓国語をソースとして維持（mkdocs-static-i18n suffix 構造、言語スイッチャー）
- ko_hash ベースの翻訳ドリフト検知を追加（`scripts/check_translation_sync.py`、警告のみの CI ステップ）
- 翻訳用語集（`i18n/glossary.md`）と translate-sync スキルを追加（検知 → 用語集 → 変更ファイルの翻訳 → strict ビルドゲート）
- staleness バッジを翻訳ページにも言語別に注入するよう拡張
- README に多言語サイトリンクを追加

### Changed

- `navigation.instant` を削除（i18n 言語スイッチャーとの文書化された非互換）

## [1.0.0] - 2026-07-11

### Added

- 初回リリース：マスタープロンプトで生成した 8 ページ（ホーム・ピラー 1～5・意思決定ツリー・Radar・メンテナンス）、ページごとに敵対的ファクトチェックを実施
- MkDocs Material サイト + GitHub Actions による GitHub Pages デプロイ（strict ビルドゲート：壊れたリンク・アンカーはデプロイ失敗）
- ページ別の揮発性に基づく staleness バッジ自動化（1/3/6 か月レビュー周期）、週次 cron 再デプロイで更新
- THE FILTER チェックリストを内蔵した昇格イシューフォームを追加
- ピラーページの owner を指定

[Unreleased]: https://github.com/comeddy/pai-playbook/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/comeddy/pai-playbook/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/comeddy/pai-playbook/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/comeddy/pai-playbook/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/comeddy/pai-playbook/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/comeddy/pai-playbook/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/comeddy/pai-playbook/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/comeddy/pai-playbook/releases/tag/v1.0.0
