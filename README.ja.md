# Awesome ISO 27001 ISMS Tools

[English](README.md) | 日本語

**ISO/IEC 27001 に基づく ISMS（情報セキュリティマネジメントシステム）**の導入・運用に役立つ、OSS ツール・テンプレート・AI 連携のキュレーションリストです。

> **重要:** ISO/IEC 27001 の規格本文（要求事項と附属書A）は著作権で保護され、ISO や各国の規格団体が有償で提供しています（日本では日本規格協会の JIS Q 27001）。GitHub では正規には入手できません。このリストに載せているのは、規格の導入を助けるツール、テンプレート、ツールキットです。購入した規格本文を公開リポジトリにコミットしないでください。公式の入手先は[規格の入手先](#規格の入手先公式サイト)を参照してください。
>
> 説明は各リポジトリの GitHub 上の説明文に基づきます。内容とライセンスは未検証です。テンプレートを再利用する前にライセンスを確認してください。
>
> バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [規格の入手先（公式サイト）](#規格の入手先公式サイト)
- [GRCプラットフォーム（複数フレームワーク対応）](#grcプラットフォーム複数フレームワーク対応)
- [ISMS専用ツール](#isms専用ツール)
- [テンプレートとツールキット](#テンプレートとツールキット)
- [コンプライアンス・アズ・コード / OSCAL](#コンプライアンスアズコード--oscal)
- [AI・LLM・MCP](#aillmmcp)
- [マッピングデータ](#マッピングデータ)
- [関連リスト](#関連リスト)
- [補足](#補足)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## 規格の入手先（公式サイト）

要求事項の本文は、公式の発行元から入手する必要があります。以下のURLは2026年10月11日に確認し、説明は2026年12月10日に更新しました。価格や提供状況は変わる可能性があります。

**ISO / IEC**

- [ISO/IEC 27001:2022（ISOストアのページ）](https://www.iso.org/standard/27001) - 第3版（2022年10月）。「Information security, cybersecurity and privacy protection — Information security management systems — Requirements」。ここで購入できます（確認時点でPDF + ePubがCHF 155）。「Read sample」のリンクもあります。
- [ISO/IEC 27001:2022/Amd 1:2024（ISOストアのページ）](https://www.iso.org/standard/88435.html) - 追補1（2024年2月）「Climate action changes」。箇条4.1と4.2に、気候変動が関連する課題かどうかを組織が判断する旨を追加。ISO/IEC 27001:2022 と合わせて適用します。
- [ISO/IEC 27000:2026（ISOストアのページ）](https://www.iso.org/standard/27000) ![](https://shvyac.github.io/b/new.svg) - 第6版（2026年7月）「Information security management systems — Overview」。ISMSの基本概念と27000ファミリ規格の関係を説明。ISO/IEC 27000:2018 を置き換え。確認時点の表示価格はCHF 0。
- [ISO Online Browsing Platform（OBP）](https://www.iso.org/obp/ui/en/) - 規格の一部（まえがき、序文、適用範囲、引用規格、用語及び定義など）を無料でプレビューできます。全文は有料です。[OBPのヘルプ記事](https://help.iso.org/en/articles/376008-what-is-the-iso-online-browsing-platform-obp)も参照。

**日本（JIS）**

- [JSA Webdesk（日本規格協会）](https://webdesk.jsa.or.jp/) - JIS、ISO、IEC、海外規格のオンライン販売。JIS Q 27001:2023 は ISO/IEC 27001:2022 の日本語版（一致規格）です。JIS Q 27001:2025（追補1）は Amd 1:2024 に対応する追補部分のみを示すもので、2023年版と併せて読みます。
- [JIS Q 27001:2023 無料プレビュー（PDF）](https://webdesk.jsa.or.jp/preview/pre_jis_q_27001_000_000_2023_j_ed10_ch.pdf) - 約7ページ。表紙、委員会名簿、目次、まえがき、序文の冒頭のみです。要求事項（箇条4〜10）と附属書Aは**含まれません**。
- [JISC JIS検索](https://www.jisc.go.jp/app/jis/general/GnrJISSearch.html) - 番号、名称、キーワードでJISを検索できる公式サイト。JIS Q 27001 を無料で閲覧できるかは確認できませんでした。
- [ISMS-AC（情報マネジメントシステム認定センター）](https://isms.jp/) - ISMS適合性評価制度の認定機関。「基準・ガイド」には、認証基準・ガイド等と、公開文書の利用規約へのリンクがあります。2026年には ISO/IEC 27017:2026 の発行（7月）と、ISMSクラウドセキュリティ認証の認証基準改訂版の発行（10月）を告知しています。個々のガイドの中身は確認していません。

## GRCプラットフォーム（複数フレームワーク対応）

- [intuitem/ciso-assistant-community](https://github.com/intuitem/ciso-assistant-community) ![](https://shvyac.github.io/b/intuitem/ciso-assistant-community.svg) - リスク管理、コンプライアンス、監査のGRCプラットフォーム。ISO 27001 を含む200以上のフレームワークと管理策マッピングに対応。MCP対応。
- [trycompai/comp](https://github.com/trycompai/comp) ![](https://shvyac.github.io/b/trycompai/comp.svg) - AIネイティブなコンプライアンスプラットフォーム（Vanta / Drata の代替）。SOC 2、ISO 27001、GDPR。
- [getprobo/probo](https://github.com/getprobo/probo) ![](https://shvyac.github.io/b/getprobo/probo.svg) - SOC 2、GDPR、ISO 27001 向けのOSSソリューション。
- [bmarsh9/gapps](https://github.com/bmarsh9/gapps) ![](https://shvyac.github.io/b/bmarsh9/gapps.svg) - セキュリティコンプライアンスプラットフォーム。SOC 2、CMMC、ASVS、ISO 27001、HIPAA、NIST CSF など。
- [theopenlane/core](https://github.com/theopenlane/core) ![](https://shvyac.github.io/b/theopenlane/core.svg) - SOC 2、GDPR、ISO 27001、NIST 800-53 向けのOSSコンプライアンス自動化。
- [LeeMangold/OpenGRC](https://github.com/LeeMangold/OpenGRC) ![](https://shvyac.github.io/b/LeeMangold/OpenGRC.svg) - 中小規模のセキュリティチーム向け自社ホストGRC。リスク、管理策、監査、ベンダーリスク、インシデント対応。
- [dboudreau00/Conformiti](https://github.com/dboudreau00/Conformiti) ![](https://shvyac.github.io/b/dboudreau00/Conformiti.svg) - SaaS 事業者向けのセルフホスト型GRCツール。セキュリティ監査のライフサイクル全体（証跡収集、リスク、ベンダー、アクセスレビュー）を管理。SOC 2、ISO 27001、PCI DSS。Django + React。
- [grcengineering/gigachad-grc](https://github.com/grcengineering/gigachad-grc) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/grcengineering/gigachad-grc.svg) - セキュリティチーム向けGRCプラットフォーム。SOC 2、ISO 27001、HIPAA の準拠管理、リスク登録簿、ベンダー評価、監査。AI機能付き、コンテナ対応。
- [UnicisTech/unicis-platform-ce](https://github.com/UnicisTech/unicis-platform-ce) ![](https://shvyac.github.io/b/UnicisTech/unicis-platform-ce.svg) - OSSのGRCプラットフォーム（Vanta / Drata の代替）。ISO 27k、GDPR、SOC 2、NIST。
- [strongdm/comply](https://github.com/strongdm/comply) ![](https://shvyac.github.io/b/strongdm/comply.svg) - SOC 2 中心のコンプライアンス自動化フレームワーク（テンプレート、PDF生成）。トピックに ISO 27001 を含む。最終更新は2022年で、現在は活発に保守されていません。

## ISMS専用ツール

- [coolstartnow/isms-builder](https://github.com/coolstartnow/isms-builder) ![](https://shvyac.github.io/b/coolstartnow/isms-builder.svg) - 自社ホストのISMS。ISO 27001、NIS2、GDPR、BSI IT-Grundschutz。
- [moag1000/Little-ISMS-Helper](https://github.com/moag1000/Little-ISMS-Helper) ![](https://shvyac.github.io/b/moag1000/Little-ISMS-Helper.svg) - 複数フレームワーク（ISO 27001:2022、BSI、NIS-2、DORA、GDPR、TISAX）対応のOSS ISMS。93の附属書A管理策、リスクエンジン、改ざん検知できる監査証跡。MCP対応。
- [sourcentis/deming](https://github.com/sourcentis/deming) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/sourcentis/deming.svg) - セキュリティ管理策の計画・実施・追跡を行うISMS管理ツール（英語 / フランス語）。
- [unidoc/isms](https://github.com/unidoc/isms) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/unidoc/isms.svg) - 文書をgit、共同作業データをPostgreSQLで管理するAIファーストのISMS。単一バイナリで配布。ISO 27001、NIS2、SOC 2。
- [isms-core-project/isms-core-platform](https://github.com/isms-core-project/isms-core-platform) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/isms-core-project/isms-core-platform.svg) - 自社ホストのコンプライアンス運用・リスク・証跡管理プラットフォーム。ISO 27001、NIS2、DORA、GDPR、TISAX など。

## テンプレートとツールキット

- [PehanIn/ISO-27001-2022-Toolkit](https://github.com/PehanIn/ISO-27001-2022-Toolkit) ![](https://shvyac.github.io/b/PehanIn/ISO-27001-2022-Toolkit.svg) - ISO 27001:2022 のツールキット。テンプレート、チェックリスト、ポリシー。
- [PeterGeelen/ISO27001](https://github.com/PeterGeelen/ISO27001) ![](https://shvyac.github.io/b/PeterGeelen/ISO27001.svg) - ISMS導入用のテンプレートと作業文書（Excel、PowerPoint、Visio）。
- [sayu-gtss/ISO-27001-2022-Toolkit](https://github.com/sayu-gtss/ISO-27001-2022-Toolkit) ![](https://shvyac.github.io/b/sayu-gtss/ISO-27001-2022-Toolkit.svg) - ポリシーテンプレート、リスク評価マトリクス、適用宣言書（SoA）、インシデント対応計画、監査チェックリスト。
- [Ankit-Uniyal/iso-27001-isms-toolkit](https://github.com/Ankit-Uniyal/iso-27001-isms-toolkit) ![](https://shvyac.github.io/b/Ankit-Uniyal/iso-27001-isms-toolkit.svg) - ギャップ評価、リスク登録簿テンプレート、全93管理策のSoA、導入ロードマップ。
- [easy-standart/iso-27001-guide](https://github.com/easy-standart/iso-27001-guide) ![](https://shvyac.github.io/b/easy-standart/iso-27001-guide.svg) - 実践ガイド。要求事項、附属書A管理策、チェックリスト、ISMSテンプレート。
- [ciphermichael/isms](https://github.com/ciphermichael/isms) ![](https://shvyac.github.io/b/ciphermichael/isms.svg) - 文書テンプレート付きのISO 27001導入ガイド。
- [cwu2021/ISMS](https://github.com/cwu2021/ISMS) ![](https://shvyac.github.io/b/cwu2021/ISMS.svg) - ISO 27001 関連のリソース。
- [umarmusman/ISO27001_Compliance_Document_Templates](https://github.com/umarmusman/ISO27001_Compliance_Document_Templates) ![](https://shvyac.github.io/b/umarmusman/ISO27001_Compliance_Document_Templates.svg) - 架空のフィンテック企業向けのISO 27001:2022文書例。
- [mr-r3b00t/iso27001-sample](https://github.com/mr-r3b00t/iso27001-sample) ![](https://shvyac.github.io/b/mr-r3b00t/iso27001-sample.svg) - 架空の組織向けのISMS例（Claudeで作成）。
- [Hack23/ISMS-PUBLIC](https://github.com/Hack23/ISMS-PUBLIC) ![](https://shvyac.github.io/b/Hack23/ISMS-PUBLIC.svg) - 実在企業（Hack23 AB）が公開しているISMS文書一式。情報セキュリティ方針、リスク管理、事業継続、サプライヤー管理など。ISO 27001、NIST CSF、CIS Controls に対応付け。
- [camachosystems/msp-security-qbr-template](https://github.com/camachosystems/msp-security-qbr-template) ![](https://shvyac.github.io/b/camachosystems/msp-security-qbr-template.svg) - 脆弱性スキャンと修復を ISO/IEC 27001:2022 附属書Aの管理策（A.5.9、A.8.8、A.8.9 を含む）に加え、CIS v8、NIST CSF 2.0、PCI DSS 4.0.1、NIS2 に対応付けた Markdown 形式の QBR 報告書テンプレートとコンプライアンス証拠チェックリスト。MIT ライセンス。
- [camachosystems/compliance-evidence-tracker](https://github.com/camachosystems/compliance-evidence-tracker) ![](https://shvyac.github.io/b/camachosystems/compliance-evidence-tracker.svg) - 証拠データの各行を ISO/IEC 27001:2022 附属書A（A.5.9、A.5.22、A.5.36、A.8.8、A.8.9、A.8.19、A.8.32）やその他のフレームワークに対応付けた CSV 形式のコンプライアンス証拠管理表と四半期ごとの収集ガイド。MIT ライセンス。

## コンプライアンス・アズ・コード / OSCAL

- [oscal-compass/compliance-trestle](https://github.com/oscal-compass/compliance-trestle) ![](https://shvyac.github.io/b/oscal-compass/compliance-trestle.svg) - CIとNISTのOSCAL標準を使ったコンプライアンス・アズ・コード。
- [grcwarlock/compliance-as-code](https://github.com/grcwarlock/compliance-as-code) ![](https://shvyac.github.io/b/grcwarlock/compliance-as-code.svg) - コンプライアンスエンジニア向けのエージェントスキル、エージェント、参照コネクタ。SOC 2、ISO 27001、NIST 800-53。
- [sw30labs/oscal-cac-playgd](https://github.com/sw30labs/oscal-cac-playgd) ![](https://shvyac.github.io/b/sw30labs/oscal-cac-playgd.svg) - OSCALをコンプライアンス・アズ・コードとして扱うCLI。ファイルの説明、修正案、LLMによる差分レビュー。

## AI・LLM・MCP

- [Sushegaad/Claude-Skills-Governance-Risk-and-Compliance](https://github.com/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance) ![](https://shvyac.github.io/b/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance.svg) - GRC向けClaudeスキル。ISO 27001、SOC 2、GDPR、NIST CSF、ISO 42001 など。
- [GRCEngClub/claude-grc-engineering](https://github.com/GRCEngClub/claude-grc-engineering) ![](https://shvyac.github.io/b/GRCEngClub/claude-grc-engineering.svg) - 証跡収集、SCFクロスウォーク、複数フレームワークのギャップレポート、OSCALワークフロー用のClaude Codeプラグイン。
- [better-isms/grcskills](https://github.com/better-isms/grcskills) ![](https://shvyac.github.io/b/better-isms/grcskills.svg) - ISMS Copilot によるAIエージェント向けのオープンなGRCスキル集（SKILL.md形式）。Claude Code、Codex、Cursor で利用可能。ISO 27001、ISO 42001、SOC 2、NIS2、DORA、GDPR、EU AI Act。
- [kriss-b/llm-iso27001](https://github.com/kriss-b/llm-iso27001) ![](https://shvyac.github.io/b/kriss-b/llm-iso27001.svg) - LLMエージェントが運用する前提で設計された ISO 27001（+ 42001 + NIS2 + EN 18286）のISMSフレームワーク。
- [Sushegaad/MCP-Server-for-ISO27001](https://github.com/Sushegaad/MCP-Server-for-ISO27001) ![](https://shvyac.github.io/b/Sushegaad/MCP-Server-for-ISO27001.svg) - ClaudeにISO 27001:2022のISMSを持たせるMCPサーバー。ギャップ評価、リスク、ポリシー、証跡、監査。ローカルの暗号化SQLiteを使用。
- [verifywise-ai/verifywise](https://github.com/verifywise-ai/verifywise) ![](https://shvyac.github.io/b/verifywise-ai/verifywise.svg) - AIガバナンスとLLM評価のプラットフォーム（EU AI Act、ISO 42001、NIST AI RMF）。

## マッピングデータ

- [microsoft/data-protection-mapping-project](https://github.com/microsoft/data-protection-mapping-project) ![](https://shvyac.github.io/b/microsoft/data-protection-mapping-project.svg) - データ保護・プライバシー規制のマッピング（GDPR、ISO 27001/27002/27701 など）。**アーカイブ済み。**

## 関連リスト

- [theopenlane/awesome-compliance](https://github.com/theopenlane/awesome-compliance) ![](https://shvyac.github.io/b/theopenlane/awesome-compliance.svg) - コンプライアンス関連のリソース、ライブラリ、ツール集。
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/shvyac/awesome-requirements-system-ai.svg) - StrictDoc、Doorstop、AIで要求ツリー（規格の条項を要求として管理するなど）を扱う。

## 補足

- 日本語のISMSテンプレートやJIS Q 27001関連のリソースは、GitHubの検索では見つかりませんでした（2026年12月時点）。
- AI関連の多くは新しいプロジェクトです。利用前に成熟度を確認してください。

## コントリビュート

プルリクエスト歓迎です。1行に1エントリ、短い説明を付けて追加してください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
