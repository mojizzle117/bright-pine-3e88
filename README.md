# Coupon Lab — December 9 combined TEST patch

Updates the installed **December 8 public r2** with the current Daily
Reporting and Best but lost changes. Start with [START_HERE.txt](START_HERE.txt).

1. Make one **new empty transfer folder**.
2. Open each of the **19 files** below, click **Raw**, copy all text,
   and save as UTF-8 with its exact filename. Keep every part separate.
3. Follow the guide to check/apply/recheck on a stopped app copy.

| Copy file | Copy file | Copy file |
| --- | --- | --- |
| [UPDATE.py.txt](UPDATE.py.txt) | [PART_001.txt](PART_001.txt) | [PART_002.txt](PART_002.txt) |
| [PART_003.txt](PART_003.txt) | [PART_004.txt](PART_004.txt) | [PART_005.txt](PART_005.txt) |
| [PART_006.txt](PART_006.txt) | [PART_007.txt](PART_007.txt) | [PART_008.txt](PART_008.txt) |
| [PART_009.txt](PART_009.txt) | [PART_010.txt](PART_010.txt) | [PART_011.txt](PART_011.txt) |
| [PART_012.txt](PART_012.txt) | [PART_013.txt](PART_013.txt) | [PART_014.txt](PART_014.txt) |
| [PART_015.txt](PART_015.txt) | [PART_016.txt](PART_016.txt) | [PART_017.txt](PART_017.txt) |
| [PART_018.txt](PART_018.txt) |  |  |

No ZIP download, concatenation or manual checksum calculation is needed.
Each file is small enough to open separately on GitHub. Use a new folder
rather than mixing these parts with an older transfer.

The update includes product-based Daily counts and flow breakdowns, the FX
toggle, signed Voiceflow PnL, the 22-column fixing-day table and the combined
Best but lost formatting, pricing-gap charts and Booking Center filter.

**Office product links:** set `daily_reporting.product_url_template` locally
using [OFFICE_LINKS.txt](OFFICE_LINKS.txt). Both link locations use that field.
This public variant contains no internal SLD hostname. The app runs with
unavailable links until the office template is set.

Keep [TRADED_STATES_GUIDE.txt](TRADED_STATES_GUIDE.txt) for the centralized
`ACTIVE`/`ISSUING`/`EXPIRED` rule and [GPT51_MAINTENANCE.txt](GPT51_MAINTENANCE.txt)
for later office changes. [FILES.txt](FILES.txt) lists targets;
[VERIFIED.txt](VERIFIED.txt) records synthetic checks and remaining office
acceptance. [SHA256SUMS.txt](SHA256SUMS.txt) covers the published text files.

Settings, adapters, mappings and stored data are preserved. A local edit
to a source target stops the updater and requires the guide's merge steps.
