# Case Study 01 - Laptop Storage Detection Failure

## 1. Overview

This case study documents the investigation of a laptop that
failed to detect a bootable storage device.

The laptop displayed the following error:

"Bootable device has not been detected."

The investigation focused on BIOS/UEFI configuration and
storage device detection.

## 2. Reported Symptoms

- Laptop unable to boot into Windows.
- Firmware reported that no bootable device was detected.
- System could only access BIOS/UEFI settings.
- Windows could not be loaded for further software diagnostics.

## 3. BIOS Investigation

The following settings and hardware information were inspected.

| Setting | Observed Result |
|---|---|
| SATA Controller | Enabled |
| SATA Mode Selection | AHCI |
| M.2 Port 1 | Enabled |
| M.2 Slot 1 | Not Installed |
| M.2 Slot 1 Vendor/Device ID | FFFF:FFFF |
| M.2 Port 2 | Enabled |
| M.2 Slot 2 | Not Installed |
| M.2 Slot 2 Vendor/Device ID | FFFF:FFFF |

The firmware reported both M.2 slots as not installed.

## 4. Diagnostic Findings

The BIOS could not identify a storage device through
either of the reported M.2 slots.

The SATA controller was enabled and configured for AHCI.

The findings suggest a storage detection issue, but do not
conclusively establish whether the SSD has failed.

Other possible causes include:

- Disconnected or poorly seated SSD.
- Faulty storage device.
- Faulty M.2 slot or motherboard connection.
- Firmware or controller-related issue.

## 5. Troubleshooting Performed

- Inspected BIOS/UEFI settings.
- Checked SATA controller configuration.
- Verified SATA mode selection.
- Inspected M.2 port configuration.
- Checked reported storage device identification values.
- Confirmed that Windows could not be accessed because
  no bootable storage device was detected.

## 6. Current Conclusion

The laptop was unable to detect a bootable storage device.

BIOS reported both M.2 slots as not installed, despite
the ports being enabled.

The exact hardware fault remains unconfirmed and requires
further physical inspection and independent SSD testing.

## 7. Skills Demonstrated

- BIOS and UEFI diagnostics.
- Storage controller configuration.
- SATA and AHCI concepts.
- M.2 storage detection.
- Hardware fault investigation.
- Structured troubleshooting.
- Differentiating confirmed findings from suspected causes.

## 8. Further Investigation

Potential next steps:

- Physically inspect and reseat the SSD.
- Test the SSD in a compatible external NVMe enclosure
  or another computer.
- Test with a known-working compatible SSD.
- Inspect for possible motherboard or M.2 slot faults.
