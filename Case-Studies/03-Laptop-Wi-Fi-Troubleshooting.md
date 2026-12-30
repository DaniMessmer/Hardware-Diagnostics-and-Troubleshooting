# 03 – Laptop Wi-Fi Connectivity Troubleshooting

## 1. Incident Overview

**Device:** Acer laptop  
**Operating System:** Windows 11  
**Issue:** Wi-Fi connectivity failure

A user reported that their laptop could no longer connect to Wi-Fi. The Windows network connectivity icon displayed a globe rather than the usual Wi-Fi symbol.

The objective was to identify the cause of the connectivity failure and restore wireless network functionality.

## 2. Initial Investigation

The following diagnostic checks were carried out:

- Inspected the Windows network status.
- Opened Device Manager to investigate the wireless network adapter.
- Identified the Intel Wireless-AC 9560 160 MHz network adapter.
- Observed a yellow warning symbol next to the wireless adapter.
- Identified Device Manager Error Code 43.

Error Code 43 indicated that Windows had stopped the device because it had reported a problem.

This suggested a potential driver or device-related issue.

## 3. Diagnostic Testing

Command Prompt was used to investigate network connectivity.

A ping test was performed, returning the following error:

`Transmit failed. General failure.`

This indicated that the laptop was experiencing a local network connectivity problem rather than simply failing to reach an external website.

Combined with the Device Manager warning, this helped narrow the investigation towards the wireless network adapter.

## 4. Troubleshooting Process

As the laptop had no working Wi-Fi connection, downloading and installing the driver directly on the affected device was not possible.

An alternative method was used:

1. Accessed the laptop manufacturer's support website using another internet-connected device.
2. Located and downloaded the appropriate wireless network driver for the Acer laptop.
3. Saved the downloaded driver installation file to a USB drive.
4. Connected the USB drive to the affected laptop.
5. Transferred and installed the wireless driver locally.
6. Tested the wireless connection following installation.

## 5. Resolution and Outcome

Following installation of the manufacturer's wireless network driver, Wi-Fi connectivity was successfully restored.

The laptop was returned to working order, and the user was able to connect to a wireless network again.

**Final outcome:** Resolved successfully without requiring an alternative internet connection on the affected laptop.

## 6. Skills Demonstrated

- Windows 11 troubleshooting.
- Device Manager diagnostics.
- Wireless network adapter investigation.
- Identifying and understanding Device Manager Error Code 43.
- Command Prompt and basic network diagnostics.
- Manufacturer driver identification and installation.
- USB-based driver deployment.
- Troubleshooting devices without internet connectivity.
- Testing and verifying successful resolution.

## 7. Key Learning Outcomes

This incident provided practical experience investigating and resolving a Windows wireless connectivity failure.

It reinforced the importance of checking hardware and driver status in Device Manager when investigating network connectivity problems.

It also demonstrated the ability to work around connectivity limitations by obtaining manufacturer drivers on a separate device and transferring them using removable storage.

This approach is useful in IT support environments where devices may have limited or no internet access and require manual driver installation.

## 8. Relevance to IT Support

This incident demonstrates practical first-line IT support skills, including structured troubleshooting, identifying potential driver-related problems, sourcing manufacturer-approved software, and restoring endpoint functionality.

It also highlights the importance of adapting troubleshooting methods when the affected device cannot access the internet.
