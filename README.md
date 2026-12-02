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
