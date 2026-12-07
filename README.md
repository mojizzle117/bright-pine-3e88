# Coupon Lab — December 8 cumulative update r2

Update directly from `coupon-lab-office-full-20261202-r2` or the previous
`coupon-lab-office-20261208-daily-best-r1` to
`coupon-lab-office-20261208-daily-best-r2` for Daily Reporting and Best but lost.
Earlier December 8 Daily Reporting patches are also supported.

Start with [START_HERE.txt](START_HERE.txt) for the candidate copy, installation,
internal checks and rollback. This repository contains the text copy/paste route.

1. Create one **new, empty transfer folder**, separate from your app folder.
2. Open each file below. Click **Raw**, select all its text and copy it.
   In a plain-text editor, save it as **UTF-8** with the exact filename shown.
   Show filename extensions so you do not accidentally add another `.txt`.
   Save all **18 files** in that same folder. Keep every part separate.
3. Follow [START_HERE.txt](START_HERE.txt) to check and apply the update to a
   stopped candidate app copy. Run `UPDATE.py.txt` directly with Python;
   do not rename it, combine the parts or paste them into the terminal.

| Copy file | Copy file | Copy file |
| --- | --- | --- |
| [UPDATE.py.txt](UPDATE.py.txt) | [PART_001.txt](PART_001.txt) | [PART_002.txt](PART_002.txt) |
| [PART_003.txt](PART_003.txt) | [PART_004.txt](PART_004.txt) | [PART_005.txt](PART_005.txt) |
| [PART_006.txt](PART_006.txt) | [PART_007.txt](PART_007.txt) | [PART_008.txt](PART_008.txt) |
| [PART_009.txt](PART_009.txt) | [PART_010.txt](PART_010.txt) | [PART_011.txt](PART_011.txt) |
| [PART_012.txt](PART_012.txt) | [PART_013.txt](PART_013.txt) | [PART_014.txt](PART_014.txt) |
| [PART_015.txt](PART_015.txt) | [PART_016.txt](PART_016.txt) | [PART_017.txt](PART_017.txt) |

The updater checks for missing parts and verifies the reconstructed archive
automatically. No separate ZIP download or manual checksum calculation is needed.

Past dates now read both eFlow and Voiceflow from SLD. A saved day adds its active
saved manual records. Load SLD history adds up to 20 earlier business days per
click for the session's trends and YTD. From combined r1, this historical change
requires no fresh monthly preparation; follow the guide for the December 2 path.

`Manual` is a flow profile: by default, Voiceflow uses products whose
`SLD_PRODUCT.USER_PROFILE_NAME` equals `Manual`. Product originator is read
separately from `SLD_PRODUCT.ORIGINATOR`. A manual entry is something you or a
colleague type into Daily Reporting.

Historical trade coverage needs internal review. The default query selects
products with `INITIAL_FIXING` in the selected day and a returned
`SLD_PRODUCT.STATE` of `ACTIVE` or `ISSUING`. A product's current state may differ
from its fixing-day state, so an older product that has since matured can be
omitted. Read [TRADED_STATES_GUIDE.txt](TRADED_STATES_GUIDE.txt) when reviewing
which product states should count as trades.

Keep [FILES.txt](FILES.txt) for the install inventory and
[GPT51_MAINTENANCE.txt](GPT51_MAINTENANCE.txt) for later edits with the approved
GPT-5.1 assistant at work. [VERIFIED.txt](VERIFIED.txt) records the local synthetic
checks; office reconciliation is still required. [SHA256SUMS.txt](SHA256SUMS.txt)
covers this published text handoff.

If a file being replaced has a local edit, the updater names the conflict and
stops before writing; follow step 6 of the guide. Private settings, connection
configuration and local mappings stay with the candidate app copy.
