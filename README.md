# Motorcycle manufacturer codes (WMI)

The first three characters of a motorcycle's VIN are its World Manufacturer Identifier (WMI). This data set lists every
three-character WMI that the U.S. National Highway Traffic Safety Administration (NHTSA) records for motorcycles in its
vPIC database, with the company the code is registered to and its country, plus the brands checked by motoeth.com.

- **Files here:** [`motorcycle-wmi.csv`](motorcycle-wmi.csv) (CSV, UTF-8, RFC 4180) · [`motorcycle-wmi.json`](motorcycle-wmi.json) (JSON, same rows with the source and the reading date)
- **Latest version:** https://motoeth.com/datasets/motorcycle-wmi.csv · https://motoeth.com/datasets/motorcycle-wmi.json — this repository is a copy
- **Browse:** https://motoeth.com/motorcycle-wmi-codes/ (the same list as a web page, in 12 languages)
- **Source:** NHTSA vPIC, https://vpic.nhtsa.dot.gov/api/vehicles/GetWMIsForManufacturer/?vehicleType=Motorcycle&format=json
- **Updated:** the reading date is in the JSON file (`read`).
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — reuse freely, with a link to https://motoeth.com/.

## Columns

| Column | Meaning |
| --- | --- |
| `wmi` | VIN positions 1–3 |
| `manufacturer` | Company the code is registered to, as vPIC writes it |
| `country` | Country as vPIC writes it; empty when vPIC gives none |
| `available_to_public` | Date vPIC made the code public |
| `vpic_id` | vPIC record number |
| `brands` | Brands motoeth.com reads from the code, separated by `; ` — several when official documents show the code on motorcycles of several brands; empty when not checked |
| `brand_sources` | Official documents behind `brands` (NHTSA vPIC DecodeWMI, a manufacturer's manual, a government vehicle register), separated by spaces |

## What is left out

Under 49 CFR 565.15(a), a 9 in position 3 means a low-volume manufacturer (fewer than 1,000 vehicles of a given type a
year), identified with VIN positions 12–14 as well. Those six-character codes of small builders are not in this file.

vPIC only knows the motorcycles declared for the U.S. market. A code missing here may still be valid elsewhere: a missing
code is unknown, not wrong.

## How to cite

> Motorcycle manufacturer codes (WMI), motoeth.com, from NHTSA vPIC. https://motoeth.com/datasets/motorcycle-wmi.csv

The same codes power the free VIN reader at https://motoeth.com/vin-check/.
