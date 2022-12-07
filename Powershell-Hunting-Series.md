##  Powershell Hunting Series

To detect suspicious registry changes, you can use the PowerShell command "Get-WinEvent -LogName Microsoft-Windows-Sysmon/Operational" to view a list of all system events, including registry changes.

To filter for registry changes, you can use the command "Get-WinEvent -LogName Microsoft-Windows-Sysmon/Operational -FilterXPath '*[System[(EventID=13)]]'" which will only show events with the ID 13, which indicates a registry change.

To view the details of a specific event, you can use the command "Get-WinEvent -Id <event ID>" which will display the full details of the event, including the registry key that was changed and the user who made the change.

To detect unusual setting changes, you can use the PowerShell command "Get-ItemProperty -Path HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System" to view the current settings for the System policies in the registry.

To compare the current settings with a known-good baseline, you can use the command "Compare-Object -ReferenceObject (Get-ItemProperty -Path HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System) -DifferenceObject (Get-ItemProperty -Path C:\Baseline\SystemPolicies.txt)" which will show any differences between the current settings and the baseline.

To detect harmful commands, you can use the PowerShell command "Get-WinEvent -LogName Microsoft-Windows-PowerShell/Operational" to view a list of all PowerShell events, including commands that were run.

To filter for harmful commands, you can use the command "Get-WinEvent -LogName Microsoft-Windows-PowerShell/Operational | Where-Object {$.Id -eq 4104 -and $.Properties[3].Value -notlike 'Get-' -and $.Properties[3].Value -notlike 'Test-' -and $.Properties[3].Value -notlike 'Set-'}" which will only show events with the ID 4104 (indicating a command was run) that do not include common benign commands such as "Get-", "Test-", and "Set-".

To view the details of a specific event, you can use the command "Get-WinEvent -Id <event ID>" which will display the full details of the event, including the command that was run and the user who executed it. You can then investigate further to determine if the command was harmful or not.