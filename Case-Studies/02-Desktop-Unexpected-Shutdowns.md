# Case Study 02 - Desktop PC Unexpected Shutdowns and Restarts

## 1. Overview

This case study documents the investigation of a Windows 11 desktop PC experiencing unexpected shutdowns and restarts.

The investigation involved Windows Event Viewer, hardware diagnostics, memory testing, power supply replacement, BIOS testing and motherboard replacement.

The objective was to identify the likely source of the instability through a structured troubleshooting process.

## 2. Reported Symptoms

The desktop experienced sudden shutdowns and restarts.

The issue occurred under different conditions, including:

- During periods of low system load.
- Shortly after startup.
- During MemTest86 testing.
- While the computer was sitting in BIOS.
- During normal Windows operation.

The problem became increasingly frequent.

## 3. System Configuration

| Component | Configuration |
|---|---|
| Operating System | Windows 11 |
| Motherboard | ASUS ROG Strix X670E-F Gaming WiFi |
| Graphics Card | XFX Radeon RX 7600 XT |
| Original PSU | Corsair RM750x |
| Replacement PSU | Installed during troubleshooting |
| RAM Configuration | Two modules in slots A2 and B2 |
| Storage | Internal SSD |

Note: The original motherboard was subsequently replaced.

## 4. Windows Event Log Investigation

Windows Event Viewer was used to investigate unexpected shutdowns.

The following event was identified:

| Event Detail | Result |
|---|---|
| Event ID | 41 |
| Source | Kernel-Power |
| Task Category | 63 |
| BugcheckCode | 0 |
| Bugcheck Parameters | All 0 |

No corresponding minidump files were generated.

No WHEA-Logger errors were identified during the investigation.

Other incidental events were observed, including Bad_module_info and Dell.coreservices.client entries, but no confirmed causal relationship was established.

### Interpretation

Kernel-Power Event ID 41 indicates that Windows detected an unexpected shutdown or restart.

It does not independently identify the underlying cause.

The absence of a recorded bugcheck code and minidump meant that a conventional Windows crash dump was not available for further analysis.

## 5. Initial Troubleshooting

### Power Supply Investigation

The original Corsair RM750x PSU was approximately six years old.

The power supply was replaced to investigate whether power delivery was responsible for the unexpected shutdowns.

The graphics card was connected using two separate PCIe power cables.

### Power Supply and Mains Connection Testing

Additional tests included:

- Connecting the computer directly to a wall power outlet.
- Removing the extension block and associated power arrangement.
- Testing with the replacement PSU.

The shutdown issue continued.

This reduced the likelihood that the original PSU or extension arrangement was the sole cause.

## 6. Memory Diagnostics

MemTest86 was used to investigate possible RAM faults.

Testing included:

- Testing individual memory modules.
- Testing both memory modules together.
- Checking the RAM installed in slots A2 and B2.

The completed tests reported zero memory errors.

Although this reduced the likelihood of a straightforward RAM fault, it did not independently eliminate every possible memory-controller or motherboard-related issue.

## 7. BIOS and Hardware Investigation

The system was also monitored while sitting in BIOS.

Unexpected shutdowns continued even when Windows was not running.

This was an important diagnostic finding because it suggested that the problem was not necessarily caused by the Windows operating system or installed software.

Memory configuration and BIOS settings were also investigated, including EXPO-related settings.

EXPO was ultimately left disabled following the motherboard replacement.

## 8. Windows System File Checks

Windows servicing and system file integrity were investigated using:

DISM /Online /Cleanup-Image /RestoreHealth

The DISM operation completed successfully.

A further scan was performed using:

sfc /scannow

Windows reported that no integrity violations were found.

These results did not identify a Windows system file problem that explained the shutdowns.

## 9. Motherboard Replacement

After the PSU replacement, memory testing, BIOS investigation and Windows integrity checks had failed to resolve the issue, the motherboard was replaced.

Following replacement:

- The system completed its initial BIOS startup.
- An fTPM/PSP NV corruption prompt appeared during the first boot and was handled by resetting the TPM-related data.
- The BIOS clock was corrected.
- The system remained stable during approximately 60 minutes of BIOS and idle testing.
- CPU and motherboard temperatures remained below 35°C during the initial checks.
- The system subsequently completed several hours of use with a Cubase project.

AMD chipset drivers version 8.11.26.148 were also installed successfully.

## 10. Final Outcome

Following the motherboard replacement, the unexpected shutdowns stopped during the reported monitoring period.

At the last reported update on 12 December 2026, the computer had remained stable for almost a week, with EXPO disabled.

The investigation therefore identified the motherboard replacement as the change associated with restoring system stability.

However, the exact underlying hardware fault was not independently isolated or conclusively proven.

## 11. Troubleshooting Methodology

The investigation involved a process of elimination:

1. Investigated Windows Event Viewer.
2. Checked for bugcheck codes, minidumps and WHEA errors.
3. Tested alternative power arrangements.
4. Replaced the original PSU.
5. Tested RAM modules using MemTest86.
6. Investigated BIOS settings and system behaviour.
7. Tested system stability outside Windows.
8. Ran DISM and SFC integrity checks.
9. Replaced the motherboard.
10. Monitored system stability following the hardware replacement.

## 12. Skills Demonstrated

- Windows Event Viewer diagnostics.
- Kernel-Power event investigation.
- Understanding Windows bugchecks and minidumps.
- Hardware fault isolation.
- Power supply troubleshooting.
- RAM diagnostics using MemTest86.
- BIOS and UEFI investigation.
- Windows DISM and SFC utilities.
- Motherboard replacement.
- Post-repair stability testing.
- Technical troubleshooting documentation.

## 13. Further Learning

This investigation provided practical experience in distinguishing between operating system issues and potential hardware instability.

It also reinforced the importance of testing components systematically and verifying system stability following hardware replacement.
