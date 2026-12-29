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

If the exact image is unavailable or servicing before capture cannot be ruled out from timestamps and update history, mark the original image contents **unknown**.

### 3. Identify the installed software and applicable fixes

On the baseline and affected instances, identify the product, version, architecture, and copy the workload uses, including bundled copies. Use the vendor advisory to identify applicable fixes.

To check for .NET Framework 4.5 or later, follow [Use PowerShell to check for a minimum version](https://learn.microsoft.com/en-us/dotnet/framework/install/how-to-determine-which-versions-are-installed#use-powershell-to-check-for-a-minimum-version). Use 64-bit Windows PowerShell on x64 Windows.

The [Release table](https://learn.microsoft.com/en-us/dotnet/framework/install/how-to-determine-which-versions-are-installed#net-framework-45-and-later-versions) identifies the installed version, not the patch level. The [Windows and .NET Framework version table](https://learn.microsoft.com/en-us/dotnet/framework/install/versions-and-dependencies) describes OS defaults, not the contents of a specific Marketplace image. For .NET Core and .NET 5 or later, use the [modern .NET inventory](https://learn.microsoft.com/en-us/dotnet/core/install/how-to-detect-installed-versions) and check the application's update process.

Missing or unreadable registry values and query errors leave the installed release **unknown**; they are not patch evidence.

### 4. Inspect installed update evidence

For Windows-serviced fixes such as .NET Framework updates, use [Get-WindowsPackage](https://learn.microsoft.com/en-us/powershell/module/dism/get-windowspackage) in elevated Windows PowerShell to check the full Component-Based Servicing (CBS) inventory. An empty result from a package-name filter does not prove the fix is missing.

```powershell
Get-WindowsPackage -Online
```

Use the [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide), KB article, or [Update Catalog](https://www.catalog.update.microsoft.com/) to check applicability, prerequisites, and supersedence. Compare package state, update history, and file versions. Check CBS logs if installation fails. Recheck after a required restart. An install-pending package is not an active fix.

Do not rely on KB numbers in CBS package names. The author-reported Server 2016 lab recorded [KB5137295](https://support.microsoft.com/help/5137295) in update history but `Package_for_DotNetRollup~31bf3856ad364e35~amd64~~10.0.4813.2` in CBS. The [December 2026 release notes](https://learn.microsoft.com/en-us/dotnet/framework/release-notes/2026/12-08-december-cumulative-update#summary-tables) list `KB5134786` for the group that includes 4.7.2 and `KB5137295` for 4.8. Check the fix or superseding update for the installed release.

### 5. Verify relevant binary versions

Compare the files the workload uses with the update manifest for the same OS, product release, and architecture. In File Explorer, open the properties for each applicable file and check **File version** on the **Details** tab. For .NET Framework, check `clr.dll` under `%windir%\Microsoft.NET\Framework\v4.0.30319` for x86 and under `%windir%\Microsoft.NET\Framework64\v4.0.30319` for x64.

Use the installed path for any other file named in the manifest. A missing or unreadable file, or a version from another OS or release, is **unknown**, not patch evidence.

### 6. Compare the pristine image and deployed instance

Record what the image included, what provisioning added, and whether each applicable fix is installed, superseded, pending, or missing. For a missing fix, identify which process should have supplied it. Mark incomplete evidence as **unknown**.

### 7. Test lifecycle persistence

Test in a non-production deployment with matching orchestration, image policy, and provisioning. Use the managing service's supported operations. Check initial deployment, automatic image upgrade, reimage, scale-out, and replacement. Where possible, record the exact image and patch state before and after each operation. After provisioning and any required restart, verify the fix and workload health. Attribute a loss to upgrade only if the fix was present before it.

**Verified OS image upgrade lab:** A one-instance Windows Server 2022 Uniform VMSS used Automatic OS Image Upgrade with automatic guest updates off. A manually triggered OS image roll advanced the instance from Azure Compute Gallery version `1.0.0` to `1.0.1`. Azure reported one successful instance and no failures. The same instance and VM ID reported a different managed OS disk ID. A test file written only to `C:\Temp` was present before the roll and absent after it completed. The CSE recreated a separate control file with a new timestamp. This test verified disk replacement and extension rerun, not scheduled initiation, patch compliance, or Service Fabric workload health.

**Verified .NET Framework servicing lab:** A one-instance Windows Server 2016 Uniform VMSS used Automatic OS Image Upgrade with automatic guest updates off. The CSE installed .NET Framework 4.8, and the lab installed `KB5137295` only in the guest. A manually triggered roll from Azure Compute Gallery version `1.0.0` to `1.0.1` replaced the OS disk on the same instance and reran the CSE. The CSE installer returned `3010` (restart required). Azure reported one successful instance and no failures.

| Checkpoint | Active CLR version (x86 and x64) | `KB5137295` in CBS | `KB5137295` in the scan |
| --- | --- | --- | --- |
| Before the roll, after patch installation and restart | `4.8.4813.0` | Installed | Not offered |
| During `RollingForward`, on the new OS disk before the required restart | `4.7.4150.0` | Absent | Not offered |
| After `Completed` and the required restart | `4.8.4110.0` | Absent | Offered; not downloaded |

The scan during the roll returned the same five offers as the scan before it, even though the patch was absent and .NET Framework 4.8 was not yet active. The final scan added the .NET Framework 4.8 cumulative update as a sixth offer. All three separate Windows Update Agent status checks returned success with no warnings. This lab did not test scheduled initiation, installation through Windows Update, or Service Fabric workload health.

**Historical lab example (author-reported):** On a one-instance Uniform VMSS pinned to `MicrosoftWindowsServer:WindowsServer:2016-Datacenter:14393.9688.261109`, the image included .NET Framework 4.7.2. With automatic guest updates off, the CSE installed base 4.8. The lab applied `KB5137295` only in the guest. Reimage to the same image reran the CSE successfully.

| Checkpoint | `KB5137295` rollup | x86 and x64 `clr.dll` and `System.Web.dll` |
| --- | --- | --- |
| Base .NET Framework 4.8, after restart | Absent | `4.8.4110.0` |
| Guest update, after restart | Installed | `4.8.4813.0` |
| Same-image reimage, after restart | Absent | `4.8.4110.0` |

`Release` stayed at `528049`. This tested same-image reimage only, not scheduled Automatic OS Image Upgrade, scale-out, replacement, Flexible orchestration, or Service Fabric workload health. Raw lab evidence and the execution date are not linked here; the reported run has not been independently reproduced.

## Mitigation

Before rollout, preserve required OS-disk state and evidence, and confirm a service-supported recovery plan with known-good image/payload versions. Validate patch state and health on a limited scope before expanding; stopping an upgrade does not undo completed replacements.

1. **Prefer a patched image.** Where supported, build an [Azure Compute Gallery image](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade#automatic-os-image-upgrade-for-custom-images) with the software and applicable fixes. Restart as required and verify before publishing. Replicate to target regions, make the version eligible for `latest`, and verify patch state after rollout.
2. **Maintain the provisioning payload.** Install approved fixes without downgrading newer software. Report failures, coordinate restarts outside the [CSE](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows#tips), and retest after payload changes.
3. **Use guest patch management only where supported.** Check orchestration mode, update source, and restart controls before using Azure Update Manager or another guest patch process. The [VMSS requirements](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade#requirements-for-configuring-automatic-os-image-upgrade) exclude `AutomaticByPlatform` with Automatic OS Image Upgrade. Do not re-enable automatic guest updates as a workaround.
4. **Recheck compliance.** Verify new and replacement instances. Reassess when fixes ship or the image or payload changes.

## Service Fabric considerations

- **Classic:** Map each node type to its VMSS. Check durability, eligibility, and upgrade settings in the [classic cluster guide](../Deployment/How%20to%20Configure%20Service%20Fabric%20Cluster%20Automatic%20OS%20Image%20Upgrade.md).
- **Managed:** Check `enableAutoOSUpgrade` and the node type image using the [official managed-node-type enablement procedure](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-managed-cluster-modify-node-type#enable-automatic-os-image-upgrades), supported [extensions](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-managed-cluster-vmss-extension), and upgrade or repair status. Use the [managed cluster image procedure](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-deploy-custom-image). Do not edit, add extensions to, reimage, or directly start/stop upgrades on the backing VMSS; use the managed service's supported interface.
- **Both:** Check the [OS support matrix](https://learn.microsoft.com/en-us/azure/service-fabric/service-fabric-versions#supported-windows-versions-and-support-end-date) and [Windows patching guidance](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-patch-cluster-nodes-windows). Do not substitute in-place OS patching for image upgrades or assume Patch Orchestration Application can run with them. Plan changes and restarts by upgrade domain. Preserve capacity and quorum. Stop if health or patch checks fail.

## Scan for .NET Framework updates

Use your approved update assessment tool with the affected node's configured update source. For a supported VM in Azure Update Manager, use [Check for updates](https://learn.microsoft.com/en-us/azure/update-manager/assessment-options#check-for-updates) to assess the VM without installing updates. Confirm that the assessment succeeded before you use its results.

For a tool that exposes the Windows Update Agent [search result](https://learn.microsoft.com/en-us/windows/win32/api/wuapi/nn-wuapi-isearchresult), check that scan's `ResultCode` and `Warnings`. [Code `2`](https://learn.microsoft.com/en-us/windows/win32/api/wuapi/ne-wuapi-operationresultcode) means success; `3` means success with errors and potentially incomplete results; `4` means failed; `5` means aborted. Incomplete, unavailable, or failed results leave compliance **unknown**.

Check the update title, KB article IDs, and categories for .NET Framework security updates. Check bundled updates when the tool shows them. An offer is evidence of an applicable missing update. No match does not prove patch compliance because source coverage, approvals, applicability, and supersedence still matter.

After reimage, the author-reported Windows Server 2016 lab node still received an offer for [KB5137295](https://support.microsoft.com/help/5137295) with automatic guest updates off.
