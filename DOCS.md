# WMAROS — Technical Documentation

WMAROS is the ALRI OPERATING SYSTEM (AROS) Windows optimization project. It ships two editions:
**Ultra**, a clean-install image built from a customized Windows base, and **Lite**, an in-place
playbook that applies the same tuning to an existing Windows installation.

- **Organization:** ALRI Operating System (AROS), a division of ALRI Development
- **Parent group:** ALRI GROUP
- **License:** ARGLFU (free use, no modification, original distribution only)
- **Supported bases:** Windows 10 22H2 and Windows 11 25H2 for Ultra; Windows 10 1809–22H2 and
  Windows 11 21H2–25H2 for Lite

## Repository layout

| Path | Purpose |
| :--- | :--- |
| `source/wmaros10u/` | Windows 10 Ultra assets: `autounattend.xml`, the NTLite preset and the ISO source pointer. |
| `source/wmaros11u/` | Windows 11 Ultra assets: `autounattend.xml`, the NTLite preset and the ISO source pointer. |
| `source/playbook/` | Lite playbook: `playbook.conf`, `Configuration/custom.yml` and the executables it invokes. |
| `source/playbook/Executables/` | PowerShell, batch and registry helpers used by the playbook. |
| `INSTALLATION.md` | End-user installation guide for both editions. |
| `LICENSE` | ARGLFU license text. |

The `.iso.url` files are pointers to the official base images. The actual ISO and the generated
release archives are published from the repository releases page, not committed.

## Ultra edition

Ultra is a clean install. The build takes an official Windows 10 or Windows 11 image, applies the
NTLite preset (`wmaros10u-V0.1.xml` or `wmaros11u-V0.1.xml`) and injects `autounattend.xml` so the
installation runs unattended.

1. Download the matching ISO listed in the edition folder.
2. Flash it with Rufus using GPT/UEFI.
3. Boot from the USB device and format the destination drive.
4. Let the automated setup finish; command prompts are expected and must not be closed.
5. Apply the post-install optimization package from the releases page.

## Lite edition

Lite applies the playbook to an existing installation and preserves personal files. It requires
Windows Defender and third-party antivirus to be temporarily disabled; the playbook declares this
in `playbook.conf` under `Requirements`.

The entry point is `AME Beta.exe` with `WMAROS.apbx`. The playbook then:

- removes bundled applications and background services that are not part of the target profile;
- applies privacy, telemetry and taskbar/Explorer registry policies;
- installs the WMAROS wallpaper and OEM information;
- runs cleanup and health scripts (`CLEANUP.ps1`, `UPDHEALTH.bat`);
- may reboot several times while applying changes.

`Configuration/custom.yml` is the authoritative list of actions. Review it before running the
playbook on a production machine, and keep a system restore point or image backup.

## Editions and requirements

| Edition | Install type | Data preserved | Base |
| :--- | :--- | :--- | :--- |
| Ultra | Clean install | No | Windows 10 22H2 / Windows 11 25H2 |
| Lite | In-place playbook | Yes | Windows 10 1809–22H2, Windows 11 21H2–25H2 |

Minimum practical requirements: 8 GB USB drive for Ultra, an activated Windows installation for
Lite, and a local administrator account. A local account avoids cloud sync conflicts during the
playbook run.

## Verification and support

- Release archives and the optimization package are published on the GitHub releases page.
- Check the published SHA-256 before running any downloaded executable.
- Report issues through the repository issue tracker or the official Discord community.

## License

WMAROS is distributed under **ARGLFU — ALRI GROUP LICENSE FREE USE**. You may use and redistribute
the original work, but you may not modify or adapt it without prior authorization. See `LICENSE`
and the ALRI GROUP license repository for the binding text.
