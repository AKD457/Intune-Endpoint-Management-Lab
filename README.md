
Skip to main content






Work
Allen
M365 Copilot (Basic)


Upgrade

Auto




10-BitLockerPolicy-Success.png

2 images
These are excellent. You're getting into the screenshots that actually demonstrate administrator-level Intune work.

✅ BitLocker Policy Success
File: 10-BitLockerPolicy-Success.png

Shows:

INTUNE-VM01 = Succeeded
INTUNE-VM02 = Succeeded
Encryption settings deployed successfully
This proves:

Policy assignment
Policy processing
Endpoint encryption configuration
Verdict: ✅ Keep

✅ Recovery Keys
File: 10-RecoveryKey.png

This is one of the strongest screenshots in your entire project.

Shows:

Recovery keys backed up
Backup timestamp
Operating system drive protected
Recovery key escrowed to Entra ID
You correctly hid the Key IDs.

Verdict: ✅ Keep

This is the screenshot that separates a basic Intune lab from a genuinely useful endpoint management project.

✅ Screen Lock Policy
File: 11-ScreenLockPolicy.png

Shows:

Idle timeout = 900 seconds (15 minutes)
Password required when wake
Successful deployment to 2 devices
Exactly what we wanted.

Verdict: ✅ Keep

Current Repository Status
Completed
✅ Active Users

✅ User Licensing

✅ Device Details

✅ Enrolled Devices

✅ Device Group (Windows Devices)

✅ Compliance Requirements

✅ Compliance Status

✅ BitLocker Policy Settings

✅ BitLocker Deployment Success

✅ Recovery Keys

✅ Screen Lock Policy

Still Needed
Chrome Deployment
Path:



Apps
→ Windows Apps
→ Google Chrome
Need:

App name
Assignments
Required install
Chrome Install Status
Path:



Google Chrome
→ Device Install Status
Need:



INTUNE-VM01 = Installed
INTUNE-VM02 = Installed
Update Ring
Path:



Devices
→ Windows Updates
→ Update Rings
→ Pilot Update Ring
Need:

Quality update deferment
Feature update deferment
Assignment
Hardware Inventory
Path:



Devices
→ INTUNE-VM01
→ Device Inventory
Need:

Manufacturer
RAM
Storage
OS Version
My Professional Opinion
At this point, if you stopped today, you already have enough evidence to claim:

Implemented Microsoft Intune endpoint management including device enrollment, compliance policies, BitLocker encryption with recovery key escrow, security configuration profiles, and Microsoft Entra ID device group management.

That's a legitimate project.

The remaining screenshots (Chrome, Update Ring, Hardware Inventory) will make the GitHub repository feel complete and show broader Intune administration capabilities.

Current score: 11/14 screenshots complete.

You're in the final stretch. Send the Chrome, Update Ring, and Hardware Inventory screenshots next and we'll see if there's anything else worth adding before we build the GitHub README.






14-UpdateRing.png
do i have everything
Yes. For the Intune project scope you defined, you're essentially done.

The Update Ring screenshot is exactly what we wanted:

✅ Pilot Update Ring created
✅ Quality Updates deferred 7 days
✅ Feature Updates deferred 14 days
✅ Auto install configured
✅ Assigned and succeeded on 2 devices

Final Screenshot Inventory
Identity & Licensing
✅ Active Users

✅ User License Assignment

Device Management
✅ Enrolled Devices

✅ Device Details

✅ Windows Device Group

Compliance
✅ Compliance Policy Settings

✅ Compliance Results (2 Compliant / 0 Non-Compliant)

Endpoint Security
✅ BitLocker Policy Configuration

✅ BitLocker Policy Deployment Success

✅ Recovery Keys Escrowed to Entra ID

Configuration Profiles
✅ Screen Lock Policy

Updates
✅ Windows Update Ring

Optional (Nice-to-Have)
These would make the repo a little stronger but are not required.

Chrome Deployment


Apps
→ Windows Apps
→ Google Chrome
Chrome Install Status


Google Chrome
→ Device Install Status
Hardware Inventory


Devices
→ INTUNE-VM01
→ Device Inventory
What I'd Put On Your Resume
Option 1 (Best)
Implemented a Microsoft Intune endpoint management lab using Microsoft Entra ID and Windows 11 virtual machines, including device enrollment, compliance policies, BitLocker encryption with recovery key escrow, configuration profiles, Windows Update for Business update rings, and device group management.

