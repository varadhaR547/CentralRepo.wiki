# Set PowerShell Execution Policy
   The PowerShell execution policy controls how scripts are allowed to run on the system. It is a critical security setting that must be configured correctly for the platform's installation and configuration scripts to run.

RemoteSigned allows:

✅ Locally created scripts to run without restriction
✅ Downloaded scripts to run only if they are digitally signed

This is a balanced option for development and automation environments.

⚙️ Command

Run in an elevated PowerShell session:

Set-ExecutionPolicy RemoteSigned -Scope LocalMachine
🔍 Verification
Get-ExecutionPolicy -List
⚠️ Notes
You may be prompted for confirmation → press Y
For stricter environments, consider AllSigned
Avoid using Unrestricted unless absolutely necessary