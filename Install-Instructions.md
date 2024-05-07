This application replaces the standard node bootstrap script which comes with AWS provided EKS Windows node AMIs.

This guide assumes you will be using karpenter to schedule new nodes.

# Use AWS Image Builder

## Create a component
- In AWS Image Builder create a new component and give it the content:

```
name: Install EKS Windows Bootstrapper
description: Installs the EKS Windows Bootstrapper on the Windows node
schemaVersion: 1.0

phases:
  - name: build
    steps:
      - name: InstallEksWindowsBootstrapper
        action: ExecutePowerShell
        inputs:
          commands:
            - |
              Invoke-WebRequest "https://github.com/atg-cloudops/eks-windows-bootstrapper/releases/download/v1.29.0/EKS-Windows-Bootstrapper.exe" -OutFile "C:/EKS-Windows-Bootstrapper.exe"
              Invoke-WebRequest "https://github.com/atg-cloudops/eks-windows-bootstrapper/releases/download/v1.29.0/Start-EKSBootstrap.ps1" -OutFile "C:/Start-EKSBootstrap.ps1"

              Move-Item -Path "C:/EKS-Windows-Bootstrapper.exe" -Destination "C:/Program Files/Amazon/EKS/EKS-Windows-Bootstrapper.exe" -Force -Verbose
              Move-Item -Path "C:/Start-EKSBootstrap.ps1" -Destination "C:/Program Files/Amazon/EKS/Start-EKSBootstrap.ps1" -Force -Verbose
```
This will download the app and start script. `Start-EKSBootstrap.ps1` replaces the existing file by AWS.

## Create a recipe

When creating a recipe to build an AMI, choose Windows Server 2022 English Core EKS Optimized. This will give you an image with the standard EKS setup. Add the component created in the previous step to this recipe.

## Create AMI and Use

Once you have created an AMI, you can create an Ec2NodeClass referencing the AMI e.g.
```
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: windows
spec:
  amiFamily: Windows2022
  amiSelectorTerms:
    - name: "YOUR_AMI_NAME" <!-- Replace with your AMI name -->
  metadataOptions:
    httpEndpoint: enabled
    httpProtocolIPv6: disabled
    httpPutResponseHopLimit: 2
    httpTokens: required
  role: ...
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: ...
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: ...
```
For more information on Karpenter, see [Karpenter](https://karpenter.sh/)
