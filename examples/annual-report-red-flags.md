> Test run on a real public document with skill version c6eb72a. The skill was improved after this run, using the gaps listed at the end. Figures are as read by AI and spot-checked; check each one against the cited page before you use it.

# Annual Report Red-Flag Reader: Titan Company Ltd, Annual Report 2025-26

Source used: titan_ar_fy26.txt (text version of the official Annual Report 2025-26 from https://www.titancompany.in/investors/annual-reports, 472 PDF pages)
Skill version: commit c6eb72a

**Page convention.** "p. n" is the printed page number of the annual report. In this file, printed page = PDF page − 2 (checked on 28 pages). Example: AR FY26 p. 373 = PDF p. 375.
**Basis.** Consolidated figures, unless a line says "standalone". One report only (FY26 and FY25). More years of reports would help. The report also has a 5-year standalone table (p. 467-468), used below only where marked.
**What I read.** Consolidated auditor's report in full, with CARO and IFC annexures (p. 361-371). Standalone CARO and audit-trail paragraph (p. 272-277). Consolidated balance sheet, P&L and cash flow (p. 372-376). Notes on gold on loan, other income, other expenses, contingent liabilities, related parties, business combination, exceptional item (consolidated). Standalone notes on contingent liabilities, related parties and exceptional item. Board's Report parts: director and KMP changes, RPT, pay ratios (p. 121-135). Corporate Governance Report parts: auditor fees, non-compliance (p. 204, 207).
**What I did not read.** Corporate overview (p. 1-105), Notice of AGM, MD&A, BRSR, most of the Corporate Governance Report, standalone primary statements, standalone KAM detail, AOC-1, and most notes (tax, leases, financial instruments, segment detail). Nothing in this review fills those gaps from memory.

## 1. Red flags

| Flag | What we found | Page | Why it matters |
|---|---|---|---|
| Cash flow from operations rests on gold loans | CFO ₹5,590 crore in FY26 vs PAT ₹5,073 crore; FY25 CFO was −₹541 crore vs PAT ₹3,337 crore. "Increase in gold on loan" added ₹7,304 crore (FY26) and ₹2,468 crore (FY25) inside CFO. Without it, CFO would be −₹1,714 crore (FY26) and −₹3,009 crore (FY25) (calculated: 5,590 − 7,304; −541 − 2,468). | p. 373, 375 | Profit is not yet turning into cash on its own; inventory growth (₹11,592 crore in FY26) is funded by gold borrowed from banks. Needs a check. |
| Gold on loan doubled and sits outside "borrowings" | Gold on loan ₹16,070 crore vs ₹7,810 crore (+105.8%, calculated); ₹15,518 crore unsecured; interest 1.58%-5.50%; 180-day credit. | p. 372, 422 | It behaves like debt. Net debt is ₹7,212 crore without it and ₹23,282 crore with it (calculated, see section 3). |
| Inventory growing faster than sales | Inventory ₹42,743 crore vs ₹28,184 crore (+51.7%); revenue +44.9% (calculated). Inventory days 221.9 vs 216.8 (calculated, inputs in section 3). Part is the Damas purchase (₹2,080 crore of inventory acquired, p. 461). | p. 372, 373, 461 | Only two consolidated years, so "up each year" cannot be tested. Standalone inventory ÷ revenue days (proxy, calculated, p. 467-468): 171.5, 142.6, 130.7, 163.2, 164.6 for FY22-FY26: up the last two years, not each year. |
| Disputed tax dues far above contingent liabilities | Standalone CARO lists disputed dues not deposited of ₹1,058 crore (calculated sum of the table), incl. GST ₹437 crore (High Court) and ₹282 crore (appellate). Standalone contingent liabilities are ₹177 crore, of which GST ₹9 crore. | p. 275, 334 | Needs a check. Both can be correct: contingent liabilities list only demands the company judges "possible"; CARO lists every disputed demand, including ones judged remote. Still ₹1,058 crore is 5.2% of standalone net worth (calculated: 1,058 ÷ 20,487, p. 467). |
| CARO remarks in two subsidiaries | Consolidated CARO: Titan Commodity Trading Ltd has an unfavourable remark under clause 3(xix) (ability to meet liabilities); CaratLane Trading Pvt Ltd under 3(iii)(c) and 3(iii)(d) (loan repayment schedule and overdue loans). The remarks themselves are not reproduced. CARO for Green Infra Wind Power Theni Ltd was not issued by the report date. | p. 369 | Titan (standalone) had ₹185 crore receivable from Titan Commodity Trading at year end (FY25 ₹241 crore) (p. 345). Needs a check of the subsidiary CARO text. |
| Audit-trail (edit log) gaps | Auditor: proper books kept "except for" audit-trail matters. GL/AR/AP audit trail preserved only from 01-May-2025; billing-interface log enabled from 01-Jul-2025 and changes to the log setting could not be checked; one service-organisation software could not be commented on. Same exceptions in standalone report. | p. 366-368; p. 272 | A legal-compliance gap in record keeping, not an opinion qualification. Needs a check that it is fixed in FY27. |
| Date in the audit-trail paragraph | One subsidiary's audit trail is stated as enabled "from 2 September 2025 to 31 March 2025". | p. 368 | End date is before start date. Needs a check; most likely 31-Mar-2026 was meant. |
| Five subsidiaries unaudited | Financial information of five subsidiaries (total assets ₹2,684 crore, revenue ₹2,150 crore, before consolidation adjustments) not audited by anyone; management-certified. Auditor says not material; opinion not modified. | p. 365-366 | 2.5% of revenue (calculated: 2,150 ÷ 87,584) relies on management figures. |
| Damas acquisition: large judgement areas | 67% of Damas LLC bought for ₹1,191 crore; put option on the other 33% booked as liability ₹1,668 crore; total consideration ₹2,859 crore; provisional goodwill ₹599 crore; brand ₹763 crore. Damas lost ₹41 crore on ₹555 crore revenue since acquisition. Key audit matter. | p. 361-364, 461-462 | The ₹1,668 crore put liability is debt-like but not in borrowings; non-current other financial liabilities rose from ₹6 crore to ₹1,876 crore (p. 372). Goodwill is provisional. |
| Loan figures differ between CARO and RPT note | Standalone CARO: loans to subsidiaries ₹1,556 crore given, ₹584 crore outstanding. Standalone RPT note: loans given ₹1,552 crore, loan receivable ₹595 crore (calculated: 690 + 812 + 50; 403 + 142 + 50). | p. 274; p. 345-346 | Needs a check. Both can be correct: CARO may use a different date rate for foreign-currency loans, or include interest/rounding differently. |
| Large "miscellaneous expenses" with no detail | ₹1,459 crore (FY25 ₹1,135 crore), 23.4% of other expenses and 1.67% of revenue (calculated). Miscellaneous income ₹120 crore vs ₹26 crore, only a one-line description. | p. 427, 429 | The biggest single line in other expenses after selling and advertising has no breakdown. |
| Royalty to promoter | Royalty to Tata Sons ₹129 crore vs ₹90 crore (+43.3%, calculated); 2.5% of PAT, 0.15% of revenue (calculated). Standalone ₹113 crore. | p. 446; p. 344 | Brand fee to a promoter; grew in line with revenue. Small, but worth tracking. |
| Receivable from KMP | "Others – KMP" outstanding receivable ₹13 crore (FY25 ₹0 crore), not explained. | p. 447 | Needs a check: could be a label or text-extraction issue; the PDF page should be read. |

Checked and not flagged: auditor opinion unmodified, no emphasis of matter, no going-concern wording (p. 361, 364); IFC opinion unmodified (p. 371); no auditor resignation (p. 277); no accounting-policy or depreciation change found in the parts read (only new Ind AS amendments with "no significant impact", p. 398); contingent liabilities ₹179 crore = 1.1% of net worth (calculated: 179 ÷ 15,703), below the 20% test (p. 434, 372); no independent director resigned (one, Ms Sindhu Gangadharan, completed her term on 08-Jun-2025); CFO unchanged. Promoter pledge: Not given in the document.

Governance changes to note (not flags): Managing Director changed on 01-Jan-2026 (Mr C K Venkataraman retired, Mr Ajoy Chawla appointed) (p. 129). Tata Sons nominee Mr P B Balaji resigned 20-Aug-2025; TIDCO replaced its nominee (new Chairperson Ms Sandhya Sharma, 04-Jan-2026) and withdrew Mr Arun Roy effective 22-Jun-2026 (p. 128, 135). Exceptional item ₹101 crore for the new Labour Codes (p. 373, 465). CaratLane has a pending FEMA show-cause notice from the Enforcement Directorate (2022), under interim stay; no provision made (p. 435).

## 2. Green signs
1. Clean audit opinions on accounts and internal financial controls, with no emphasis of matter (p. 361, 371).
2. Receivable days fell to 3.8 from 6.4 (calculated: 916 ÷ 87,584 × 365; 1,068 ÷ 60,456 × 365) (p. 372, 373).
3. Non-audit fees to the auditor are low: ₹67.5 lakh of ₹640.23 lakh total, 11.7% of fees excluding reimbursements (calculated: 26 + 41.5; 67.5 ÷ 576.5) (p. 207).

## 3. The business in one line, and key numbers
Titan sells jewellery (90.4% of segment revenue: ₹79,660 crore of ₹88,136 crore, calculated, p. 431), watches, eyewear and other lifestyle products in India and, since Jan-2026, in the Gulf through Damas.

| ₹ crore (consolidated) | FY26 | FY25 | Page |
|---|---|---|---|
| Revenue from operations | 87,584 | 60,456 | p. 373 |
| PAT | 5,073 | 3,337 | p. 373 |
| CFO | 5,590 | (541) | p. 375 |
| Total borrowings (non-current + current) | 11,378 | 10,286 | p. 372, 376 |
| Cash + other bank balances + current investments | 4,166 | 2,921 | p. 372 |
| **Net debt (calculated, excl. leases and gold on loan)** | **7,212** | **7,365** | calculated |
| Net debt incl. gold on loan (calculated) | 23,282 | 15,175 | calculated |
| Lease liabilities (not in net debt) | 3,173 | 2,681 | p. 372 |

Inputs: borrowings 93 + 11,285 (FY25: 595 + 9,691); liquid 873 + 1,044 + 2,249 (FY25: 407 + 1,177 + 1,337); gold on loan 16,070 (FY25: 7,810). Non-current investments ₹1,105 crore left out as not clearly liquid. Inventory days (calculated): 42,743 ÷ (69,212 + 11,031 − 9,936) × 365 = 221.9; FY25 28,184 ÷ (47,708 + 7,563 − 7,815) × 365 = 216.8.

## 4. Questions for management
1. Without the ₹7,304 crore rise in gold on loan, operating cash flow was negative in both years. What share of inventory do you plan to fund with gold loans, and what happens to cash flow if banks shorten the 180-day credit?
2. The standalone CARO lists ₹1,058 crore of disputed tax dues, incl. ₹719 crore of GST, but contingent liabilities show ₹177 crore. Which demands do you treat as remote, and why?
3. What are the unfavourable CARO remarks at Titan Commodity Trading (3(xix)) and CaratLane (3(iii)(c)/(d)), and are the audit-trail gaps closed for FY27?

## 5. Disclaimer
Educational review of public documents, not investment advice or a research recommendation.

---

## Test verdict

**Pass with gaps.**

Gaps:
- Only one report, so "2+ years" and "each year" tests use two consolidated years; a standalone 5-year table was used as a proxy.
- Promoter pledge not in the document (expected; skill says so).
- Subsidiary CARO remark text is not in the annual report; flagged as a question only.
- Related-party revenue lines (Tata Electronics group entities, p. 445) are scrambled in the text version (one "166" not tied to a clear name); not used. Read the PDF page to confirm.
- Segment (p. 431) and Ind AS amendment (p. 398) pages were found by search but are not in the spot-check table.
- Text-extraction order is jumbled on some tables (cash flow investing lines, p. 375); only totals were used.

### Spot check (cited page re-opened in the text file)

| Figure | Cited | Found on page | Result |
|---|---|---|---|
| Revenue ₹87,584 crore (FY25 60,456) | p. 373 | PDF 375 = p. 373 | match |
| CFO ₹5,590 crore (FY25 −541) | p. 375 | PDF 377 = p. 375 | match |
| Gold on loan ₹16,070 crore (FY25 7,810) | p. 372, 422 | PDF 374, 424 | match |
| Contingent liabilities ₹179 crore consolidated / ₹177 crore standalone | p. 434 / 334 | PDF 436 / 336 | match |
| Royalty to Tata Sons ₹129 crore (standalone ₹113 crore) | p. 446 / 344 | PDF 448 / 346 | match |
| Miscellaneous expenses ₹1,459 crore | p. 429 | PDF 431 | match |
| Auditor fees total ₹640.23 lakh | p. 207 | PDF 209 | match |
| CARO loans to subsidiaries outstanding ₹584 crore | p. 274 | PDF 276 | match |
| Put option liability ₹1,668 crore | p. 461 | PDF 463 | match |
| Audit trail "2 September 2025 … 31 March 2025" | p. 368 | PDF 370 | match |
| Inventory ₹42,743 crore; trade receivables ₹916 crore | p. 372 | PDF 374 | match |
| KMP receivable ₹13 crore | p. 447 | PDF 449 | match |

Calculated figures recomputed with python3: CFO ex gold loans, net debt (both bases), receivable and inventory days, disputed-dues sum (1,058.01), royalty ratios, fee split, loan sums (1,552; 595), growth rates. All as stated.
