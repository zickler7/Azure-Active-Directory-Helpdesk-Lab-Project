# Troubleshooting Log

Faults I hit while building the lab, and how I dealt with them.

## 1. Remote Desktop error 0x704

- **Symptom:** Remote Desktop failed with error 0x704 when connecting to the VM.
- **Diagnosis:** The network security group only allowed RDP (port 3389) from my previous IP address.
- **Fix:** Updated the inbound rule to my current public IP with a /32 mask, rather than opening the port to the whole internet.
- **Status:** Resolved

## 2. Symbols typing incorrectly over Remote Desktop

- **Symptom:** Using a Mac keyboard over RDP, some symbols, including `|` and `"`, typed incorrectly.
- **Impact:** PowerShell commands using those characters could not be typed as written.
- **Workaround:** Used single quotes in place of double quotes where PowerShell allows it.
- **Status:** Partly resolved (workaround for quotes only)
