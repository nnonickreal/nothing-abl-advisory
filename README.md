# Undocumented privileged commands in Nothing OS ABL

- **CVE:** Pending
- **Vendor:** Nothing Technology Limited
- **Affected versions:** All versions prior to the November 2026 security update (Nothing OS 5.0)
- **Severity:** Medium

A vulnerability in the ABL on Nothing / CMF devices allows an attacker with physical access to execute undocumented privileged commands. This allows an attacker to manipulate the system’s security policies (for example, to change the SELinux enforcement mode) and to alter permanent device settings, including regional settings.

## Affected components
This issue resides in proprietary OEM extensions added by Nothing to their ABL builds (not upstream AOSP, Qualcomm, or MediaTek code) and affects devices running Nothing OS regardless of the underlying chipset.

## PoC / Details
In accordance with the vulnerability disclosure procedure agreed upon with Nothing Technology Limited, the technical details and PoC in this advisory are not disclosed.