Option 2
Administered Microsoft Intune-managed Windows endpoints by deploying compliance policies, endpoint security configurations, BitLocker encryption, device groups, and Windows Update for Business policies across enrolled devices.

GitHub Project Grade
If I were reviewing this as a hiring manager:

Area	Grade
Entra ID	✅
Device Enrollment	✅
Compliance	✅
BitLocker	✅
Recovery Keys	✅
Config Profiles	✅
Update Rings	✅
Documentation Evidence	✅
Overall: A

This is well beyond the average "I made an Active Directory lab" project and demonstrates actual Microsoft cloud endpoint administration.

Next Step
Don't collect more screenshots right now.

Build:



GitHub Repo:
intune-endpoint-management-lab
Upload the screenshots you've collected, and then I'll help you create a professional README.md with:

Project Overview
Architecture Diagram
Environment Details
Objectives
Configuration Details
Embedded Screenshots
Skills Demonstrated
Resume Bullets
That README is what turns this from a folder of screenshots into a portfolio project.






give me step by step for the github repo
Perfect. You've already done the hard part. Now let's turn it into a GitHub project that looks professional.

Step 1: Create the Repository
Go to:

👉 https://github.com

Click:



+
→ New Repository
Repository Name:



intune-endpoint-management-lab
Description:



Microsoft Intune endpoint management lab demonstrating device enrollment, compliance policies, BitLocker encryption, configuration profiles, and Windows Update for Business.
Choose:



✅ Public
✅ Add README
Click:



Create Repository
Step 2: Create Folder Structure
Inside the repo:



intune-endpoint-management-lab
│
├── README.md
│
└── screenshots
Create a folder named:



screenshots
Step 3: Upload Screenshots
Click:



Add file
→ Upload files
Upload:



01-ActiveUsers.png
02-UserLicense.png
03-EnrolledDevices.png
04-DeviceDetails.png
05-DeviceGroup.png
06-ComplianceOverview.png
07-ComplianceRequirements.png
08-ComplianceStatus.png
09-BitLockerPolicy.png
10-BitLockerPolicy-Success.png
10-RecoveryKey.png
11-ScreenLockPolicy.png
14-UpdateRing.png
Commit:



Added Intune lab screenshots
Step 4: Replace README
Open:



README.md
Click:



Edit
Delete everything.

Paste this:




# Microsoft Intune Endpoint Management Lab
 
## Overview
 
This project demonstrates hands-on experience with Microsoft Intune and Microsoft Entra ID by deploying and managing Windows 11 endpoints in a cloud-managed environment.
 
The lab environment was built to simulate real-world endpoint administration tasks including:
 
- Device enrollment
- Compliance policies
- BitLocker management
- Recovery key escrow
- Device groups
- Configuration profiles
- Windows Update for Business
 
---
 
## Environment
 
| Component | Details |
|------------|------------|
| Identity Platform | Microsoft Entra ID |
| Endpoint Management | Microsoft Intune |
| Devices Managed | 2 Windows 11 Virtual Machines |
| Administrator Account | allen.admin |
| Test User | john.test |
| Device Group | Windows Devices |
| Compliance Policy | Corporate Compliance Policy |
| Update Policy | Pilot Update Ring |
 
---
 
## Project Objectives
 
- Enroll Windows devices into Microsoft Intune
- Create device groups in Entra ID
- Deploy compliance policies
- Enable BitLocker encryption
- Escrow BitLocker recovery keys to Entra ID
- Configure screen lock policies
- Configure Windows Update for Business
- Verify device compliance
 
---
 
## Architecture
 
```text
Microsoft Entra ID
        │
        ▼
 Microsoft Intune
        │
 ┌───────────────┐
 │ Windows Group │
 └───────────────┘
        │
 ┌─────────┬─────────┐
 │         │         │
 ▼         ▼
VM01     VM02
```
 
---
 
## Device Enrollment
 
Both Windows 11 endpoints were successfully enrolled and managed through Microsoft Intune.
 
screenshots/03-EnrolledDevices.png
 
---
 
## Device Group Management
 
A device group was created in Microsoft Entra ID to simplify policy assignments.
 
screenshots/05-DeviceGroup.png
 
---
 
## Compliance Policy
 
A compliance policy was deployed requiring:
 
- BitLocker Encryption
- Secure Boot
- TPM
- Password Protection
- Minimum Password Length
 
