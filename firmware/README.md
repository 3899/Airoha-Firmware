# Firmware Directory Layout

- `fota/`: FOTA-backed earphone firmwares (primarily Tiger / 悦虎 `cc` series and other models hosted on the same FOTA service), managed and verified by `airoha_fw.py`. Organized as `<chipset>/<codename>_<model>/<version>/`.
- `other-vendors/`: Offline archive of non-Tiger, non-FOTA Airoha chipset firmwares from other solution vendors (e.g. `ACL_Aichuangli` 艾创立, `HR_Haorui_A3_Plus_SY` 豪锐). Organized as `<chipset>/<vendor>/<version>/` and not managed by the downloader script.
