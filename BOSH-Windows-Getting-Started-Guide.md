### Prerequisites

- Root access to an [ESXi](http://www.vmware.com/products/esxi-and-esx.html) hypervisor
- [Concourse Stemcell Builder Pipeline](https://github.com/cloudfoundry-incubator/greenhouse-ci/blob/master/bosh-windows-consumer.yml)
- [Windows Stemcell Builder](https://github.com/cloudfoundry-incubator/bosh-windows-stemcell-builder)
- [Manifest Generator](https://github.com/pivotal-cf/bosh-windows-generator)

### Build and Upload Windows Stemcell

Please refer to the [pipeline](https://github.com/cloudfoundry-incubator/greenhouse-ci/blob/master/README.md) and [builder](https://github.com/cloudfoundry-incubator/bosh-windows-stemcell-builder/blob/master/README.md) instructions.  This will produce a Windows stemcell that can be uploaded to your BOSH director.

### Generate Garden Windows Manifest

Follow instructions [here](https://github.com/pivotal-cf/bosh-windows-generator/blob/master/README.md).  Note, this requires `ssh` access to your Ops Manager VM.

### Deploy a sample application

Take a look at [nora](https://github.com/cloudfoundry/wats/tree/master/assets/nora), a sample `CF` application that we use for testing.