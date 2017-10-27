# Introduction
This repository is the set of scripts for [POSH-HPOneView](https://github.com/HewlettPackard/POSH-HPOneView) library, that help you to automate a lot of processes inside Synergy and OneView 3.x appliance.

# Scripts
Next comes the description of all released scripts with an explanation and examples.

## ILOUser-add
The PowerShell script `ILOUser-add-v10.ps1` creates the same (Not SSO), ILO user at all your Synergy or OneView infrastructure. The script was tested on OneView 3.10.07 and Servers with ILO4 (SY/BL/DL Gen9) with POSH-HPOneView v3.10.1471.1581.

### Pre-requisites
* POSH-HPOneView 3.10 and above module;
* HPERedfishCmdlets module;
* Servers with ILO4 only;
* All servers managed by HPE OneView (not monitoring mode);

### Description
The script is executed on your workstation connected to network that can be connected to HPE OneView.
It performs the following tasks:
* Get credentials for OneView connection (optional - disabled by default);
* Connect to HPE OneView (optional - disabled by default);
* Count the number of servers under HPE OneView;
* Get credentials for new ILO user;
* Create Token to ILO for SSO user under manage node;
* Connect to node using HPRESTCmdlets;
* Create ILO user with manager rights;
* Go to the next node;

### PowerShell script
Script executes on connected to OneView workstation by Default. If you want that script will be connect to the OneView in execution, please uncomment this part:

    #write-host -ForegroundColor Yellow "You need to autorize at OneView.."
    #$OVIP1 = Read-Host 'What is OV IP?'
    #$OVuser1 = Read-Host 'What is OV Username?'
    #$OVpass1 = Read-Host 'What is OV Username?' -AsSecureString
    #$OVpass11 = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($OVpass1))
    #Connect-HPOVMgmt -Hostname $OVIP1 -UserName $OVuser1 -Password $OVpass11

Execute the script as follow:

    .\ILOUser-add-v10.ps1    

