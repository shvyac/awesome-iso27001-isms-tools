# Awesome ISO 27001 ISMS Tools

English | [日本語](README.ja.md)

Curated list of open-source tools, templates and AI integrations for implementing and operating an **ISMS (Information Security Management System) based on ISO/IEC 27001**.

> **Important:** The text of ISO/IEC 27001 itself (the requirements and Annex A) is copyrighted and sold by ISO and national bodies (in Japan: JIS Q 27001 from the Japanese Standards Association). It is not legitimately available on GitHub. This list contains tools, templates and toolkits that help you implement the standard. Do not commit purchased standard text to a public repository. See [Where to Get the Standard](#where-to-get-the-standard-official-sources) for official sources.
>
> Descriptions come from each repository's GitHub description; contents and licenses were not verified. Check the license before reusing templates.
>
> ⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io).

## Contents

- [Where to Get the Standard (Official Sources)](#where-to-get-the-standard-official-sources)
- [GRC Platforms (multi-framework)](#grc-platforms-multi-framework)
- [ISMS-Specific Tools](#isms-specific-tools)
- [Templates and Toolkits](#templates-and-toolkits)
- [Compliance as Code / OSCAL](#compliance-as-code--oscal)
- [AI, LLM and MCP](#ai-llm-and-mcp)
- [Mapping Data](#mapping-data)
- [Related Lists](#related-lists)
- [Notes](#notes)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## Where to Get the Standard (Official Sources)

The requirement text must be obtained from the official publishers. URLs below were checked on 2026-10-11; prices and availability may change.

**ISO / IEC**

- [ISO/IEC 27001:2022 (ISO store page)](https://www.iso.org/standard/27001) - Edition 3 (2022-10), "Information security, cybersecurity and privacy protection — Information security management systems — Requirements". Sold here (CHF 155 for PDF + ePub when checked); the page has a "Read sample" link.
- [ISO/IEC 27001:2022/Amd 1:2024 (ISO store page)](https://www.iso.org/standard/88435.html) - Amendment 1 (2024-02), "Climate action changes". Adds to clauses 4.1 and 4.2 that the organization shall determine whether climate change is a relevant issue. Applies together with ISO/IEC 27001:2022.
- [ISO Online Browsing Platform (OBP)](https://www.iso.org/obp/ui/en/) - Free preview of parts of a standard (such as Foreword, Introduction, Scope, Normative references, Terms and definitions). The full text is a paid product. See the [OBP help article](https://help.iso.org/en/articles/376008-what-is-the-iso-online-browsing-platform-obp).

**Japan (JIS)**

- [JSA Webdesk (Japanese Standards Association)](https://webdesk.jsa.or.jp/) - Online sales of JIS, ISO, IEC and foreign standards. JIS Q 27001:2023 is the Japanese adoption of ISO/IEC 27001:2022.
- [JIS Q 27001:2023 free preview (PDF)](https://webdesk.jsa.or.jp/preview/pre_jis_q_27001_000_000_2023_j_ed10_ch.pdf) - About 7 pages: cover, committee list, table of contents, foreword and the start of the introduction. The requirement clauses (4 to 10) and Annex A are **not** included.
- [JISC JIS Search](https://www.jisc.go.jp/app/jis/general/GnrJISSearch.html) - Official JIS search by number, name or keyword. Whether JIS Q 27001 can be viewed there for free was not confirmed.
- [ISMS-AC (Information Management System Accreditation Center)](https://isms.jp/) - Accreditation body of the Japanese ISMS conformity assessment scheme. Its "基準・ガイド" (standards and guides) section links to certification criteria and guides, and to terms of use for its published documents. The contents of the individual guides were not checked.

## GRC Platforms (multi-framework)

- [intuitem/ciso-assistant-community](https://github.com/intuitem/ciso-assistant-community) ![GitHub stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/intuitem/ciso-assistant-community?style=flat) - GRC platform for risk management, compliance and audit; 200+ frameworks with control mapping, including ISO 27001. Has MCP support.
- [trycompai/comp](https://github.com/trycompai/comp) ![GitHub stars](https://img.shields.io/github/stars/trycompai/comp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/trycompai/comp?style=flat) - AI-native compliance platform (Vanta / Drata alternative); SOC 2, ISO 27001, GDPR.
- [getprobo/probo](https://github.com/getprobo/probo) ![GitHub stars](https://img.shields.io/github/stars/getprobo/probo?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/getprobo/probo?style=flat) - Open-source solutions for SOC 2, GDPR and ISO 27001.
- [bmarsh9/gapps](https://github.com/bmarsh9/gapps) ![GitHub stars](https://img.shields.io/github/stars/bmarsh9/gapps?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/bmarsh9/gapps?style=flat) - Security compliance platform: SOC 2, CMMC, ASVS, ISO 27001, HIPAA, NIST CSF and more.
- [theopenlane/core](https://github.com/theopenlane/core) ![GitHub stars](https://img.shields.io/github/stars/theopenlane/core?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/theopenlane/core?style=flat) - Open-source compliance automation for SOC 2, GDPR, ISO 27001, NIST 800-53.
- [LeeMangold/OpenGRC](https://github.com/LeeMangold/OpenGRC) ![GitHub stars](https://img.shields.io/github/stars/LeeMangold/OpenGRC?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LeeMangold/OpenGRC?style=flat) - Self-hosted GRC platform for small and mid-sized security teams: risk, controls, audits, vendor risk, incident response.
- [dboudreau00/Conformiti](https://github.com/dboudreau00/Conformiti) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/dboudreau00/Conformiti?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/dboudreau00/Conformiti?style=flat) - Self-hosted GRC tool for SaaS companies covering the whole security-audit lifecycle (evidence collection, risks, vendors, access reviews); SOC 2, ISO 27001, PCI DSS. Django + React.
- [UnicisTech/unicis-platform-ce](https://github.com/UnicisTech/unicis-platform-ce) ![GitHub stars](https://img.shields.io/github/stars/UnicisTech/unicis-platform-ce?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/UnicisTech/unicis-platform-ce?style=flat) - Open-source GRC platform (Vanta / Drata alternative); ISO 27k, GDPR, SOC 2, NIST.
- [strongdm/comply](https://github.com/strongdm/comply) ![GitHub stars](https://img.shields.io/github/stars/strongdm/comply?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2021%2F11%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/strongdm/comply?style=flat) - Compliance automation framework focused on SOC 2 (templates, PDF generation); ISO 27001 listed among its topics. Last updated in 2022; no longer actively maintained.

## ISMS-Specific Tools

- [coolstartnow/isms-builder](https://github.com/coolstartnow/isms-builder) ![GitHub stars](https://img.shields.io/github/stars/coolstartnow/isms-builder?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/coolstartnow/isms-builder?style=flat) - Self-hosted ISMS: ISO 27001, NIS2, GDPR, BSI IT-Grundschutz.
- [moag1000/Little-ISMS-Helper](https://github.com/moag1000/Little-ISMS-Helper) ![GitHub stars](https://img.shields.io/github/stars/moag1000/Little-ISMS-Helper?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/moag1000/Little-ISMS-Helper?style=flat) - Open-source ISMS for multi-framework compliance (ISO 27001:2022, BSI, NIS-2, DORA, GDPR, TISAX): 93 Annex A controls, risk engine, tamper-evident audit trail.

## Templates and Toolkits

- [PehanIn/ISO-27001-2022-Toolkit](https://github.com/PehanIn/ISO-27001-2022-Toolkit) ![GitHub stars](https://img.shields.io/github/stars/PehanIn/ISO-27001-2022-Toolkit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/PehanIn/ISO-27001-2022-Toolkit?style=flat) - ISO 27001:2022 toolkit: templates, checklists and policies.
- [PeterGeelen/ISO27001](https://github.com/PeterGeelen/ISO27001) ![GitHub stars](https://img.shields.io/github/stars/PeterGeelen/ISO27001?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/PeterGeelen/ISO27001?style=flat) - Templates and working documents for implementing an ISMS (Excel, PowerPoint, Visio).
- [sayu-gtss/ISO-27001-2022-Toolkit](https://github.com/sayu-gtss/ISO-27001-2022-Toolkit) ![GitHub stars](https://img.shields.io/github/stars/sayu-gtss/ISO-27001-2022-Toolkit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sayu-gtss/ISO-27001-2022-Toolkit?style=flat) - Policy templates, risk assessment matrices, Statement of Applicability, incident response plans, audit checklists.
- [Ankit-Uniyal/iso-27001-isms-toolkit](https://github.com/Ankit-Uniyal/iso-27001-isms-toolkit) ![GitHub stars](https://img.shields.io/github/stars/Ankit-Uniyal/iso-27001-isms-toolkit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Ankit-Uniyal/iso-27001-isms-toolkit?style=flat) - Gap assessment, risk register templates, SoA with all 93 controls, implementation roadmap.
- [easy-standart/iso-27001-guide](https://github.com/easy-standart/iso-27001-guide) ![GitHub stars](https://img.shields.io/github/stars/easy-standart/iso-27001-guide?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/easy-standart/iso-27001-guide?style=flat) - Practical guide: requirements, Annex A controls, checklist, ISMS templates.
- [ciphermichael/isms](https://github.com/ciphermichael/isms) ![GitHub stars](https://img.shields.io/github/stars/ciphermichael/isms?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ciphermichael/isms?style=flat) - ISO 27001 implementation guide with document templates.
- [cwu2021/ISMS](https://github.com/cwu2021/ISMS) ![GitHub stars](https://img.shields.io/github/stars/cwu2021/ISMS?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/cwu2021/ISMS?style=flat) - ISO 27001 related resources.
- [umarmusman/ISO27001_Compliance_Document_Templates](https://github.com/umarmusman/ISO27001_Compliance_Document_Templates) ![GitHub stars](https://img.shields.io/github/stars/umarmusman/ISO27001_Compliance_Document_Templates?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/umarmusman/ISO27001_Compliance_Document_Templates?style=flat) - Example ISO 27001:2022 documents for a fictional FinTech company.
- [mr-r3b00t/iso27001-sample](https://github.com/mr-r3b00t/iso27001-sample) ![GitHub stars](https://img.shields.io/github/stars/mr-r3b00t/iso27001-sample?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/mr-r3b00t/iso27001-sample?style=flat) - Example ISMS for a fictitious organisation, created with Claude.
- [Hack23/ISMS-PUBLIC](https://github.com/Hack23/ISMS-PUBLIC) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/Hack23/ISMS-PUBLIC?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Hack23/ISMS-PUBLIC?style=flat) - Complete ISMS documentation published by a real company (Hack23 AB): information security policy, risk management, business continuity, supplier management, mapped to ISO 27001, NIST CSF and CIS Controls.

## Compliance as Code / OSCAL

- [oscal-compass/compliance-trestle](https://github.com/oscal-compass/compliance-trestle) ![GitHub stars](https://img.shields.io/github/stars/oscal-compass/compliance-trestle?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/oscal-compass/compliance-trestle?style=flat) - Compliance as code using CI and NIST's OSCAL standard.
- [grcwarlock/compliance-as-code](https://github.com/grcwarlock/compliance-as-code) ![GitHub stars](https://img.shields.io/github/stars/grcwarlock/compliance-as-code?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/grcwarlock/compliance-as-code?style=flat) - Agent skills, agents and reference connectors for compliance engineers: SOC 2, ISO 27001, NIST 800-53.
- [sw30labs/oscal-cac-playgd](https://github.com/sw30labs/oscal-cac-playgd) ![GitHub stars](https://img.shields.io/github/stars/sw30labs/oscal-cac-playgd?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sw30labs/oscal-cac-playgd?style=flat) - CLI that treats OSCAL as compliance-as-code: explain files, suggest remediation, review diffs with an LLM.

## AI, LLM and MCP

- [Sushegaad/Claude-Skills-Governance-Risk-and-Compliance](https://github.com/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance) ![GitHub stars](https://img.shields.io/github/stars/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance?style=flat) - Claude Skills for GRC: ISO 27001, SOC 2, GDPR, NIST CSF, ISO 42001 and more.
- [GRCEngClub/claude-grc-engineering](https://github.com/GRCEngClub/claude-grc-engineering) ![GitHub stars](https://img.shields.io/github/stars/GRCEngClub/claude-grc-engineering?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/GRCEngClub/claude-grc-engineering?style=flat) - Claude Code plugins for evidence collection, SCF crosswalks, multi-framework gap reports, OSCAL workflows.
- [better-isms/grcskills](https://github.com/better-isms/grcskills) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/better-isms/grcskills?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/better-isms/grcskills?style=flat) - Open GRC skills (SKILL.md) for AI agents by ISMS Copilot; works with Claude Code, Codex and Cursor. ISO 27001, ISO 42001, SOC 2, NIS2, DORA, GDPR, EU AI Act.
- [kriss-b/llm-iso27001](https://github.com/kriss-b/llm-iso27001) ![GitHub stars](https://img.shields.io/github/stars/kriss-b/llm-iso27001?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/kriss-b/llm-iso27001?style=flat) - ISO 27001 (+ 42001 + NIS2) ISMS framework designed to be operated by LLM agents.
- [Sushegaad/MCP-Server-for-ISO27001](https://github.com/Sushegaad/MCP-Server-for-ISO27001) ![GitHub stars](https://img.shields.io/github/stars/Sushegaad/MCP-Server-for-ISO27001?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Sushegaad/MCP-Server-for-ISO27001?style=flat) - MCP server giving Claude an ISO 27001:2022 ISMS: gap assessments, risks, policies, evidence, audits, backed by a local encrypted SQLite database.
- [verifywise-ai/verifywise](https://github.com/verifywise-ai/verifywise) ![GitHub stars](https://img.shields.io/github/stars/verifywise-ai/verifywise?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/verifywise-ai/verifywise?style=flat) - AI governance and LLM evaluation platform (EU AI Act, ISO 42001, NIST AI RMF).

## Mapping Data

- [microsoft/data-protection-mapping-project](https://github.com/microsoft/data-protection-mapping-project) ![GitHub stars](https://img.shields.io/github/stars/microsoft/data-protection-mapping-project?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/microsoft/data-protection-mapping-project?style=flat) - Open-source data protection / privacy regulatory mapping (GDPR, ISO 27001/27002/27701, and others). **Archived.**

## Related Lists

- [theopenlane/awesome-compliance](https://github.com/theopenlane/awesome-compliance) ![GitHub stars](https://img.shields.io/github/stars/theopenlane/awesome-compliance?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/theopenlane/awesome-compliance?style=flat) - Awesome compliance resources, libraries and tooling.
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-requirements-system-ai?style=flat) - Manage requirement trees (e.g. standard clauses as requirements) with StrictDoc, Doorstop and AI.

## Notes

- No Japanese-language ISMS templates or JIS Q 27001 resources were found in GitHub searches (October 2026).
- Many AI-related entries are young projects; check maturity before relying on them.

## Contributing

Pull requests are welcome. Add one entry per line with a short description.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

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
