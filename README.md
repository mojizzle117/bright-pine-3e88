# Coupon Lab — December 8 cumulative update

Update `coupon-lab-office-full-20261202-r2` to
`coupon-lab-office-20261208-daily-best-r1` for Daily Reporting and Best but lost.
You can update directly from December 2 full R2; intermediate patches are unnecessary.

Start with [START_HERE.txt](START_HERE.txt). It explains the candidate copy,
installation, internal checks and rollback. This repository contains the text
copy/paste route. All files are small enough to open individually on GitHub.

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

Keep [FILES.txt](FILES.txt) for the install inventory and
[GPT51_MAINTENANCE.txt](GPT51_MAINTENANCE.txt) for later edits with the approved
GPT-5.1 assistant at work. [VERIFIED.txt](VERIFIED.txt) records the local synthetic
checks; office reconciliation is still required. [SHA256SUMS.txt](SHA256SUMS.txt)
covers this published text handoff.

This update preserves `coupon_lab/storage.py`, private settings, connection code
and local mappings. If a file being replaced has a local edit, the updater names
the conflict and stops before writing; follow step 6 of the guide.
