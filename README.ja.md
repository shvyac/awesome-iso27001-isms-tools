# Awesome ISO 27001 ISMS Tools

[English](README.md) | 日本語

**ISO/IEC 27001 に基づく ISMS（情報セキュリティマネジメントシステム）**の導入・運用に役立つ、OSS ツール・テンプレート・AI 連携のキュレーションリストです。

> **重要:** ISO/IEC 27001 の規格本文（要求事項と附属書A）は著作権で保護され、ISO や各国の規格団体が有償で提供しています（日本では日本規格協会の JIS Q 27001）。GitHub では正規には入手できません。このリストに載せているのは、規格の導入を助けるツール、テンプレート、ツールキットです。購入した規格本文を公開リポジトリにコミットしないでください。公式の入手先は[規格の入手先](#規格の入手先公式サイト)を参照してください。
>
> 説明は各リポジトリの GitHub 上の説明文に基づきます。内容とライセンスは未検証です。テンプレートを再利用する前にライセンスを確認してください。
>
> ⭐ バッジは GitHub のスター数をリアルタイム表示します(shields.io)。release バッジは GitHub の最新リリース日(YYYY/MM/DD、最終更新時点)を示します。last commit バッジは最新コミット日をリアルタイム表示します(shields.io)。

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

要求事項の本文は、公式の発行元から入手する必要があります。以下のURLは2026年10月11日に確認しました。価格や提供状況は変わる可能性があります。

**ISO / IEC**

- [ISO/IEC 27001:2022（ISOストアのページ）](https://www.iso.org/standard/27001) - 第3版（2022年10月）。「Information security, cybersecurity and privacy protection — Information security management systems — Requirements」。ここで購入できます（確認時点でPDF + ePubがCHF 155）。「Read sample」のリンクもあります。
- [ISO/IEC 27001:2022/Amd 1:2024（ISOストアのページ）](https://www.iso.org/standard/88435.html) - 追補1（2024年2月）「Climate action changes」。箇条4.1と4.2に、気候変動が関連する課題かどうかを組織が判断する旨を追加。ISO/IEC 27001:2022 と合わせて適用します。
- [ISO Online Browsing Platform（OBP）](https://www.iso.org/obp/ui/en/) - 規格の一部（まえがき、序文、適用範囲、引用規格、用語及び定義など）を無料でプレビューできます。全文は有料です。[OBPのヘルプ記事](https://help.iso.org/en/articles/376008-what-is-the-iso-online-browsing-platform-obp)も参照。

**日本（JIS）**

- [JSA Webdesk（日本規格協会）](https://webdesk.jsa.or.jp/) - JIS、ISO、IEC、海外規格のオンライン販売。JIS Q 27001:2023 は ISO/IEC 27001:2022 の日本語版（一致規格）です。
- [JIS Q 27001:2023 無料プレビュー（PDF）](https://webdesk.jsa.or.jp/preview/pre_jis_q_27001_000_000_2023_j_ed10_ch.pdf) - 約7ページ。表紙、委員会名簿、目次、まえがき、序文の冒頭のみです。要求事項（箇条4〜10）と附属書Aは**含まれません**。
- [JISC JIS検索](https://www.jisc.go.jp/app/jis/general/GnrJISSearch.html) - 番号、名称、キーワードでJISを検索できる公式サイト。JIS Q 27001 を無料で閲覧できるかは確認できませんでした。
- [ISMS-AC（情報マネジメントシステム認定センター）](https://isms.jp/) - ISMS適合性評価制度の認定機関。「基準・ガイド」には、認証基準・ガイド等と、公開文書の利用規約へのリンクがあります。個々のガイドの中身は確認していません。

## GRCプラットフォーム（複数フレームワーク対応）

- [intuitem/ciso-assistant-community](https://github.com/intuitem/ciso-assistant-community) ![GitHub stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/intuitem/ciso-assistant-community?style=flat) - リスク管理、コンプライアンス、監査のGRCプラットフォーム。ISO 27001 を含む200以上のフレームワークと管理策マッピングに対応。MCP対応。
- [trycompai/comp](https://github.com/trycompai/comp) ![GitHub stars](https://img.shields.io/github/stars/trycompai/comp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/trycompai/comp?style=flat) - AIネイティブなコンプライアンスプラットフォーム（Vanta / Drata の代替）。SOC 2、ISO 27001、GDPR。
- [getprobo/probo](https://github.com/getprobo/probo) ![GitHub stars](https://img.shields.io/github/stars/getprobo/probo?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/getprobo/probo?style=flat) - SOC 2、GDPR、ISO 27001 向けのOSSソリューション。
- [bmarsh9/gapps](https://github.com/bmarsh9/gapps) ![GitHub stars](https://img.shields.io/github/stars/bmarsh9/gapps?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/bmarsh9/gapps?style=flat) - セキュリティコンプライアンスプラットフォーム。SOC 2、CMMC、ASVS、ISO 27001、HIPAA、NIST CSF など。
- [theopenlane/core](https://github.com/theopenlane/core) ![GitHub stars](https://img.shields.io/github/stars/theopenlane/core?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/theopenlane/core?style=flat) - SOC 2、GDPR、ISO 27001、NIST 800-53 向けのOSSコンプライアンス自動化。
- [LeeMangold/OpenGRC](https://github.com/LeeMangold/OpenGRC) ![GitHub stars](https://img.shields.io/github/stars/LeeMangold/OpenGRC?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LeeMangold/OpenGRC?style=flat) - 中小規模のセキュリティチーム向け自社ホストGRC。リスク、管理策、監査、ベンダーリスク、インシデント対応。
- [dboudreau00/Conformiti](https://github.com/dboudreau00/Conformiti) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/dboudreau00/Conformiti?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/dboudreau00/Conformiti?style=flat) - SaaS 事業者向けのセルフホスト型GRCツール。セキュリティ監査のライフサイクル全体（証跡収集、リスク、ベンダー、アクセスレビュー）を管理。SOC 2、ISO 27001、PCI DSS。Django + React。
- [UnicisTech/unicis-platform-ce](https://github.com/UnicisTech/unicis-platform-ce) ![GitHub stars](https://img.shields.io/github/stars/UnicisTech/unicis-platform-ce?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/UnicisTech/unicis-platform-ce?style=flat) - OSSのGRCプラットフォーム（Vanta / Drata の代替）。ISO 27k、GDPR、SOC 2、NIST。
- [strongdm/comply](https://github.com/strongdm/comply) ![GitHub stars](https://img.shields.io/github/stars/strongdm/comply?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2021%2F11%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/strongdm/comply?style=flat) - SOC 2 中心のコンプライアンス自動化フレームワーク（テンプレート、PDF生成）。トピックに ISO 27001 を含む。最終更新は2022年で、現在は活発に保守されていません。

## ISMS専用ツール

- [coolstartnow/isms-builder](https://github.com/coolstartnow/isms-builder) ![GitHub stars](https://img.shields.io/github/stars/coolstartnow/isms-builder?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/coolstartnow/isms-builder?style=flat) - 自社ホストのISMS。ISO 27001、NIS2、GDPR、BSI IT-Grundschutz。
- [moag1000/Little-ISMS-Helper](https://github.com/moag1000/Little-ISMS-Helper) ![GitHub stars](https://img.shields.io/github/stars/moag1000/Little-ISMS-Helper?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/moag1000/Little-ISMS-Helper?style=flat) - 複数フレームワーク（ISO 27001:2022、BSI、NIS-2、DORA、GDPR、TISAX）対応のOSS ISMS。93の附属書A管理策、リスクエンジン、改ざん検知できる監査証跡。

## テンプレートとツールキット

- [PehanIn/ISO-27001-2022-Toolkit](https://github.com/PehanIn/ISO-27001-2022-Toolkit) ![GitHub stars](https://img.shields.io/github/stars/PehanIn/ISO-27001-2022-Toolkit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/PehanIn/ISO-27001-2022-Toolkit?style=flat) - ISO 27001:2022 のツールキット。テンプレート、チェックリスト、ポリシー。
- [PeterGeelen/ISO27001](https://github.com/PeterGeelen/ISO27001) ![GitHub stars](https://img.shields.io/github/stars/PeterGeelen/ISO27001?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/PeterGeelen/ISO27001?style=flat) - ISMS導入用のテンプレートと作業文書（Excel、PowerPoint、Visio）。
- [sayu-gtss/ISO-27001-2022-Toolkit](https://github.com/sayu-gtss/ISO-27001-2022-Toolkit) ![GitHub stars](https://img.shields.io/github/stars/sayu-gtss/ISO-27001-2022-Toolkit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sayu-gtss/ISO-27001-2022-Toolkit?style=flat) - ポリシーテンプレート、リスク評価マトリクス、適用宣言書（SoA）、インシデント対応計画、監査チェックリスト。
- [Ankit-Uniyal/iso-27001-isms-toolkit](https://github.com/Ankit-Uniyal/iso-27001-isms-toolkit) ![GitHub stars](https://img.shields.io/github/stars/Ankit-Uniyal/iso-27001-isms-toolkit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Ankit-Uniyal/iso-27001-isms-toolkit?style=flat) - ギャップ評価、リスク登録簿テンプレート、全93管理策のSoA、導入ロードマップ。
- [easy-standart/iso-27001-guide](https://github.com/easy-standart/iso-27001-guide) ![GitHub stars](https://img.shields.io/github/stars/easy-standart/iso-27001-guide?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/easy-standart/iso-27001-guide?style=flat) - 実践ガイド。要求事項、附属書A管理策、チェックリスト、ISMSテンプレート。
- [ciphermichael/isms](https://github.com/ciphermichael/isms) ![GitHub stars](https://img.shields.io/github/stars/ciphermichael/isms?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ciphermichael/isms?style=flat) - 文書テンプレート付きのISO 27001導入ガイド。
- [cwu2021/ISMS](https://github.com/cwu2021/ISMS) ![GitHub stars](https://img.shields.io/github/stars/cwu2021/ISMS?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/cwu2021/ISMS?style=flat) - ISO 27001 関連のリソース。
- [umarmusman/ISO27001_Compliance_Document_Templates](https://github.com/umarmusman/ISO27001_Compliance_Document_Templates) ![GitHub stars](https://img.shields.io/github/stars/umarmusman/ISO27001_Compliance_Document_Templates?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/umarmusman/ISO27001_Compliance_Document_Templates?style=flat) - 架空のフィンテック企業向けのISO 27001:2022文書例。
- [mr-r3b00t/iso27001-sample](https://github.com/mr-r3b00t/iso27001-sample) ![GitHub stars](https://img.shields.io/github/stars/mr-r3b00t/iso27001-sample?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/mr-r3b00t/iso27001-sample?style=flat) - 架空の組織向けのISMS例（Claudeで作成）。
- [Hack23/ISMS-PUBLIC](https://github.com/Hack23/ISMS-PUBLIC) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/Hack23/ISMS-PUBLIC?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Hack23/ISMS-PUBLIC?style=flat) - 実在企業（Hack23 AB）が公開しているISMS文書一式。情報セキュリティ方針、リスク管理、事業継続、サプライヤー管理など。ISO 27001、NIST CSF、CIS Controls に対応付け。

## コンプライアンス・アズ・コード / OSCAL

- [oscal-compass/compliance-trestle](https://github.com/oscal-compass/compliance-trestle) ![GitHub stars](https://img.shields.io/github/stars/oscal-compass/compliance-trestle?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/oscal-compass/compliance-trestle?style=flat) - CIとNISTのOSCAL標準を使ったコンプライアンス・アズ・コード。
- [grcwarlock/compliance-as-code](https://github.com/grcwarlock/compliance-as-code) ![GitHub stars](https://img.shields.io/github/stars/grcwarlock/compliance-as-code?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/grcwarlock/compliance-as-code?style=flat) - コンプライアンスエンジニア向けのエージェントスキル、エージェント、参照コネクタ。SOC 2、ISO 27001、NIST 800-53。
- [sw30labs/oscal-cac-playgd](https://github.com/sw30labs/oscal-cac-playgd) ![GitHub stars](https://img.shields.io/github/stars/sw30labs/oscal-cac-playgd?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sw30labs/oscal-cac-playgd?style=flat) - OSCALをコンプライアンス・アズ・コードとして扱うCLI。ファイルの説明、修正案、LLMによる差分レビュー。

## AI・LLM・MCP

- [Sushegaad/Claude-Skills-Governance-Risk-and-Compliance](https://github.com/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance) ![GitHub stars](https://img.shields.io/github/stars/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance?style=flat) - GRC向けClaudeスキル。ISO 27001、SOC 2、GDPR、NIST CSF、ISO 42001 など。
- [GRCEngClub/claude-grc-engineering](https://github.com/GRCEngClub/claude-grc-engineering) ![GitHub stars](https://img.shields.io/github/stars/GRCEngClub/claude-grc-engineering?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/GRCEngClub/claude-grc-engineering?style=flat) - 証跡収集、SCFクロスウォーク、複数フレームワークのギャップレポート、OSCALワークフロー用のClaude Codeプラグイン。
- [better-isms/grcskills](https://github.com/better-isms/grcskills) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/better-isms/grcskills?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/better-isms/grcskills?style=flat) - ISMS Copilot によるAIエージェント向けのオープンなGRCスキル集（SKILL.md形式）。Claude Code、Codex、Cursor で利用可能。ISO 27001、ISO 42001、SOC 2、NIS2、DORA、GDPR、EU AI Act。
- [kriss-b/llm-iso27001](https://github.com/kriss-b/llm-iso27001) ![GitHub stars](https://img.shields.io/github/stars/kriss-b/llm-iso27001?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/kriss-b/llm-iso27001?style=flat) - LLMエージェントが運用する前提で設計された ISO 27001（+ 42001 + NIS2）のISMSフレームワーク。
- [Sushegaad/MCP-Server-for-ISO27001](https://github.com/Sushegaad/MCP-Server-for-ISO27001) ![GitHub stars](https://img.shields.io/github/stars/Sushegaad/MCP-Server-for-ISO27001?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Sushegaad/MCP-Server-for-ISO27001?style=flat) - ClaudeにISO 27001:2022のISMSを持たせるMCPサーバー。ギャップ評価、リスク、ポリシー、証跡、監査。ローカルの暗号化SQLiteを使用。
- [verifywise-ai/verifywise](https://github.com/verifywise-ai/verifywise) ![GitHub stars](https://img.shields.io/github/stars/verifywise-ai/verifywise?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/verifywise-ai/verifywise?style=flat) - AIガバナンスとLLM評価のプラットフォーム（EU AI Act、ISO 42001、NIST AI RMF）。

## マッピングデータ

- [microsoft/data-protection-mapping-project](https://github.com/microsoft/data-protection-mapping-project) ![GitHub stars](https://img.shields.io/github/stars/microsoft/data-protection-mapping-project?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/microsoft/data-protection-mapping-project?style=flat) - データ保護・プライバシー規制のマッピング（GDPR、ISO 27001/27002/27701 など）。**アーカイブ済み。**

## 関連リスト

- [theopenlane/awesome-compliance](https://github.com/theopenlane/awesome-compliance) ![GitHub stars](https://img.shields.io/github/stars/theopenlane/awesome-compliance?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/theopenlane/awesome-compliance?style=flat) - コンプライアンス関連のリソース、ライブラリ、ツール集。
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-requirements-system-ai?style=flat) - StrictDoc、Doorstop、AIで要求ツリー（規格の条項を要求として管理するなど）を扱う。

## 補足

- 日本語のISMSテンプレートやJIS Q 27001関連のリソースは、GitHubの検索では見つかりませんでした（2026年10月時点）。
- AI関連の多くは新しいプロジェクトです。利用前に成熟度を確認してください。

## コントリビュート

プルリクエスト歓迎です。1行に1エントリ、短い説明を付けて追加してください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
