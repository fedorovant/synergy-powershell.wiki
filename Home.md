# Introduction
This repository is the set of scripts for [POSH-HPOneView](https://github.com/HewlettPackard/POSH-HPOneView) library, that help you to automate a lot of processes inside Synergy and OneView 3.x appliance.

# Scripts
Next comes the description of all released scripts with an explanation and examples.

## ILOUser-add
The PowerShell script `ILOUser-add-v10.ps1` creates the same (Not SSO), ILO user at all your Synergy or OneView infrastructure. The script was tested on OneView 3.10.07 and Servers with ILO4 (SY/BL/DL Gen9) with POSH-HPOneView v3.10.1471.1581.

### Pre-requisites
* POSH-HPOneView 3.x ;
* Servers with ILO4 only;
* All servers managed by HPE OneView (not monitoring mode);