# Azure-VM-Disaster-Recovery

# Azure VM Backup & Disaster Recovery

## Project Overview

Implemented and tested an Azure virtual machine backup and disaster recovery solution using Azure Backup and a Recovery Services vault.

Successfully validated file-level recovery, data integrity using SHA-256 hashing, and full virtual machine restoration.

**Status:** Completed  
**Date:** December 2, 2026  
**Certification Alignment:** AZ-104 – Monitor and Maintain Azure Resources

## Technologies Used

- Microsoft Azure
- Azure Backup
- Recovery Services Vault
- Azure Virtual Machines
- Ubuntu Linux 22.04
- Bash
- SHA-256 Integrity Verification
- Locally Redundant Storage (LRS)

## Architecture Diagram

```mermaid
flowchart TD
    A[Azure Virtual Machine] --> B[Azure Backup]
    B --> C[Recovery Services Vault]
    C --> D[Recovery Point]
    D --> E[File-Level Recovery]
    D --> F[Full VM Restoration]
    E --> G[SHA-256 Integrity Verification]
    F --> H[Restored Virtual Machine]
    G --> I[Recovery Validation]
    H --> I
```

## Azure Environment

| Resource | Configuration |
|---|---|
| Resource Group | rg-az104-vm-backup-lab |
| Original VM | vm-backup01 |
| Operating System | Ubuntu 22.04 |
| VM Size | Standard_B1s |
| Recovery Services Vault | rsv-az104-vm-backup-lab |
| Region | East US |
| Backup Redundancy | LRS |
| Restored VM | vm-backup01-restored |

## 1. Configure Azure Backup

- Deployed an Ubuntu virtual machine.
- Created a Recovery Services vault.
- Configured virtual machine backup protection.
- Initiated an on-demand backup.
- Verified successful backup completion.
- Confirmed recovery point availability.

## 2. File-Level Recovery

Created a test file to simulate important application data.

File location:

```bash
/opt/backup-lab/recovery-test.txt
```

Generated a SHA-256 checksum before recovery:

```bash
sha256sum /opt/backup-lab/recovery-test.txt
```

Original checksum:

```text
5f8635e3690ca26d48ad8c78bfbdce9446f12cf8c546e9a9d6027c313e549c5e
```

Used Azure Backup File Recovery to access the recovery point and retrieve the protected data.

Compared the recovered file's checksum against the original checksum.

### Recovery Results

- File recovery: Successful
- SHA-256 checksum comparison: Matched
- Data integrity: Verified

![SHA-256 Verification](screenshots/sha256-verification.png)

## 3. Full Virtual Machine Restoration

Performed a full virtual machine restoration using an available recovery point.

- Selected the protected virtual machine.
- Initiated the restore operation.
- Configured the restoration destination.
- Monitored the restoration through Azure Backup Jobs.
- Verified successful restore completion.
- Confirmed the restored virtual machine was running.

### Backup Jobs

![Completed Backup and Restore Jobs](screenshots/backup-jobs-restore-completed.png)

### Restored Virtual Machine

![Restored Virtual Machine](screenshots/restored-vm-running.png)

## 4. Validation Results

| Validation Test | Result |
|---|---|
| Backup configuration | Passed |
| On-demand backup | Passed |
| Recovery point creation | Passed |
| File-level recovery | Passed |
| SHA-256 integrity verification | Passed |
| Full VM restoration | Passed |
| Restored VM running state | Passed |

## 5. Incident and Recovery Documentation

**Incident:** Simulated data loss requiring recovery from an Azure Backup recovery point.

**Objective:** Restore protected data and recover virtual machine infrastructure.

**Resolution:** Successfully recovered protected data, validated file integrity, and restored virtual machine infrastructure.

**Business Impact:** Demonstrated the ability to support business continuity and infrastructure recovery following data loss or virtual machine failure.

## 6. Security and Cost Management

- Used a dedicated resource group.
- Selected locally redundant backup storage.
- Avoided unnecessary public inbound ports.
- Used SHA-256 hashing to verify data integrity.
- Identified backup retention and resource cleanup requirements.

## 7. Resource Cleanup Procedure

To prevent unnecessary Azure charges:

1. Stop backup protection and delete backup data when appropriate.
2. Review soft-delete and retention settings.
3. Remove remaining vault dependencies.
4. Delete restored virtual machines and associated resources.
5. Delete the Recovery Services vault when permitted.
6. Delete the laboratory resource group.
7. Verify remaining resources and Azure Cost Management.

## Skills Demonstrated

- Azure infrastructure administration
- Backup and recovery management
- Disaster recovery operations
- Linux administration
- Data integrity verification
- Recovery point management
- Virtual machine restoration
- Infrastructure monitoring
- Business continuity support
- Cloud cost management

## Conclusion

Successfully implemented and validated an Azure Backup and disaster recovery workflow, demonstrating the ability to protect virtual machine workloads, recover data, verify data integrity, and restore Azure infrastructure.


## 7. Resource Cleanup & Break/Fix Troubleshooting

### Incident: Azure Backup Resource Deletion Failure

During resource cleanup, Azure blocked deletion of the automatically generated backup resource group.

**Affected resource group:** `AzureBackupRG_eastus_1`

**Error codes:**

- ResourceGroupDeletionBlocked
- ResourceDeletionFailed
- DiskRestorePointUsedByCustomer

### Root Cause Analysis

1. Successfully disabled backup protection and deleted backup data.
2. Deleted the original laboratory resource group.
3. Identified a remaining Restore Point Collection.
4. Attempted direct resource deletion, which failed.
5. Investigated resource locks; none were returned.
6. Analyzed Azure Activity Logs to identify the root cause.

```powershell
az monitor activity-log list --resource-group AzureBackupRG_eastus_1 --status Failed --offset 1h --query "[].properties.statusMessage" --output json
```

The Activity Log revealed an outstanding Shared Access Signature (SAS) associated with the disk restore point.

### Remediation

Used the Azure REST API to revoke active disk restore point access through the `endGetAccess` operation.

```powershell
az rest --method post --url "https://management.azure.com/subscriptions/$sub/resourceGroups/$rg/providers/Microsoft.Compute/restorePointCollections/$collection/restorePoints/$rp/diskRestorePoints/$disk/endGetAccess?api-version=2025-01-02"
```

The variables reference the affected subscription, resource group, restore point collection, restore point, and disk.

Successfully deleted the remaining resource group.

```powershell
az group delete --name AzureBackupRG_eastus_1 --yes
```

### Post-Remediation Validation

```powershell
az group exists --name AzureBackupRG_eastus_1
```

**Actual output:**

```
false
```

![Successful Cleanup Verification](screenshots/cleanup-verification.png)

### Incident Resolution

| Task | Status |
|---|---|
| Backup protection disabled | Completed |
| Backup data deletion | Completed |
| Resource lock investigation | Completed |
| Activity Log analysis | Completed |
| Root cause identification | Completed |
| SAS access revocation | Completed |
| Resource group deletion | Completed |
| Final cleanup verification | Passed |

**Incident Status:** Resolved

### Additional Skills Demonstrated

- Azure REST API operations
- Azure CLI administration
- Activity Log analysis
- Root cause analysis (RCA)
- SAS access revocation
- Resource dependency troubleshooting
- Infrastructure decommissioning
- Post-remediation validation
