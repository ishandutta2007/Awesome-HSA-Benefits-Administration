# Awesome-HSA-Benefits-Administration

# Top HSA Benefits Administration Ecosystem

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

## SaaS/Hosted Platforms

- **[Gusto Health Savings Accounts (HSA)](https://gusto.com)**  
  Integrated employee benefits and payroll platform automating pre-tax HSA contributions, employer matching, HDHP plan pairing, and paycheck deductions.

- **[Lively](https://livelyme.com)**  
  Modern, paperless HSA and benefits administration platform offering zero-fee individual/employer HSAs, digital receipt tracking, investment access, and HRIS integrations.

- **[HealthEquity](https://healthequity.com)**  
  Enterprise HSA, FSA, HRA, and COBRA custodian and benefits administrator providing integrated claims substantiation, investment portfolios, and employer portals.

- **[WEX Health](https://wexinc.com)**  
  Cloud benefits administration and consumer-directed healthcare (CDH) platform powering HSA, FSA, HRA, and commuter benefit accounts for employers, TPAs, and health plans.

- **[Optum Bank (Optum Financial)](https://optumbank.com)**  
  Healthcare banking and HSA custodian uniting digital expense management, qualified medical expense receipt vaults, investment tools, and UnitedHealthcare plan sync.

- **[HSA Bank (Webster Bank)](https://hsabank.com)**  
  Dedicated health account administrator managing HSAs, FSAs, and HRAs with debit card substantiation, investment options, and automated payroll file feeds.

- **[Fidelity HSA](https://fidelity.com)**  
  Custodial Health Savings Account platform combining zero-account-fee retail and workplace HSAs with full brokerage investment capabilities and bill-pay tools.

- **[Bend HSA (Webster Bank)](https://hsabank.com)**  
  AI-assisted HSA platform streamlining employer benefit administration, automated payroll contribution scheduling, and mobile expense substantiation.

- **[Further (HealthEquity)](https://healthequity.com)**  
  Health savings and spending account administrator delivering HSA, FSA, and VEBA administration with integrated claims substantiation and employer reporting.

- **[Chard Snyder (Ascensus)](https://chard-snyder.com)**  
  Employee benefit plan administrator specializing in HSA, FSA, HRA, and COBRA compliance administration, mobile receipt capture, and benefit debit cards.

## Open-Source GitHub Projects

- **[Blnk (`blnkfinance/blnk`)](https://github.com)**  
  Apache-2.0 open-source developer-first financial ledger in Go engineered for multi-balance wallets, employer/employee split HSA contributions, escrow holds, and automated reconciliation.

- **[Formance Ledger (`formancehq/ledger`)](https://github.com)**  
  Apache-2.0 programmable double-entry financial ledger featuring the Numscript DSL to model tax-advantaged contribution caps, employer seed deposits, and eligible medical reimbursements.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com)**  
  Apache-2.0 distributed financial accounting database written in Zig built for high-throughput, strictly serializable double-entry clearing and real-time balance invariants.

- **[Apache Fineract (`apache/fineract`)](https://github.com)**  
  Apache-2.0 mature open-source core banking and custodial account platform providing savings account ledgers, interest calculation, automated ACH/payout schedules, and double-entry accounting.

- **[Frappe HR (`frappe/hrms`)](https://github.com)**  
  GPL-3.0 100% open-source HR and payroll suite supporting flexible employee benefit allocations, pre-tax salary deductions, medical expense claims, and self-service reimbursement portals.

- **[PayrollEngine (`Payroll-Engine/PayrollEngine`)](https://github.com)**  
  MIT-licensed API-first framework for regulation-driven payroll and benefits deductions—enforcing annual statutory contribution limits (such as IRS HSA individual/family caps and catch-up rules) as versioned rule layers.

- **[OpenFisca (`openfisca/openfisca-core`)](https://github.com)**  
  AGPL-3.0 rules-as-code calculation engine enabling benefits and payroll teams to model pre-tax eligibility, HDHP deductible thresholds, and tax-exemption formulas as testable Python packages.

- **[openIMIS (`openimis`)](https://github.com)**  
  AGPL-3.0 open-source Health Financing and Insurance Management Information System managing policyholder enrollment, contribution ledgers, and medical claim adjudication.

- **[Odoo Community HR, Benefits & Expenses (`odoo/odoo`)](https://github.com)**  
  LGPL-3.0 modular open-source ERP and HCM platform offering employee benefit packages, pre-tax payroll deduction rules, receipt attachment claims, and double-entry accounting.

- **[Receipt Wrangler (`Receipt-Wrangler/receipt-wrangler`)](https://github.com)**  
  AGPL-3.0 self-hosted Go/React receipt management and AI OCR line-item extraction app ideal for capturing, tagging, and substantiating qualified medical expense receipts.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  
  GPL-3.0 open-source document management and Tesseract OCR archiving platform used to store audit-ready Explanation of Benefits (EOBs), pharmacy receipts, and tax forms (1099-SA / 5498-SA).

- **[PaddleOCR (`PaddlePaddle/PaddleOCR`)](https://github.com)**  
  Apache-2.0 multilingual OCR and document layout parsing toolkit used in self-hosted reimbursement engines to extract dates, provider names, and eligible medical line items from receipts.

- **[X12 EDI 834 & 835 Parsers (`topics/edi-834`)](https://github.com)**  
  Open-source Python, Node.js, and Go libraries parsing and generating ANSI X12 834 Benefit Enrollment files and X12 835 Healthcare Claim Payment/EOB messages.

- **[HAPI FHIR (`hapifhir/hapi-fhir`)](https://github.com)**  
  Apache-2.0 open-source HL7 FHIR server and Java library enabling benefits platforms to ingest structured Explanation of Benefits (EOB) and healthcare claims data from health plans.

- **[Midaz (`LerianStudio/midaz`)](https://github.com)**  
  Apache-2.0 cloud-native open-source core banking and multi-asset ledger engine built in Go and Rust for custodial sub-accounts and real-time card/ACH settlement.

- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com)**  
  Apache-2.0 open-source Rust payment switch and orchestration router connecting reimbursement portals to ACH/instant bank payout rails and reconciliation workflows.

- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  
  MIT-licensed high-performance Rust/Node/Python decision-table engine used to validate IRS Publication 502 eligible medical expense categories and MCC merchant codes in real time.

### Additional Strong Open-Source Options

- **[Moov Open-Source Financial Protocols (`moov-io/ach`, `moov-io/iso20022`)](https://github.com)** for generating NACHA ACH and ISO 20022 bank files to fund employee HSA accounts and disburse out-of-pocket medical reimbursements.
- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com)** for an AGPL-3.0 self-hosted double-entry personal finance manager adaptable for tracking individual HSA contributions, receipts, and investment growth.
- **[Docassemble (`jhpyle/docassemble`)](https://github.com)** for guided interviews generating HSA custodial agreements, beneficiary designations, and Letter of Medical Necessity (LMN) forms.
- **[NachaLibre (`topics/nacha`)](https://github.com)** for open-source generation and validation of ACH credit/debit batch files for recurring payroll HSA funding.
- **[Metabase (`metabase/metabase`)](https://github.com)** for building real-time employer benefits participation, contribution-cap utilization, and claims substantiation dashboards.
