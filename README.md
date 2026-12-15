# ISO/IEC 27001:2022 ISMS, Statement of Applicability (SoA) & TPRM Portfolio

**Author:** Ravi Puri | [LinkedIn](https://www.linkedin.com/in/ravicyberops) | [Portfolio Blog](https://ravicyberops.com)

## Overview
This repository contains audit-ready Governance, Risk, and Compliance (GRC) and Third-Party Risk Management (TPRM) artifacts designed for a hybrid Windows Server 2025 Active Directory and Microsoft Entra ID enterprise environment, aligned with **ISO/IEC 27001:2022**, **NIST CSF 2.0**, **NIST AI RMF**, and **OWASP Top 10 for LLMs**.

## Repository Contents
* **[`soa.csv`](./soa.csv)** — Complete **93-control ISO/IEC 27001:2022 Statement of Applicability (SoA)** spanning Organizational (A.5), People (A.6), Physical (A.7), and Technological (A.8) domains, including applicability justifications, implementation status, and technical control mappings (Entra ID, Conditional Access, PIM, Windows GPO).
* **[`tprm_scoring.csv`](./tprm_scoring.csv)** — **Third-Party Risk Management (TPRM) Vendor Assessment & Risk-Scoring Matrix** evaluating an AI meeting-notes SaaS vendor across SOC 2 Type II CUECs, SSO/SCIM lifecycle provisioning, sub-processor governance, and LLM training opt-out controls.

## Key Governance Highlights
* **100% Annex A Coverage:** All 93 controls evaluated with explicit inclusion/exclusion rationale and audit evidence references.
* **AI & SaaS Vendor Risk Controls:** Weighted risk-scoring methodology enforcing zero-data-retention terms and least-privilege identity integration prior to vendor onboarding.
