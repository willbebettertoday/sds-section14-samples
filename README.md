# Safety data sheet samples: section 14 as fields

Three made-up safety data sheets (SDS) and, for each, its fields as a CSV: the transport information of section 14
item by item, plus the product name, the H-, P- and EUH-statements and the flash and boiling point. Every name, address
and product here is invented. No real company's sheet is in this repository.

| Sheet | What it tests | Fields |
|---|---|---|
| [sheets/sds_01_flammable_liquid.pdf](sheets/sds_01_flammable_liquid.pdf) | a flammable liquid, UN 1993, class 3, packing group II | [results/sds_01_flammable_liquid.csv](results/sds_01_flammable_liquid.csv) |
| [sheets/sds_02_corrosive_marine.pdf](sheets/sds_02_corrosive_marine.pdf) | a corrosive liquid that is also a marine pollutant | [results/sds_02_corrosive_marine.csv](results/sds_02_corrosive_marine.csv) |
| [sheets/sds_03_not_regulated.pdf](sheets/sds_03_not_regulated.pdf) | a product not regulated for transport | [results/sds_03_not_regulated.csv](results/sds_03_not_regulated.csv) |

The CSV files are the answer key for each sheet (the values the sheet prints, with their page), in the field layout
of FreightParse's SDS check: one line per field, `section, box, item, field, value, page`. A field the sheet does not
print is a line with an empty value, so a gap shows at once.

None of the three sheets has a section 3 (composition), so ingredient names and CAS numbers are not tested here.

## What section 14 must contain

Section 14 of a safety data sheet gives seven items, or says why one does not apply (Annex II to Regulation (EC)
No 1907/2006 as replaced by Regulation (EU) 2020/878):

1. 14.1 UN number or ID number
2. 14.2 UN proper shipping name
3. 14.3 Transport hazard class(es)
4. 14.4 Packing group
5. 14.5 Environmental hazards
6. 14.6 Special precautions for user
7. 14.7 Maritime transport in bulk according to IMO instruments

## Check your own sheet

Upload a sheet (PDF or photo) at <https://freightparse.com/en/sds-dangerous-goods/>: each item it prints comes back
with its page, and a CSV file. Three checks a day are free. The check issues no dangerous goods declaration: the
shipper is responsible for the classification, so check every value against the sheet.

## Licence

The sheets and CSV files in this repository are made up for testing and may be used freely (CC0 1.0).
