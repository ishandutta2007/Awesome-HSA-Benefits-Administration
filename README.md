![Awesome HSA Benefits Administration Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🏥 Awesome-HSA-Benefits-Administration

## 💊 Top HSA Benefits Administration Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Health Savings Accounts (HSA), Pre-Tax Payroll Contributions, Medical Expense Receipt Substantiation, EDI 834 Benefits Feeds & Double-Entry Custodial Ledgers*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **HSA (Health Savings Account) Benefits Administration**. These systems manage tax-advantaged health savings and reimbursement accounts—automating employer/employee pre-tax payroll contributions, IRS statutory annual limit validation, eligible medical expense receipt OCR and substantiation, EDI 834 carrier/custodian enrollment feeds, and double-entry custodial account ledgers.



**Examples** include Gusto Health Savings Accounts (HSA), Lively, HealthEquity, WEX Health, Optum Bank, HSA Bank, Fidelity HSA, Bend HSA (Webster Bank), Further (HealthEquity), and Chard Snyder (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for double-entry custodial & multi-account financial ledgers (`TigerBeetle`, `Blnk`, `Formance Ledger`, `Apache Fineract`, `Midaz`), open-source HR benefits & payroll deduction engines (`Frappe HR`, `Odoo Community HR`, `PayrollEngine`, `OpenFisca`), medical expense receipt OCR & substantiation tools (`Paperless-ngx`, `Receipt Wrangler`, `PaddleOCR`), and X12 EDI 834 / FHIR healthcare interoperability toolkits (`HAPI FHIR`, `LinuxForHealth`) — ideal for fintech engineers, HR benefits architects, TPA builders, and open-source contributors.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The U.S. Health Savings Account (HSA) market has grown to **nearly $192 billion in total assets across 42.6 million accounts** (with over $100 billion in investment assets), projected to exceed $234 billion as HSAs shift from simple spending accounts to long-term healthcare investment vehicles. While the broader ecosystem is **moderately fragmented** across hundreds of banks, credit unions, and third-party administrators (HHI ~1,409), **capital is heavily concentrated**—the top 5 HSA custodians control roughly **75% of total industry assets**, driven by enterprise scale, M&A consolidation, and integrated payroll/benefits platforms.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Optum Bank (Optum Financial)](https://optumbank.com)** | Healthcare banking and HSA custodian uniting digital expense management, qualified medical expense receipt vaults, investment tools, and UnitedHealthcare plan sync. | $2.75–$3.00/mo maintenance fee (+ 0.03%/mo investment fee, capped at $10/mo) | $0/mo when maintaining $3,000–$5,000 minimum cash balance (or employer-sponsored) | ~$270.6B annual revenue (Optum segment; UnitedHealth Group $447.6B) |
| **[Fidelity HSA](https://fidelity.com)** | Custodial Health Savings Account platform combining zero-account-fee retail and workplace HSAs with full brokerage investment capabilities and bill-pay tools. | $0/mo individual; Fidelity Go 0.35%/yr ($25k+); Employer NetBenefits up to $48/yr | Free forever for self-directed individual HSA ($0/mo, $0 min) & Fidelity Go under $25,000 | $37.7B annual revenue ($7.1T+ AUM) |
| **[HSA Bank (Webster Bank)](https://hsabank.com)** | Dedicated health account administrator managing HSAs, FSAs, and HRAs with debit card substantiation, investment options, and automated payroll file feeds. | $2.25–$3.00/mo below balance threshold (+ $1.50–$2.00/mo paper statements) | $0/mo maintenance fee when maintaining minimum average daily cash balance (e.g., $3,000–$5,000) or employer-sponsored | ~$12.9B market cap / ~$4.4B–$4.5B revenue (Webster Financial) |
| **[Bend HSA (Webster Bank)](https://hsabank.com)** | AI-assisted HSA platform streamlining employer benefit administration, automated payroll contribution scheduling, and mobile expense substantiation. | $2.50–$3.00/mo individual or employer-sponsored PEPM | $0/mo when maintaining minimum cash balance or employer-sponsored | ~$12.9B market cap / ~$4.4B–$4.5B revenue (Webster Financial) |
| **[Gusto Health Savings Accounts (HSA)](https://gusto.com)** | Integrated employee benefits and payroll platform automating pre-tax HSA contributions, employer matching, HDHP plan pairing, and paycheck deductions. | Simple plan: $49/mo + $6/person/mo (HSA administration included) | No free-forever tier; 1-month free trial (setup free until first payroll run) | ~$9.3B–$9.5B valuation (>$1B annual revenue) |
| **[HealthEquity](https://healthequity.com)** | Enterprise HSA, FSA, HRA, and COBRA custodian and benefits administrator providing integrated claims substantiation, investment portfolios, and employer portals. | $2.50–$3.95/mo individual (+ 0.03%/mo investment fee, capped at $10/mo) | $0/mo when maintaining $2,000–$2,500 cash balance or employer-sponsored | ~$8.15B market cap (~$1.39B TTM revenue) |
| **[Further (HealthEquity)](https://healthequity.com)** | Health savings and spending account administrator delivering HSA, FSA, and VEBA administration with integrated claims substantiation and employer reporting. | $2.50–$3.95/mo individual (+ 0.03%/mo investment fee, capped at $10/mo) | $0/mo when maintaining $2,000–$2,500 cash balance or employer-sponsored | ~$8.15B market cap (~$1.39B TTM revenue, HealthEquity) |
| **[WEX Health](https://wexinc.com)** | Cloud benefits administration and consumer-directed healthcare (CDH) platform powering HSA, FSA, HRA, and commuter benefit accounts for employers, TPAs, and health plans. | $2.50–$3.00/mo administrative fee (+ 0.25%/yr mutual fund custodial fee) | $0/mo when maintaining $3,000+ cash balance or employer-sponsored | ~$5.8B market cap (~$2.88B TTM revenue, WEX Inc.) |
| **[Chard Snyder (Ascensus)](https://chard-snyder.com)** | Employee benefit plan administrator specializing in HSA, FSA, HRA, and COBRA compliance administration, mobile receipt capture, and benefit debit cards. | Employer-sponsored PEPM; ~$2.50–$3.00/mo for standalone direct accounts | $0/mo for active employer-sponsored group HSA plans (online statements & debit card included) | ~$4.2B valuation (~$800M+ revenue, Ascensus) |
| **[Lively](https://livelyme.com)** | Modern, paperless HSA and benefits administration platform offering zero-fee individual/employer HSAs, digital receipt tracking, investment access, and HRIS integrations. | $0/mo individual ($24/yr Schwab brokerage if <$3,000 cash, or 0.50%/yr Devenir); Employer PEPM paid | Free forever for individuals & families ($0/mo maintenance, $0 opening, free debit card) | ~$106M reported private valuation (>$120M raised; >$2B HSA AUM) |



## 🔓 Open-Source GitHub Projects

- **[PaddleOCR (`PaddlePaddle/PaddleOCR`)](https://github.com/PaddlePaddle/PaddleOCR)** [![GitHub_Stars](https://img.shields.io/github/stars/PaddlePaddle/PaddleOCR?style=social&color=white)](https://github.com/PaddlePaddle/PaddleOCR/stargazers)  
  Apache-2.0 multilingual OCR and document layout parsing toolkit used in self-hosted reimbursement engines to extract dates, provider names, and eligible medical line items from receipts.

- **[Odoo Community HR, Benefits & Expenses (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  LGPL-3.0 modular open-source ERP and HCM platform offering employee benefit packages, pre-tax payroll deduction rules, receipt attachment claims, and double-entry accounting.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com/paperless-ngx/paperless-ngx)** [![GitHub_Stars](https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white)](https://github.com/paperless-ngx/paperless-ngx/stargazers)  
  GPL-3.0 open-source document management and Tesseract OCR archiving platform used to store audit-ready Explanation of Benefits (EOBs), pharmacy receipts, and tax forms (1099-SA / 5498-SA).

- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  Apache-2.0 open-source Rust payment switch and orchestration router connecting reimbursement portals to ACH/instant bank payout rails and reconciliation workflows.

- **[Actual Budget (`actualbudget/actual`)](https://github.com/actualbudget/actual)** [![GitHub_Stars](https://img.shields.io/github/stars/actualbudget/actual?style=social&color=white)](https://github.com/actualbudget/actual/stargazers)  
  MIT-licensed local-first personal finance and envelope budgeting system adaptable for tracking HSA contribution caps, medical expense categories, and long-term reimbursement logs.

- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com/firefly-iii/firefly-iii)** [![GitHub_Stars](https://img.shields.io/github/stars/firefly-iii/firefly-iii?style=social&color=white)](https://github.com/firefly-iii/firefly-iii/stargazers)  
  AGPL-3.0 self-hosted double-entry personal finance manager adaptable for tracking individual HSA contributions, receipts, and investment growth.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com/tigerbeetle/tigerbeetle)** [![GitHub_Stars](https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white)](https://github.com/tigerbeetle/tigerbeetle/stargazers)  
  Apache-2.0 distributed financial accounting database written in Zig built for high-throughput, strictly serializable double-entry clearing and real-time balance invariants.

- **[Akaunting (`akaunting/akaunting`)](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  GPL-3.0 open-source online accounting software supporting double-entry ledgers, expense tracking, and vendor/provider reimbursement workflows.

- **[Frappe HR (`frappe/hrms`)](https://github.com/frappe/hrms)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers)  
  GPL-3.0 100% open-source HR and payroll suite supporting flexible employee benefit allocations, pre-tax salary deductions, medical expense claims, and self-service reimbursement portals.

- **[Medplum (`medplum/medplum`)](https://github.com/medplum/medplum)** [![GitHub_Stars](https://img.shields.io/github/stars/medplum/medplum?style=social&color=white)](https://github.com/medplum/medplum/stargazers)  
  Apache-2.0 developer-first healthcare platform and FHIR server for ingesting structured clinical, EOB, and claims data needed for automated medical expense substantiation.

- **[Apache Fineract (`apache/fineract`)](https://github.com/apache/fineract)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/fineract?style=social&color=white)](https://github.com/apache/fineract/stargazers)  
  Apache-2.0 mature open-source core banking and custodial account platform providing savings account ledgers, interest calculation, automated ACH/payout schedules, and double-entry accounting.

- **[HAPI FHIR (`hapifhir/hapi-fhir`)](https://github.com/hapifhir/hapi-fhir)** [![GitHub_Stars](https://img.shields.io/github/stars/hapifhir/hapi-fhir?style=social&color=white)](https://github.com/hapifhir/hapi-fhir/stargazers)  
  Apache-2.0 open-source HL7 FHIR server and Java library enabling benefits platforms to ingest structured Explanation of Benefits (EOB) and healthcare claims data from health plans.

- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com/gorules/zen)** [![GitHub_Stars](https://img.shields.io/github/stars/gorules/zen?style=social&color=white)](https://github.com/gorules/zen/stargazers)  
  MIT-licensed high-performance Rust/Node/Python decision-table engine used to validate IRS Publication 502 eligible medical expense categories and MCC merchant codes in real time.

- **[Formance Ledger (`formancehq/ledger`)](https://github.com/formancehq/ledger)** [![GitHub_Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers)  
  Apache-2.0 programmable double-entry financial ledger featuring the Numscript DSL to model tax-advantaged contribution caps, employer seed deposits, and eligible medical reimbursements.

- **[Blnk (`blnkfinance/blnk`)](https://github.com/blnkfinance/blnk)** [![GitHub_Stars](https://img.shields.io/github/stars/blnkfinance/blnk?style=social&color=white)](https://github.com/blnkfinance/blnk/stargazers)  
  Apache-2.0 open-source developer-first financial ledger in Go engineered for multi-balance wallets, employer/employee split HSA contributions, escrow holds, and automated reconciliation.

- **[Receipt Wrangler (`Receipt-Wrangler/receipt-wrangler`)](https://github.com/Receipt-Wrangler/receipt-wrangler)** [![GitHub_Stars](https://img.shields.io/github/stars/Receipt-Wrangler/receipt-wrangler?style=social&color=white)](https://github.com/Receipt-Wrangler/receipt-wrangler/stargazers)  
  AGPL-3.0 self-hosted Go/React receipt management and AI OCR line-item extraction app ideal for capturing, tagging, and substantiating qualified medical expense receipts.

- **[OpenFisca (`openfisca/openfisca-core`)](https://github.com/openfisca/openfisca-core)** [![GitHub_Stars](https://img.shields.io/github/stars/openfisca/openfisca-core?style=social&color=white)](https://github.com/openfisca/openfisca-core/stargazers)  
  AGPL-3.0 rules-as-code calculation engine enabling benefits and payroll teams to model pre-tax eligibility, HDHP deductible thresholds, and tax-exemption formulas as testable Python packages.

- **[PayrollEngine (`Payroll-Engine/PayrollEngine`)](https://github.com/Payroll-Engine/PayrollEngine)** [![GitHub_Stars](https://img.shields.io/github/stars/Payroll-Engine/PayrollEngine?style=social&color=white)](https://github.com/Payroll-Engine/PayrollEngine/stargazers)  
  MIT-licensed API-first framework for regulation-driven payroll and benefits deductions—enforcing annual statutory contribution limits (such as IRS HSA individual/family caps and catch-up rules) as versioned rule layers.



### Additional Strong Open-Source Options



- **[Moov Open-Source Financial Protocols (`moov-io/ach`, `moov-io/iso20022`)](https://github.com)** for generating NACHA ACH and ISO 20022 bank files to fund employee HSA accounts and disburse out-of-pocket medical reimbursements.

- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com)** for an AGPL-3.0 self-hosted double-entry personal finance manager adaptable for tracking individual HSA contributions, receipts, and investment growth.

- **[Docassemble (`jhpyle/docassemble`)](https://github.com)** for guided interviews generating HSA custodial agreements, beneficiary designations, and Letter of Medical Necessity (LMN) forms.

- **[NachaLibre (`topics/nacha`)](https://github.com)** for open-source generation and validation of ACH credit/debit batch files for recurring payroll HSA funding.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** for building real-time employer benefits participation, contribution-cap utilization, and claims substantiation dashboards.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-HSA-Benefits-Administration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-HSA-Benefits-Administration&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-HSA-Benefits-Administration**! If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your network

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-HSA-Benefits-Administration&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-HSA-Benefits-Administration_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-HSA-Benefits-Administration_growth.svg">
  </picture>
</a>
