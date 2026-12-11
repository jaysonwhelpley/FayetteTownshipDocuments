# Fayette Township (Juniata County, PA) — Document Index

Source: https://fayettetownship.com/
Scraped: July 27, 2026

This index catalogs everything publicly posted on the township site. Full text of the extractable meeting minutes is in the companion file `Fayette-Township-Meeting-Minutes-Archive.md`. Ordinances and a handful of recent minutes/agenda are scanned or `.odt` files with no machine-readable text — links are provided below for direct access.

---

## Ordinances (page: /ordinance/)

These are all scanned/image PDFs — no text layer via web scraping. Two have since been OCR'd from user-uploaded copies (see below); two remain link-only.

| Document | Link | Status |
|---|---|---|
| Zoning Map (2017 Revision) | https://fayettetownship.com/wp-content/uploads/2024/09/Zoning-Map-2017-Revision.pdf | Archived as-is — `Zoning-Map-2017-Revision.pdf` (it's a map image, not a text document, so no OCR attempted) |
| FATP Zoning Ordinance | https://fayettetownship.com/wp-content/uploads/2024/08/FATP-Zoning-Ordinance.pdf | **OCR'd** — see `Fayette-Zoning-Ordinance-2000-FullText.md`. The 8 dimensional/use-table pages (rotated 90° in the scan, unparseable by OCR) are manually transcribed into markdown tables in place, each with its upright source image embedded from `zoning-district-tables/` for verification |
| Fayette Township SALDO (Subdivision & Land Development Ordinance) | https://fayettetownship.com/wp-content/uploads/2024/09/Fayette-Township-SALDO.pdf | **OCR'd** — see `Fayette-SALDO-1996-FullText.md` (clean OCR throughout, no rotated tables) |
| Data Center Ordinance 4-2026 (advertised for adoption Oct 14, 2026; adopted Nov 11, 2026 per the November minutes; the site still posts this file, which has not been checked against the adopted text) | https://fayettetownship.com/wp-content/uploads/2026/11/Data-Center-Ordinance-4-2026-2.pdf | Archived as-is — `Data-Center-Ordinance-4-2026.pdf` (22-page scanned PDF, no text layer). **OCR'd** Dec 9, 2026, unproofread — see `Fayette-Data-Center-Ordinance-4-2026-FullText.md` and the searchable PDF `Data-Center-Ordinance-4-2026-ocr.pdf`. The site's link changed from `...-2026-1.pdf` to `...-2026-2.pdf`; both files are byte-identical to the archived copy (checked Dec 9, 2026) |
| Fayette Twp Solar Ordinance | https://fayettetownship.com/wp-content/uploads/2024/09/Fayette-Twp-Solar-Ordinance-1.pdf | **OCR'd** (Dec 9, 2026, unproofread) — see `Fayette-Solar-Ordinance-FullText.md` and the searchable PDF `Fayette-Solar-Ordinance-ocr.pdf` |

**Note for the land parcel project:** Zoning Ordinance (2000) and SALDO (1996) are now fully digitized and directly relevant to your 6.51-acre parcel's permitted uses, dimensional requirements, and subdivision process. The Data Center and Solar ordinances were OCR'd on Dec 9, 2026 and have not been proofread.

---

## Forms

| Document | Status |
|---|---|
| Building/Land Use Permit application (`Fayette-Land-Use-Permit-Application.pdf`) | Blank application form — user-uploaded from Fayette Township/Juniata County. It is a single phone-scanned image with no text layer (checked Dec 9, 2026), so it is not searchable or screen-reader readable and still needs OCR or a retyped version. Covers building/land use permit, driveway permit, sewage/septic, and setback fields. |
| Right-to-Know request form (`Fayette-Township-Right-to-Know-Request-Form.pdf`) | Blank 2-page standard Pennsylvania Right-to-Know Law request form, with a text layer (no OCR needed). The township site links a form from its Contact Us page: https://fayettetownship.com/wp-content/uploads/2026/02/Right-to-Know-Request-2.pdf (listed contact: Sharon Lukens). Not compared line by line against the site copy. |

---

## Agenda (page: /meetings/meetings/)

Only the current/most recent agenda is posted on the site at any given time (no historical archive page like the minutes have). As of August 2026 this repo now collects each agenda as it's posted — see [`agendas/`](agendas/) and [`agendas/README.md`](agendas/README.md).

