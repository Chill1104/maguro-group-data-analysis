# Maguro group revenue analysis

Excel analysis of a SET-listed Japanese restaurant group, built from public data.

## What this project does
- Collects and organizes revenue by brand and quarter (2020-2026), branch counts and branch opening dates.
- Calculates **revenue per branch**, weighted by the number of days each branch was open.
- Studies how revenue per branch changes after a new brand launches, using three brands: Hitori Shabu, Tonkatsu Aoki and CouCou.

## Main finding
For all three brands studied, revenue per branch was high in the first quarters, fell quickly, then settled at a lower level:

- **Hitori Shabu:** about 29.6 in Q1/2023 (first quarter with quarterly data), falling to about 9-10 from 2025.
- **Tonkatsu Aoki:** about 15.9 in the first full quarter, falling to about 6-6.5.
- **CouCou:** about 10.8 in the launch quarter, falling to about 5.5-9 afterwards.

(Units: THB million per branch per quarter.)

<img width="852" height="388" alt="Hitori Shabu revenue per branch chart" src="https://github.com/user-attachments/assets/e62ed6d2-8c98-4578-ad4a-750686f7797d" />

<img width="855" height="388" alt="Tonkatsu Aoki revenue per branch chart" src="https://github.com/user-attachments/assets/ceeeb254-1163-4377-8561-38fc079567a6" />

<img width="855" height="387" alt="CouCou revenue per branch chart" src="https://github.com/user-attachments/assets/38a24f88-8b22-41ed-b538-a17ec8807a6e" />

## How the brands were chosen
- The brand was open for at least one full year (Bincho, Kawamiya and Ippe Koppe are excluded).
- Quarterly data is available from (or close to) launch (MAGURO and SSAMTHING TOGETHER are excluded because their early data is missing).

## Method
Revenue per branch = quarterly brand revenue / average number of branches open in that quarter (weighted by days open).

## Data sources
Public SET filings, company presentations and restaurants' Facebook pages. Some branch opening dates are approximate.

## Limitations
- Only three brands from one company, so the result is not a general rule.
- The charts show brand averages, not individual branches.
- The first quarter for Tonkatsu Aoki and CouCou covers only a few days (opened in Dec 2024).
- Seasonality, promotions and the economy are not controlled for.

## Files
- `maguro_breakdown.xlsx`: the full workbook

## Disclaimer
This is an independent educational project with no affiliation with the company. It is not investment advice.
