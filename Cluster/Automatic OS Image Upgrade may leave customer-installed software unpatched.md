# Automatic OS Image Upgrade may leave customer-installed software unpatched

Use this guide when a Windows VM scale set (VMSS), including a Service Fabric node type, is missing a security update for software installed during or after provisioning. A successful OS image upgrade and a healthy workload do not prove patch compliance. A missing software update does not by itself indicate an Azure platform defect.

For the retired Windows Server 2022 Marketplace offer, see [Windows Server 2022 scale sets stop receiving OS image upgrades](./Windows%20Server%202022%20scale%20sets%20stop%20receiving%20OS%20image%20upgrades.md).

## How the gap can occur

[Automatic OS Image Upgrade](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade) replaces the OS disk and applies the VMSS model, including any Custom Script Extension (CSE). It does not patch the old disk in place. A fix installed only on that disk is lost. If the image, [provisioning payload](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-deploy-app#install-applications-with-os-updates), or guest patch process does not supply the fix, the gap can exist on first deployment or recur after upgrade, reimage, scale-out, or replacement.

Windows VMSS automatic image upgrades require automatic guest updates to be off. That setting does not by itself block [explicit update installation](https://learn.microsoft.com/en-us/windows/deployment/update/waas-wu-settings#configure-automatic-updates). Check the effective guest policy and update source.

## Confirm that this TSG applies

### 1. Verify the model and instance state

- **VMSS model:** Record orchestration mode, region, and Marketplace publisher, offer, SKU, and version, or the gallery image definition and version. Check `upgradePolicy.automaticOSUpgradePolicy.enableAutomaticOSUpgrade`, `virtualMachineProfile.osProfile.windowsConfiguration.enableAutomaticUpdates`, and [OS upgrade history](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade#get-the-history-of-automatic-os-image-upgrades) for the target version, time, and result. For service-managed scale sets, use the supported service interface. See [Service Fabric considerations](#service-fabric-considerations).
- **Instance:** For a Marketplace image, read `properties.storageProfile.imageReference.exactVersion` from the [Uniform VMSS VM](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machine-scale-set-vms/get) or [Flexible VM](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machines/get) model. Record unknown if unavailable. Neither `latest` nor the guest OS build identifies the deployed image revision.
- **Provisioning:** Record the payload version, prerequisites, and result. Compare deployment, upgrade, and patch timestamps. Check the [CSE log and installer output](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows#troubleshoot-and-support), and check [`provisionAfterExtensions`](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-extension-sequencing) if the order matters. Redact credentials, protected settings, and signed URLs.

### 2. Establish a pristine image baseline

Deploy an isolated VM from the exact affected image version. Do not use `latest` or add workload extensions or prerequisites. Record the Windows build, architecture, software versions, and installed fixes before guest updates run. Check both image versions if they differ. Do not use a different revision as evidence of what the affected image contained.

### 3. Identify the installed software and applicable fixes

On the baseline and affected instances, identify the product, version, architecture, and copy the workload uses, including bundled copies. Use the vendor advisory to identify applicable fixes.

To check for .NET Framework 4.5 or later, run in 64-bit Windows PowerShell on x64 Windows:

```powershell
Get-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full' |
    Select-Object Release, Version
```

The [Release table](https://learn.microsoft.com/en-us/dotnet/framework/install/how-to-determine-which-versions-are-installed#net-framework-45-and-later-versions) identifies the installed version, not the patch level. The [Windows and .NET Framework version table](https://learn.microsoft.com/en-us/dotnet/framework/install/versions-and-dependencies) describes OS defaults, not the contents of a specific Marketplace image. For .NET Core and .NET 5 or later, use the [modern .NET inventory](https://learn.microsoft.com/en-us/dotnet/core/install/how-to-detect-installed-versions) and check the application's update process.

### 4. Inspect installed update evidence

For Windows-serviced fixes such as .NET Framework updates, run [Get-WindowsPackage](https://learn.microsoft.com/en-us/powershell/module/dism/get-windowspackage) in elevated Windows PowerShell:

```powershell
Get-WindowsPackage -Online |
    Where-Object -Property PackageName -Match 'DotNet|NetFx' |
    Select-Object PackageName, PackageState, InstallTime
```

An empty result does not prove the fix is missing. Check the full Component-Based Servicing (CBS) inventory:

```powershell
Get-WindowsPackage -Online
```

Use the [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide), KB article, or [Update Catalog](https://www.catalog.update.microsoft.com/) to check applicability, prerequisites, and supersedence. Compare package state, update history, and file versions. Check CBS logs if installation fails. Recheck after a required restart. An install-pending package is not an active fix.

Do not rely on KB numbers in CBS package names. The Server 2016 lab recorded [KB5137295](https://support.microsoft.com/help/5137295) in update history but `Package_for_DotNetRollup~31bf3856ad364e35~amd64~~10.0.4813.2` in CBS. The [December 2026 release notes](https://learn.microsoft.com/en-us/dotnet/framework/release-notes/2026/12-08-december-cumulative-update#summary-tables) list `KB5134786` for the group that includes 4.7.2 and `KB5137295` for 4.8. Check the fix or superseding update for the installed release.

### 5. Verify relevant binary versions

Compare the files the workload uses with the update manifest for the same OS, product release, and architecture. For .NET Framework `clr.dll`, run the applicable commands separately on each VM:

```powershell
(Get-Item -LiteralPath "$env:windir\Microsoft.NET\Framework\v4.0.30319\clr.dll").VersionInfo |
    Select-Object FileName, FileVersion
```

```powershell
(Get-Item -LiteralPath "$env:windir\Microsoft.NET\Framework64\v4.0.30319\clr.dll").VersionInfo |
    Select-Object FileName, FileVersion
```

Use the installed path for any other file named in the manifest. A missing file or a version from another OS or release is not patch evidence.

### 6. Compare the pristine image and deployed instance

Record what the image included, what provisioning added, and whether each applicable fix is installed, superseded, pending, or missing. For a missing fix, identify which process should have supplied it. Mark incomplete evidence as **unknown**.

### 7. Test lifecycle persistence

Test in a non-production deployment with matching orchestration, image policy, and provisioning. Use the managing service's supported operations. Check initial deployment, automatic image upgrade, reimage, scale-out, and replacement. Where possible, record the exact image and patch state before and after each operation. After provisioning and any required restart, verify the fix and workload health. Attribute a loss to upgrade only if the fix was present before it.

**Lab example:** On a one-instance Uniform VMSS pinned to `MicrosoftWindowsServer:WindowsServer:2016-Datacenter:14393.9688.261109`, the image included .NET Framework 4.7.2. With automatic guest updates off, the CSE installed base 4.8. The lab applied `KB5137295` only in the guest. Reimage to the same image reran the CSE successfully.

| Checkpoint | `KB5137295` rollup | x86 and x64 `clr.dll` and `System.Web.dll` |
| --- | --- | --- |
| Base .NET Framework 4.8, after restart | Absent | `4.8.4110.0` |
| Guest update, after restart | Installed | `4.8.4813.0` |
| Same-image reimage, after restart | Absent | `4.8.4110.0` |

`Release` stayed at `528049`. This tested same-image reimage only, not scheduled Automatic OS Image Upgrade, scale-out, or Service Fabric workload health.

## Mitigation

1. **Prefer a patched image.** Where supported, build an [Azure Compute Gallery image](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade#automatic-os-image-upgrade-for-custom-images) with the software and applicable fixes. Restart as required and verify before publishing. Replicate to target regions, make the version eligible for `latest`, and verify patch state after rollout.
2. **Maintain the provisioning payload.** Install approved fixes without downgrading newer software. Report failures, coordinate restarts outside the [CSE](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows#tips), and retest after payload changes.
3. **Use guest patch management only where supported.** Check orchestration mode, update source, and restart controls before using Azure Update Manager or another guest patch process. The [VMSS requirements](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade#requirements-for-configuring-automatic-os-image-upgrade) exclude `AutomaticByPlatform` with Automatic OS Image Upgrade. Do not re-enable automatic guest updates as a workaround.
4. **Recheck compliance.** Verify new and replacement instances. Reassess when fixes ship or the image or payload changes.

## Service Fabric considerations

- **Classic:** Map each node type to its VMSS. Check durability, eligibility, and upgrade settings in the [classic cluster guide](../Deployment/How%20to%20Configure%20Service%20Fabric%20Cluster%20Automatic%20OS%20Image%20Upgrade.md).
- **Managed:** Check [`enableAutoOSUpgrade`](../Deployment/How%20to%20Configure%20Service%20Fabric%20Managed%20Cluster%20Automatic%20OS%20Image%20Upgrade.md), the node type image, [extensions](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-managed-cluster-vmss-extension), and upgrade or repair status. Use the [managed cluster image procedure](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-deploy-custom-image). Do not edit, add extensions to, or reimage the backing VMSS directly.
- **Both:** Check the [OS support matrix](https://learn.microsoft.com/en-us/azure/service-fabric/service-fabric-versions#supported-windows-versions-and-support-end-date) and [Windows patching guidance](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-patch-cluster-nodes-windows). Do not substitute in-place OS patching for image upgrades or assume Patch Orchestration Application can run with them. Plan changes and restarts by upgrade domain. Preserve capacity and quorum. Stop if health or patch checks fail.

## Scan for .NET Framework updates

Run in Windows PowerShell on the affected node. This [scan](https://learn.microsoft.com/en-us/windows/win32/api/wuapi/nf-wuapi-iupdatesearcher-search) uses the configured update source. It does not download, install, or restart.

```powershell
(New-Object -ComObject Microsoft.Update.Session).CreateUpdateSearcher().Search("IsInstalled=0 and IsHidden=0 and Type='Software'").Updates | Format-List Title, IsDownloaded
```

To inspect the full search result, omit `.Updates | Format-List Title, IsDownloaded`. `ResultCode` `2` means success. Under `Updates`, check `Title`, `KBArticleIDs`, and `Categories` for .NET Framework security updates. Check `BundledUpdates` for child updates. No match does not prove patch compliance.

After reimage, the Windows Server 2016 lab node still received an offer for [KB5137295](https://support.microsoft.com/help/5137295) with automatic guest updates off.
