## Note for "Meltdown" Security Patch

Until Windows 2012R2 update channels contain a Meltdown patch next Tuesday (January 9th, 2018), after applying all available updates you will need to manually download and apply patch "2018-01 Security Only Quality Update for Windows Server 2012 R2 for x64-based Systems (KB4056898)" Microsoft, which can be downloaded [here](http://www.catalog.update.microsoft.com/Search.aspx?q=KB4056898). 

**Note** See Microsoft's Known Issues pertaining to [KB4056898](https://support.microsoft.com/en-gb/help/4056898) prior to installing the patch.

`.msu` patchfiles can be applied by running from the command line, e.g.,

```
wusa.exe C:\patch-file.msu
```

Please follow Microsoft's instructions for **enabling** and testing the protections provided by the patch [here](https://support.microsoft.com/en-gb/help/4072698/windows-server-guidance-to-protect-against-the-speculative-execution]).

This patch also requires a reboot to complete.

## Introduction

These instructions describe how to build a BOSH stemcell based on Windows Server 2012R2. For Windows Server 2016, please see [this wiki page](https://github.com/cloudfoundry-incubator/bosh-windows-stemcell-builder/wiki/Creating-a-Windows-2016-vSphere-Stemcell-by-Hand). BOSH does not support Windows 2012 or earlier.

Using VMware Workstation, VMware Fusion, or vCenter, you can install the BOSH dependencies on a Windows VM and then create a `.tgz` file that can be uploaded to a BOSH director and used with Cloud Foundry.

### The TL;DR process looks like this:

1. From a Windows ISO, deploy a Windows VM in your environment of choice. _Set disk size to 128GB+._
2. Install Windows Updates (8+ hours).
3. **Clone** the VM. (Save the original VM to run Windows updates on in the future.)
4. In the _clone_, install the BOSH Agent and PowerShell modules.
5. Sysprep the VM and export as a VMDK.
6. Run `stembuild` to convert the VMDK into a stemcell.
7. On Patch Tuesday, run Windows Updates on the base image, then repeat at #3.

### About Windows Updates and Producing New Stemcells

This process starts with an operator creating a base Windows VM from a volume-licensed ISO and subsequently maintaining that base template with all Windows recommended security updates, but without the BOSH dependencies.

This VM will serve as the base for all future stemcells, produced from clones of that base VM. This way, you can build new stemcells without having to run Windows Updates from scratch each time. You can also use a "snapshot" feature to maintain an updated Windows image that doesn't contain the BOSH dependencies.

You can determine if your image needs updates by creating a VM with the image and going to control panel. If any critical or important updates are available, we recommend installing updates, then rebuilding the stemcell _from a new clone of the original VM_. Every release of this repo includes a file, `updates.txt`, that lists the recommended `KB` Microsoft hotfixes to have installed for that particular stemcell version.

### Dependencies

You will need:

* Windows Server 2012R2 ISO from MSDN or VLSC. (Note that you can use an evaluation copy for testing, but we do not recommend this for production, as the licensing expires.)
* VMware Workstation, or VMware Fusion, or access to a vSphere account.
* [ovftool](https://www.vmware.com/support/developer/ovf/). Ensure the `ovftool` command is available from your command-line path on your workstation (not the Windows VM). On Windows desktop, it is installed by default in `C:\Program Files\VMware\VMware OVF Tool`.
* [stembuild](https://github.com/pivotal-cf-experimental/stembuild/releases) **Note:** Stemcell version 1200.10+ requires stembuild version 0.13+
* [lgpo.exe](https://www.microsoft.com/en-us/download/details.aspx?id=55319) from the Microsoft Security Toolkit.

### Setting the Disk Size to 128GB+

BOSH does not yet support the ephemeral and persistent disk feature for Windows VMs. Without this feature, Windows VMs on vSphere are created reflecting the size of the original virtual disk used to build the stemcell, regardless of what is specified in the deployment manifest.

To ensure you don't run into disk size problems, especially on Cloud Foundry, we recommend to **_set your VM disk size to 128GB or greater_** while building the stemcell.

### Stemcell Versions

Stemcells are versioned with a `MAJOR.MINOR` format, e.g. 1200.8. Take note of the version you want to build, as it will be needed to download the proper packages and in the final `stembuild` step that packages the stemcell.

### On PowerShell

Depending on the ISO you use, you may need to run the PowerShell commands in this guide by specifying an explicit execution policy, like this:

    powershell -ExecutionPolicy Bypass -Command <cmdlet>

where `<cmdlet>` is the command you need to run. For example, `powershell -ExecutionPolicy Bypass -Command Install-CFFeatures`.


## Step 1: Create a base VM for the stemcell

### Setup in VMware Fusion:

Create the virtual machine.

- File => New
- Select Installation Method: Create a custom virtual machine
- Choose Operating System: Microsoft Windows => Windows Server 2012
- Choose a Virtual Disk: Create a new virtual disk.

Customize the VM.

- Select "Customize Settings." Save the VM before continuing and pick a name for your reference.
- A "Settings" window will pop up for your new VM. Click CD/DVD and do the following:
  - Check the box 'Connect CD/DVD Drive'
  - From "This drive is configured to use the following:", select "Choose a disc or disc image" and select your base ISO.
- Click the hard disk settings:
  - Set the Disk Size to 128GB+
  - Click "Advanced options"
  - Uncheck the box "Split into multiple files."
- Click "Apply changes."

Install Windows Server.

- Start the VM.
- Go through the Windows installation process, selecting "Windows Server 2012 Standard with a GUI."
- Select a password for the Administrator user.

Install VMware Tools.

- Install VMware Tools by navigating in the menu bar to "Virtual Machine" => "Install VMWare Tools"
- Follow the installer's instructions.
- Restart the VM as required to finish the install.


### Setup in VMware Workstation (v12 Pro or later):

Create the virtual machine.

- Custom Advanced
- Select Workstation 9.x Compatibility
- Select "I will install operating system later"

Customize the VM.

- Select "Windows 2012" as the version.
- Choose a name for the image.
- Adjust the number of cores and amount of memory for this session. (This will not affect the BOSH-deployed VMs.)
- Select NAT network type.
- Select LSI logic SAS controller type.
- Select SCSI disk type.
- Create a new virtual disk.
- Specify a size of 128GB+ and to store the virtual disk as a single file.
- Select "Customize Hardware" and do the following:
  - Select new CD/DVD.
  - Select "Use ISO Image file" and browse for the correct ISO.

Install Windows Server.

- Start the VM.
- Select "Server with GUI."
- Select "Custom installation."
- Follow along the installation process, selecting a password for Administrator user.

Install VMware Tools.

- After the VM has started successfully, right-click the machine name in Workstation and click Install VMware Tools.
- Restart the VM as required to finish the install.


### Setup in vCenter:

Upload the Windows ISO to your datastore.

- Click "Storage" in the front vCenter menu.
- Choose a datastore and click on (or create) the directory where you want the ISO.
- Click "Upload a file to datastore" (harddisk icon with green plus), and upload ISO. You may need to install the vSphere client web plugin to upload through your browser, or `scp` the file directly to the datastore server. Please see VMware documentation for more help.

Create and customize a new virtual machine.

- If you are using an existing template, select the creation type "Deploy from template" and select a template.
- In "Select compatibility," ensure that you choose "ESXi 5.5 and later".
- For "Guest OS Family," select "Windows."
- For "Guest OS version," select "Microsoft Windows Server 2012"
- In "Customize hardware":
  - Under New Hard disk, _ensure it has a size of 128GB or greater._
  - Under "New CD\\DVD Drive":
    - Select "Datastore ISO File"
    - Expand the menu and select "Connect At Power On"
    - Click "Browse" and select the ISO you uploaded to your datastore
    - For "Virtual Device Node", select "IDE."

Install Windows Server.

- After creating VM, click "Power On" in the "Actions" tab for your VM.
- Select "Server with GUI."
- Select "Custom installation."
- Follow along the installation process, and add select a password for the Administrator user.

Install VMware Tools.

- In the vCenter web client, pick "Install VMware Tools" in the VM "Summary". tab.
- Restart the VM as required to finish the install.


## Step 2: Download BOSH PowerShell modules

Download the **bosh-psmodules.zip** for your target stemcell version [here](https://github.com/cloudfoundry-incubator/bosh-windows-stemcell-builder/releases).

For building these packages from source, [see this guide](https://github.com/cloudfoundry-incubator/bosh-windows-stemcell-builder/wiki/Building-Packages-From-Source).


## Step 3: Install BOSH PowerShell Modules

- Transfer the `bosh-psmodules.zip` from Step 2 to your Windows VM (Note: If you are running Workstation or Fusion, you can just drag and drop files into the VM window if you have installed VMware tools in your VM.)
- Unzip the archive and copy the `BOSH.*` folders to `C:\Program Files\WindowsPowerShell\Modules`


## Step 4: Install Cloud Foundry Diego Cell requirements

This step installs the Windows features necessary for the most common operation on Cloud Foundry (e.g. .NET Framework), as well as disabling services by default that could present security risks.

- On your Windows VM, open a PowerShell session and run `Install-CFFeatures2012`.
- Apply the recommended ingress and service configuration by running `Protect-CFCell`.
- Ensure sure you have the proper .NET Framework version(s) installed for your needs by following [this guide](manual-stemcell-dotnet-version-guide).

### Optional: Install OpenSSH

The `bosh ssh` command can be used on BOSH-deployed Windows VMs if the OpenSSH dependency is installed on the Windows VM and later configured during deploy time. This enables an operator to enter into a CMD or PowerShell session on the VM as a user with administrator privileges.

- Download `OpenSSH-Win64.zip` from [Win32-OpenSSH](https://github.com/PowerShell/Win32-OpenSSH/releases). Use release v0.0.22.0.
- Save `OpenSSH-Win64.zip` to `C:\provision\OpenSSH-Win64.zip`
- Run the following powershell command `Install-SSHD -SSHZipFile 'C:\provision\OpenSSH-Win64.zip'`

In order to actually use the `bosh ssh` command, there are additional steps you'll need to perform at deployment time. For details, please see [Windows Utilities Release](https://github.com/cloudfoundry-incubator/windows-utilities-release).


## Step 5: Optimize and Compress the Disk

Windows Server 2012R2 stemcells can often be quite large, sometimes greater than the 10GB upload limit imposed by default in a BOSH director (they're also rather unwieldy to manage).

In order to reduce the stemcell size so you don't have to change this limit (through the nginx config on the director), you can do the following:

- Restart the VM.
- In Powershell, run:
  - `Optimize-Disk` - Runs `dism` to clear unnecessary files.
  - `Compress-Disk` - Defragments and "zeroes out" the disk.


## Step 6: Download and Install the BOSH Agent

The BOSH Agent is the core component used to communicate with the BOSH director to manage the VM. It is managed by a Windows Service.

- Download the **agent.zip** for your target version [here](https://github.com/cloudfoundry-incubator/bosh-windows-stemcell-builder/releases).
- Transfer `agent.zip` to your Windows VM.
- On your Windows VM, start `powershell` and run `Install-Agent -IaaS vsphere -agentZipPath <PATH_TO_agent.zip>`

For building the BOSH Agent from source, [see this guide](https://github.com/cloudfoundry-incubator/bosh-windows-stemcell-builder/wiki/Building-Packages-From-Source).


## Step 7: Sysprep and Applying Security Policies

This step "syspreps" the system, which ensures each BOSH VM has a unique identity and applies the appropriate startup configuration at boot time.

The included policies help ensure the up-time and the secure operations of the stemcell's VMs, especially when deployed on Cloud Foundry.

One notable behavior this sets is to disable services that could cause restarts, like Windows Automatic Updates. OS restarts are not supported on BOSH-deployed Windows VMs, and the BOSH director will "resurrect" (i.e. destroy and repave) the VM.

- Copy [lgpo.exe](https://www.microsoft.com/en-us/download/details.aspx?id=55319) to the Windows VM at location `C:\Windows\lgpo.exe`
- Run the following command in PowerShell:

```
Invoke-Sysprep -IaaS vsphere -NewPassword <NEW_PASSWORD> -ProductKey <PRODUCT_KEY> -Owner <OWNER> -Organization <ORGANIZATION>
```

- This will power off the VM.
- Do not turn the VM back on before exporting in Step 8 below.

### Notes about Invoke-Sysprep

**Arguments:** If you are using a volume licensed copy of Windows, you do not need to provide `-ProductKey <PRODUCT_KEY>`, as activation typically occurs via a KMS server. The `OWNER` and `ORGANIZATION` flags are always optional. Set them if your organization requires it.

**Known issue regarding passwords:** Do not use any special character in the password other than '!'. For example, "Example12!" is fine, but not "Example#12". This is a known issue that will be fixed in future versions.

**PowerShell tip:** If you are invoking this sysprep command by specifying an execution policy, i.e.

    powershell -ExecutionPolicy Bypass -Command Invoke-Sysprep...

make sure to wrap the entire sysprep invocation in double quotes, for example:

    powershell -ExecutionPolicy Bypass -Command "Invoke-Sysprep -IaaS vsphere -NewPassword Foobar123! -Owner Bob -Organization 'Bob Company Org'"

### Regarding Security Policies

While it is not recommended, it is possible to sysprep the image without applying the included security policies (v1079.0 and later only). As of version 1200.6, the included policies have been hardened against the [CIS MS-L1 security benchmark](https://www.cisecurity.org/cis-benchmarks/).

Skipping these policies is typically acceptable for development setups or testing scenarios that don't require such security, or if you are using your own local policies.

To do this, use the `-SkipLGPO` flag when invoking the `Invoke-Sysprep` command. For example:

    Invoke-Sysprep -IaaS vsphere -NewPassword <NEW_PASSWORD> -SkipLGPO

The security policies that ship with the stemcell packages are tested with Cloud Foundry. Using your own policies, while possible, may interfere with the operation of Cloud Foundry components.


## Step 8: Export the VM's VMDK file

Find the .VMDK file associated with the VM you just powered off in Step 7.

### vCenter

- Right-click the VM and select "Template -> Export to OVF Template".
- Download the OVA to your workstation. (You do not need to include files in the floppy or CD Drive.) You can also download the standalone vSphere client and click "File -> Export -> Export OVF Template".
- Rename the OVA you download to have a `.tar` extension. The VMDK file will be in this tar archive.

### Fusion and Workstation

- The default directory for VM disk images is in `Documents` in your home directory. For example:
  - macOS: `~/Documents/Virtual Machines/vm-name.vmwarevm/Virtual Disk.vmdk`
  - Windows: `C:\Users\Administrator\Documents\Virtual Machines\vm-name.vmwarevm\Virtual Disk.vmdk`
- Locate the VMDK for the VM you created and take note of its location.


## Step 9: Convert the VMDK to a BOSH Stemcell

This final step typically takes about 10-20 minutes to complete.

- Download the latest release of the [stembuild](https://github.com/pivotal-cf-experimental/stembuild/releases) utility. **Note:** stemcell version 1200.10+ requires stembuild version 0.13+.
- Place the `stembuild` executable in your path.
- Make note of the path to the VMDK from step 8 and the version of the stemcell you're building.
- Build the stemcell with the following command:

```
stembuild -vmdk "~/Documents/My VMs/stemcell-base/Virtual Disk.vmdk" -version <YOUR_VERSION_HERE>
```

Make sure you specify the version of the packages you downloaded in the `-version` flag. For example, if you downloaded the `1200.7` release, then specify that in the option.

`stembuild` will create the stemcell in the directory you execute it in.

`stembuild` requires `ovftool` to be in your system's PATH. It invokes `ovftool` to convert the disk image to the appropriate stemcell format and apply the proper configuration.

The stemcell is ready for use.


# Known Issues

- Disks should be created at a large size until BOSH Windows supports ephemeral/persistent disks. We recommend 128GB or greater.
- There is a known issue using special characters in the password during the sysrep step. We recommend only using the "!" as a special character until this issue is resolved.
- There is a known issue with Win32-OpenSSH Release v0.0.24.0 