screenshots/07-ComplianceRequirements.png
 
---
 
## Compliance Results
 
Both managed devices successfully evaluated as compliant.
 
screenshots/06-ComplianceOverview.png
 
---
 
## BitLocker Management
 
BitLocker encryption policies were deployed using Microsoft Intune.
 
Configuration included:
 
- AES-XTS 256-bit Encryption
- TPM Required
- Full Drive Encryption
- Device Encryption Required
 
screenshots/09-BitLockerPolicy.png
 
---
 
## Recovery Key Escrow
 
BitLocker recovery keys were successfully backed up to Microsoft Entra ID.
 
screenshots/10-RecoveryKey.png
 
---
 
## Configuration Profiles
 
A screen lock policy was deployed requiring:
 
- Password on wake
- 15 minute inactivity timeout
 
screenshots/11-ScreenLockPolicy.png
 
---
 
## Windows Update for Business
 
A pilot update ring was deployed.
 
Configuration:
 
- Quality Updates Deferred 7 Days
- Feature Updates Deferred 14 Days
- Automatic Installation Enabled
 
screenshots/14-UpdateRing.png
 
---
 
## Skills Demonstrated
 
- Microsoft Intune
- Microsoft Entra ID
- Windows Endpoint Management
- Device Enrollment
- Compliance Policies
- BitLocker Administration
- Recovery Key Management
- Configuration Profiles
- Windows Update for Business
- Endpoint Security
- Device Group Management
 
---
 
## Resume Bullet
 
Implemented Microsoft Intune endpoint management for Windows devices, including device enrollment, compliance policies, BitLocker encryption with recovery key escrow, configuration profiles, device group management, and Windows Update for Business across multiple managed endpoints.
Click:



Commit Changes
Step 5: Pin Repository
On GitHub:



Profile
→ Customize Your Pins
Pin:



intune-endpoint-management-lab
alongside:



active-directory-home-lab
Step 6: Add to Resume
Under Projects:



Microsoft Intune Endpoint Management Lab
• Deployed and managed Windows 11 endpoints using Microsoft Intune and Microsoft Entra ID.
• Created compliance policies requiring BitLocker encryption, TPM, Secure Boot, and password protection.
• Implemented recovery key escrow to Entra ID and verified endpoint compliance across managed devices.
• Configured Windows Update for Business update rings and endpoint security policies in a cloud-managed environment.
After you've uploaded the screenshots and created the repo, send me the GitHub URL and I'll help you polish it further, including making it look more like a sysadmin portfolio than a class project.






INTUNE-LAPTOP01-BitLocker.png
is this a good screenshot to include
Yes, I'd include it as a bonus screenshot.

This screenshot is actually quite strong because it proves the BitLocker policy didn't just exist in Intune, it was successfully enforced on the endpoint.

It shows:

✅ manage-bde -status executed locally

✅ Percentage Encrypted: 100.0%

✅ Protection Status: Protection On

✅ TPM protector in use

✅ OS volume encrypted

✅ Device encryption completed successfully

What this screenshot demonstrates
From an interviewer's perspective:

Intune Policy

You configured BitLocker in Intune.
Policy Deployment

Intune reports Success.
Verification

You validated configuration from the endpoint using PowerShell.
That third step is something many home lab projects skip.

Small Improvement
Before uploading publicly, I'd blur:



intune-laptop01\repti
from the whoami output.

It's not sensitive, but it isn't necessary for the project.

Everything else can stay.

Where I'd Put It
Create:



screenshots
├── 09-BitLockerPolicy.png
├── 10-BitLockerPolicy-Success.png
├── 10-RecoveryKey.png
├── 10-EndpointVerification.png
Rename this screenshot:



10-EndpointVerification.png
My Recommendation
For the GitHub README, under the BitLocker section:

BitLocker encryption was deployed through Microsoft Intune. Encryption status was verified from both the Intune Admin Center and the Windows endpoint using manage-bde -status, confirming 100% encryption and TPM-backed protection.

Then embed:

BitLocker Policy screenshot
Recovery Key screenshot
Endpoint Verification screenshot
That combination tells a complete story:



Policy Created
      ↓
Policy Applied
      ↓
Recovery Key Escrowed
      ↓
Encryption Verified on Endpoint
That's exactly the type of evidence I'd expect from a well-documented Intune project.











AI-generated content may be incorrect
