# M-Shift Engineering Tuning Studio downloads

Windows tuning and diagnostics for MSS65 DME and SMG III TCU, including MSHFT Ultra.
This repository hosts downloads only, not proprietary application source.

## Download v18.0.2

[Windows installer — v18.0.2](https://github.com/DrBeniki/mshift-engineering-tuning-studio-releases/releases/download/v18.0.2/MShiftEngineeringTuningStudioSetup_v18.0.2.exe)

[Release notes and SHA-256 file](https://github.com/DrBeniki/mshift-engineering-tuning-studio-releases/releases/tag/v18.0.2)

This installer is unsigned. Windows may display an unknown-publisher warning.
Verify the downloaded file against the release checksum before running it.
Studio checks for newer releases at startup. From v18.0.2, choose Info → Check for Updates → Update Studio to download, verify, install and restart after confirmation. Previous releases remain available for rollback.

## Licences

- Basic DME features are free.
- Premium and Ultra are distinct, VIN-bound products. Current plans and pricing are available at
  [M-Shift Engineering](https://www.mshiftengineering.com/).
- Ultra includes SMG III TCU tuning. VIN assignment happens when connected to the
  DME; do not manually enter a VIN to obtain an entitlement.
- Initial activation and Ultra access provisioning require internet. Subsequent
  Ultra installation/tuning works offline for that Windows account and release.
  Another computer/account or content release requires provisioning again.

The installer includes the separate GPL DME helper, its corresponding source,
licences and diagnostics resources. No additional helper download is required.

For controlled motorsport/off-road use. Keep stable power and a compatible
K+DCAN cable connected throughout any flash. Installing Studio alone does not
flash the DME. Never interrupt a flash to install a software update.
