# Server Settings
## 1. Disable User Account Control (UAC)
User Account Control (UAC) is a Windows security feature that helps prevent unauthorized changes to the operating system.
For certain controlled environments (such as test servers, automation setups, or lab environments), UAC may be disabled to:
   * Avoid permission prompts during automation
   * Simplify administrative scripting
   * Enable uninterrupted execution of background processes
_⚠️ _**Important**_: Disabling UAC reduces system security. This should only be done in secure, non-production, or controlled environments._

**PowerShell Commands**
Run the following commands in an elevated PowerShell session (Run as Administrator):
   _Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name "EnableLUA" -Value 0_
   _Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name "ConsentPromptBehaviorAdmin" -Value 0_
   _Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name "PromptOnSecureDesktop" -Value 0_
   _Restart-Computer_
   <img width="1004" height="272" alt="image" src="https://github.com/user-attachments/assets/0b3fd5ca-2d6c-4470-8100-d46a5efd24b6" />

🔄 **Reboot Requirement**
A system restart is required for changes to take effect.

✅ **Verification**
After reboot:
   * UAC prompts should no longer appear
   * Applications should run without elevation prompts

🔐 **Recommendation**
For production systems:
   * Keep UAC enabled
   * Use role-based access and controlled elevation instead
