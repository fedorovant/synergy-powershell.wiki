# Introduction
This repository is the set of scripts for [POSH-HPOneView](https://github.com/HewlettPackard/POSH-HPOneView) library, that help you to automate a lot of processes inside Synergy and OneView 4.x/5.x appliance.

# Scripts
Next comes the description of all released scripts with an explanation and examples.

## ILOUser-add
The PowerShell script `ILOUser-add-v10.ps1` creates the same (Not SSO), ILO user at all your Synergy or OneView infrastructure. The script was tested on OneView 3.10.07 and Servers with ILO4 (SY/BL/DL Gen9) with POSH-HPOneView 4.x/5.x.

### Pre-requisites
* POSH-HPOneView 4.10 and above module;
* HPERedfishCmdlets module;
* Servers with ILO4 or ILO5;
* All servers managed by HPE OneView (or monitoring mode);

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

## Deploy-Synergy-photon-v40-public
The PowerShell script `deploy-Synergy-photon-v40-public.ps1` is one of the Cutomer's case that shows HPE Synergy life-cycle automation from empty hardware to full production system with Image Streamer, VMware, Photon OS and Docker containers. The script was tested on OneView 4.00.05-0325661, POSH-HPOneView v4.0.1554.2229, Posh-SSH v2.2 and VMware PoweCLI 6.5 build 4624819.

### Pre-requisites
* POSH-HPOneView 3.10 and above module;
* VMware PoweCLI 6.0 and above module;
* POSH-SSH v2.0 and above module;
* Image Streamer v3.10.02 and above;
* ESXi IS artifact available at [GitHub](https://github.com/HewlettPackard/image-streamer-esxi);
* Custom OS-Build plan (coming soon);
* Prepare template based on custom OS-build plan;

### Description
The script is executed on your workstation connected to network that can be connected to HPE OneView, ESXi management network and VMs network.
It performs the following tasks:
* Get credentials for Photon VM connection;
* Get credentials for OneView connection (optional - disabled by default);
* Connect to HPE OneView (optional - disabled by default);
* Give you a choice the name of prepared template;
* Give you a choice the number of deployed server profiles;
* Give you a choice the prefix-name of deployed server profiles;
* Deploy, customize ESXi hosts and add it to available vCenter Server;
* Import Photon-OVF template to ESXi;
* Pull and start Docker container;

## create-profile-IS-temp-v20
The PowerShell script `create-profile-IS-temp-v20.ps1` is one of the simplest way to create a lot of Servers Profiles at HPE Blades and Synergy Compute nodes (with OneView/Synergy). This is useful with virtualization or cluster servers deployment. The script was tested on OneView 4.00.05-0325661 and POSH-HPOneView v4.0.1554.2229.

### Pre-requisites
* POSH-HPOneView 3.10 and above module;
* Prepare template;

### Description
The script is executed on your workstation connected to network that can be connected to HPE OneView network.
It performs the following tasks:
* Get credentials for OneView connection (optional - disabled by default);
* Connect to HPE OneView (optional - disabled by default);
* Give you a choice the name of prepared template;
* Give you a choice the number of deployed server profiles;
* Give you a choice the prefix-name of deployed server profiles;
* Deploy server profiles;

### PowerShell script
Script executes on connected to OneView workstation by Default. If you want that script will be connect to the OneView in execution, please uncomment this part:

    #write-host -ForegroundColor Yellow "You need to autorize at OneView.."
    #$OVIP1 = Read-Host 'What is OV IP?'
    #$OVuser1 = Read-Host 'What is OV Username?'
    #$OVpass1 = Read-Host 'What is OV Username?' -AsSecureString
    #$OVpass11 = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($OVpass1))
    #Connect-HPOVMgmt -Hostname $OVIP1 -UserName $OVuser1 -Password $OVpass11

Execute the script as follow:

    .\create-profile-IS-temp-v20.ps1

## ssdfirm-v01
The PowerShell script `ssdfirm-v01.ps1` get the ILO data from CSV defined at $csvpath and return CSV with affected SSD drives at [Advisory](https://support.hpe.com/hpsc/doc/public/display?docId=emr_na-a00092491en_us).The script was tested on ILO4 and ILO5.

### Pre-requisites
* HPERedfishCmdlets 1.1.0.0 and above module;
* All Servers must have the same login and password;
* Prepare CSV file in format like ssdfirm.csv file in example and set $csvpath varible file path as prepared data;
* Set $csvpathresult varible file path as result data file;
* Set $user1 as ILO username;
* Set $pass1 as ILO password;

### Description
The script is executed on your workstation connected to management (ILO) network.
It performs the following tasks:
* Read file from $csvpath with ILO IP addresses(ssdfirm.csv);
* Trying to connect every ILO with $user1 as user and $pass1 as password;
* Read the data about SSD drives from ILO;
* If drives affected advisory - the list of drives and servers send at $csvpathresult CSV file;
* If customer don't have any affected drives - the script write about it :) 

### PowerShell script
Execute the script as follow:

    .\ssdfirm-v01.ps1    

## alert-event-v10
The PowerShell script `alert-event-v10.ps1` monitor hardware at OneView and move Server profile to another HW by alert event with HPE Blades and Synergy Compute nodes. This is useful base for your monitoring system at critical Hardware services.The script was tested on OneView 4.00.05-0325661 and POSH-HPOneView v4.0.1554.2229.

### Pre-requisites
* POSH-HPOneView 3.10 and above module;
* Server must have virtual wwn/mac and BFS or Image Streamer boot volume for unattended boot;

### Description
The script is executed on your workstation connected to network that can be connected to HPE OneView network.
It performs the following tasks:
* Get credentials for OneView connection (optional - disabled by default);
* Connect to HPE OneView (optional - disabled by default);
* Give you a choice the name of server hardware that you need to monitor;
* Monitor your server hardware till 'critical' event;
* Move Server profile for first free Server Hardware in the same Enclosure Group after event happen;

### PowerShell script
Script executes on connected to OneView workstation by Default. If you want that script will be connect to the OneView in execution, please uncomment this part:

    #write-host -ForegroundColor Yellow "You need to autorize at OneView.."
    #$OVIP1 = Read-Host 'What is OV IP?'
    #$OVuser1 = Read-Host 'What is OV Username?'
    #$OVpass1 = Read-Host 'What is OV Username?' -AsSecureString
    #$OVpass11 = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($OVpass1))
    #Connect-HPOVMgmt -Hostname $OVIP1 -UserName $OVuser1 -Password $OVpass11

Execute the script as follow:

    .\alert-event-v10.ps1    
