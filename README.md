# Microsoft Intune Endpoint Management Lab

## Overview

This project demonstrates hands-on experience with Microsoft Intune and Microsoft Entra ID by deploying and managing Windows 11 endpoints in a cloud-managed environment.

The lab was built to simulate real-world endpoint administration tasks including:

- Device enrollment
- Device group management
- Compliance policies
- BitLocker encryption
- BitLocker recovery key escrow
- Configuration profiles
- Windows Update for Business
- Endpoint compliance monitoring

---

## Environment

| Component | Details |
|------------|------------|
| Identity Platform | Microsoft Entra ID |
| Endpoint Management | Microsoft Intune |
| Operating System | Windows 11 |
| Devices Managed | 2 Virtual Machines |
| Device Group | Windows Devices |
| Compliance Policy | Corporate Compliance Policy |
| Encryption | BitLocker |
| Update Management | Windows Update for Business |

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
 │         │
 ▼         ▼
VM01     VM02
```

---

## Device Enrollment

Two Windows 11 devices were successfully enrolled into Microsoft Intune and are actively managed through the cloud-based endpoint management platform.

![Enrolled Devices](screenshots/02-EnrolledDevices.png)

---

## Device Group Management

A device group named **Windows Devices** was created in Microsoft Entra ID to simplify policy targeting and management.

![Device Group](screenshots/03-DeviceGroup.png)

---

## Compliance Policy Configuration

A compliance policy was created and assigned to managed endpoints requiring:

- BitLocker encryption
- Secure Boot
- TPM
- Password protection
- Minimum password length of 8 characters

![Compliance Policy](screenshots/04-ComplianceRequirements.png)

---

## Compliance Results

All enrolled devices successfully evaluated as compliant with the assigned compliance policy.

### Results

- Compliant Devices: 2
- Non-Compliant Devices: 0
- Total Devices: 2

![Compliance Results](screenshots/06-ComplianceStatus.png)

---

## BitLocker Encryption Policy

A BitLocker encryption policy was deployed with the following configuration:

- TPM required
- Device encryption required
- XTS-AES 256-bit encryption
- Full disk encryption

![BitLocker Policy](screenshots/08-BitLockerPolicy.png)

---

## BitLocker Deployment Validation

BitLocker policy deployment was successfully applied to both managed devices.

![BitLocker Policy Success](screenshots/09-BitLockerPolicy-Success.png)

---

## Recovery Key Escrow

BitLocker recovery keys were successfully backed up to Microsoft Entra ID, enabling secure recovery and key management.

![Recovery Keys](screenshots/11-RecoveryKey.png)

---

## Endpoint Validation

BitLocker encryption was validated directly on the endpoint using PowerShell and `manage-bde`.

Validation confirmed:

- Protection Status: ON
- Encryption Status: 100%
- TPM-based protection enabled

![Endpoint Verification](screenshots/10-EndpointVerification.png)

---

## Configuration Profiles

A security-focused configuration profile was deployed requiring:

- Password on wake
- 15-minute inactivity timeout

The policy successfully applied to all managed devices.

![Screen Lock Policy](screenshots/12-ScreenLockPolicy.png)

---

## Windows Update for Business

A pilot update ring was configured to manage update deployment.

### Configuration

| Setting | Value |
|----------|----------|
| Quality Updates | 7 Day Deferral |
| Feature Updates | 14 Day Deferral |
| Installation Behavior | Auto Install |
| Active Hours | 8:00 AM - 5:00 PM |

![Update Ring](screenshots/13-UpdateRing.png)

---

## Skills Demonstrated

- Microsoft Intune
- Microsoft Entra ID
- Windows Endpoint Management
- Device Enrollment
- Device Compliance Policies
- BitLocker Administration
- Recovery Key Escrow
- Configuration Profiles
- Windows Update for Business
- Endpoint Security
- Device Group Management
- PowerShell Validation
- Troubleshooting and Device Compliance Monitoring

---

## Resume Bullet

Implemented Microsoft Intune endpoint management for Windows devices, including device enrollment, compliance policies, BitLocker encryption with recovery key escrow, configuration profiles, device group management, Windows Update for Business, and endpoint compliance monitoring across multiple managed devices.

---
