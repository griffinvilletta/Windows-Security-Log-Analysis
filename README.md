# Windows-Security-Log-Analysis

Investigate and monitor windows security logs for suspicious activity and create a report detailing findings

## Tools:

  -Windows Event Viewer
  -Local Security Policy
  -Windows 11

## Step 1: Set security policy to audit both successful and failed logon attempts

### Local Security Policy
![Audit logs](screenshots/audit%20logon%20events.png)

## Step 2: Create test user i.e. SOC-TestUser and fail log on 5 times

## Step 3: Open Event Viewer and filter for Event 4625

### Event Viewer
![Event 4625](screenshots/Screenshot%202026-12-22%20161330.png)

## Step 4: Use powershell to export log findings to Excel spreadsheet

### Powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} | Select-Object TimeCreated, Message | Export-Csv "$env:USERPROFILE\Desktop\FailedLogins.csv" -NoTypeInformation

## Step 5: Create a document listing security event findings

### Log Analysis
![Log analysis](screenshots/security%20log%20analysis.pdf)

  
