# AI Bookkeeping Specialist

Small business owners typically discover a bookkeeping problem in one of two ways: a CPA finds it months later during tax prep, or the IRS finds it during an audit. By then, the deduction is disallowed, the penalty has accrued, and there's nothing left to do but pay it. AI Bookkeeping Specialist closes that gap by reviewing every transaction the moment it's imported, not months later.

Every line item is checked simultaneously against three independent compliance standards — IRS substantiation rules, GAAP capitalization thresholds, and UNICAP inventory rules — and returned with a plain-English verdict and the exact code section behind it. The goal isn't to replace a CPA; it's to make sure nothing reaches their desk that would have triggered a notice.

The entire system runs locally. Financial data never leaves the machine it's imported on, and every ledger entry is hashed for tamper-evidence.

## Key capabilities

- Simultaneous multi-agent review of every transaction on import
- IRS §274 receipt substantiation and deductibility checks
- GAAP ASC 360 capitalization threshold flagging
- UNICAP §263A inventory/production cost adjustment estimates
- Plain-English verdicts (Cleared / Flagged / Capitalize?) with cited code sections and confidence scores
- Schedule C/E worksheet pre-fill for CPA handoff
- Tamper-evident local ledger, zero cloud sync

## Stack

Python, Streamlit, Ollama (local LLM)

---

Source code is private. Read-only access available to hiring teams and partners on request: moustaphaleye.diop@gmail.com