| Document | Link | Status |
|---|---|---|
| 2026 Agenda — July 8, 2026 | https://fayettetownship.com/wp-content/uploads/2026/07/2026-Agenda-July-8-2026-2.odt | **Archived** — [`agendas/2026-07-08-Agenda.md`](agendas/2026-07-08-Agenda.md) |
| 2026 Agenda — August 12, 2026 | https://fayettetownship.com/wp-content/uploads/2026/08/2026-Agenda-August-12-2026.odt | **Archived** — [`agendas/2026-08-12-Agenda.md`](agendas/2026-08-12-Agenda.md) |
| 2026 Agenda — September 9, 2026 | https://fayettetownship.com/wp-content/uploads/2026/09/2026-Agenda-September-9-2026.odt | **Archived** — [`agendas/2026-09-09-Agenda.md`](agendas/2026-09-09-Agenda.md) |
| 2026 Agenda — October 14, 2026 | https://fayettetownship.com/wp-content/uploads/2026/11/2026-Agenda-October-14-2026.odt | **Archived** — [`agendas/2026-10-14-Agenda.md`](agendas/2026-10-14-Agenda.md) |
| 2026 Agenda — November 11, 2026 | https://fayettetownship.com/wp-content/uploads/2026/11/2026-Agenda-November-11-2026-1.odt | **Archived** — [`agendas/2026-11-11-Agenda.md`](agendas/2026-11-11-Agenda.md) |
| 2026 Agenda — December 9, 2026 | https://fayettetownship.com/wp-content/uploads/2026/12/2026-Agenda-December-9-2026.pdf | **Archived** — [`agendas/2026-12-09-Agenda.md`](agendas/2026-12-09-Agenda.md) (posted as a PDF with a text layer) |

---

## Meeting Minutes — now fully archived

All 30 meetings from June 2024 through November 11, 2026 have full text in `Fayette-Township-Meeting-Minutes-Archive.md`. The April, May (x2, duplicate), and June 2026 minutes were originally `.odt` files that couldn't be scraped from the web; they were converted from user-uploaded copies with pandoc and added to the archive.

Agendas are now captured as well — see the Agenda section above.

**Notable from the newly added minutes:** the supervisors are actively developing a **data center ordinance** (raised April 2026, ongoing discussion through June 2026, with resident concerns aired at the June meeting) — worth watching if this could affect land use policy in the township going forward.

---

## Notable items surfaced while reading the minutes (relevant to zoning/land use)

Flagging these because they bear directly on your parcel and general township land-use posture — pulled from the minutes archive, not the ordinance text itself:

- **Solar on agricultural land is currently not permitted** without a zoning ordinance amendment or a variance through the zoning hearing board. This came up twice (Apr 2025 — supervisors declined to amend the ordinance for a 24-acre ag parcel; Jul 2025 — Fulkroad solar farm inquiry told the same, must go through zoning hearing board).
- **Rezoning ag → commercial** is handled case-by-case, not by "spot zoning" — requires a formal zoning hearing board process, ~$1,000 filing fee, adjoining owner notification, hearing within 60 days. Two 2025 cases (Graybill welding shop, Shirk pallet grocery) both went this route; Shirk's was approved after a contested public hearing (Nov 2025).
- **Floodplain Management Ordinance** was in active development as of Oct 2025–Jan 2026 (township doesn't currently have one; supervisors' solicitor was drafting from a model ordinance). Worth checking current status if floodplain exposure matters for your parcel.
- **Granny Flats Ordinance** (2025-3) was adopted August 2025 — relevant if any accessory dwelling use is ever considered.
- **Sewage/septic**: new construction requires sewage planning module approval and DEP sign-off; several subdivision waivers in the minutes were conditioned on DEP approval. SALDO waivers and plan approvals are handled directly by the Board of Supervisors (not a separate planning commission) based on what's in these minutes.
- **Subdivision practice**: typical process seen repeatedly — surveyor (often Axis Surveying or Wright Surveying) presents plan, board approves waivers, then approves the plan itself, same meeting.

---

## Officer Directory

Fayette Township's supervisors, secretary, tax collector, auditors, roadmaster, zoning/permit officer, zoning hearing board, engineer, solicitor, inspection service, and constable, transcribed from Juniata County's own published directory (not the township site) — see [`Fayette-Township-Officer-Directory.md`](Fayette-Township-Officer-Directory.md), sourced from [`2026-JUNIATA-COUNTY-DIRECTORY-07.21.2026.pdf`](2026-JUNIATA-COUNTY-DIRECTORY-07.21.2026.pdf) (pages 15–16 of that document). See the disclaimer in the [README](README.md) before relying on any contact info here — it's a snapshot as of July 21, 2026.

---

## Site pages with no documents

- About Our Township — text-only, no attachments
- Contact Us — not scraped for documents (contact form/info only)
