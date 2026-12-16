# Convert NIST NCP CCE lists to various formats

Site available at [https://konstruktoid.github.io/cce-web/](https://konstruktoid.github.io/cce-web/).

> **Note**
>
> This repository is not in any way affiliated with NIST.
> It's just made for the sake of convenience.

`python3 cce_download_export.py`

```py
CCE_URL = "https://csrc.nist.gov/CSRC/media/Projects/national-vulnerability-database/documents/CCE"
CCE_FILE = "cce-COMBINED-5.20250915.xlsx"
CCE_SHA256 = "ffa66954667f68611ade8038c1af8b089b8f249bb8a76efa31d0841a9b9cdd81"
```

## Coverage

The lists are converted from one NIST file, `CCE_FILE` above. NIST publishes newer releases on
[ncp.nist.gov/cce](https://ncp.nist.gov/cce), and this repository does not pick them up automatically.
Release 5.20251209 is newer than the one used here.

- The newest RHEL list is `rhel8`, which NIST last updated in October 2020.
- There are no lists for RHEL 9, RHEL 10, Debian or Ubuntu.

Do not use `rhel8` values as a baseline for RHEL 10 or AlmaLinux 10. Some differ from the DISA
RHEL 10 STIG V1R3:

| Setting | `rhel8` list | RHEL 10 STIG V1R3 |
| --- | --- | --- |
| Maximum password age | 60 days (CCE-80647-1) | 180 days (RHEL-10-600100) |
| Minimum character classes | 3 (CCE-82046-4) | 4 (RHEL-10-600300) |

[ComplianceAsCode/content](https://github.com/ComplianceAsCode/content) has CCE identifiers for
RHEL 9 and RHEL 10 in its rules.

## Updating to a new NIST release

1. Set `CCE_FILE` in `cce_download_export.py` to the new file name.
2. Download the file from NIST, and set `CCE_SHA256` to the output of `sha256sum`.
3. Set `CCE_FILE` and `CCE_SHA256` at the top of this README to the same values.
4. Run `python3 cce_download_export.py`, and review the changes before committing them.
5. Update the coverage text here and in `cce_download_export.py` if the available lists changed.

The checksum detects a file that changed after the checksum was set. It does not prove that the
first download was genuine.
