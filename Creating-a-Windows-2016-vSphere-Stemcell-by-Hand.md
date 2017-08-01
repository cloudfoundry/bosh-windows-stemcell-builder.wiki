## Create base VM for stemcell

Follow step #1 from [Windows 2012 vSphere stemcell](Creating-a-vSphere-Stemcell-by-Hand) docs to create a VM and install from a Windows 2016 ISO.

NOTE: Select "Windows 2012" as your OS so that you can use hardware version 9.

## Package BOSH PSModules, Install BOSH PSModules, Build & Install Agent

First load powershell, then define the unzip function:

```
function Unzip {
    param([string]$ZipFile, [string]$OutPath)

    Add-Type -AssemblyName System.IO.Compression.FileSystem
    [System.IO.Compression.ZipFile]::ExtractToDirectory($ZipFile, $OutPath)

    Remove-Item -Path $ZipFile -Force
}
Unzip -ZipFile {{PATH_TO_ZIP}} -OutPath {{OUTPUT_PATH}}
```

Follow steps #2, #3, and #5 from [Windows 2012 vSphere stemcell](Creating-a-vSphere-Stemcell-by-Hand), then shut down the VM.
You can use the above unzip function to unzip the BOSH PS modules.

(note: skip #4)

## Convert image to stemcell

Please follow the instructions from [step 8](https://github.com/cloudfoundry-incubator/bosh-windows-stemcell-builder/wiki/Creating-a-vSphere-Stemcell-by-Hand#step-8-convert-vmdk-file-to-a-bosh-stemcell) of the Windows 2012 instructions to convert your image into a stemcell.