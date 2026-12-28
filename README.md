> **Important:** Run the `.exe` **as Administrator** first. Only perform the one-time setup below if it fails or does not apply on your system.

# Spoofer

**STATUS:** WORKING (SEMI-WORKING FOR SOME PEOPLE, NOT OTHERS)  
**UPDATES:** New update out to make it work more universally. (2026-12-27)

## Before You Start (First Time Only)
1. Create a Windows System Restore Point (`Win + R` -> `rstrui`).
2. Run the following commands in **Command Prompt (Administrator)**, then reboot:

```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity" /v "Enabled" /t REG_DWORD /d 0 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\CI\Config" /v "VulnerableDriverBlocklistEnable" /t REG_DWORD /d 0 /f
shutdown /r /t 0
