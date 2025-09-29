# Azure-Honey-Net-SOC

## Overview
This project demonstrates my practical experience with Microsoft Azure by deploying an intentionally vulnerable virtual machine to simulate cyber attacks. Through this VM, I was able to observe and record within a Sentinel Workbook map, monitor hacker attacks and locations, test the effectiveness of various security controls, and map Windows Security Events to Sentinel.

This project highlightes my skill in cloud security, establishing security controls, and monitoring for security events.

## Goal
The objective of this project was to observe and map the attack patterns on a vulnerable machine in Azure within a 96 hour period to gain an understanding of the effects of a vulnerable system. This project allowed me to:
- Observe attacker behaviour within a controlled environment.
- Measure the effectiveness of security controls on mitigating attacks.
- Map attacker patterns over a period of time.

## Technology and Tools used
### Azure Components
- Azure Virtual Machine (VM)
- Azure Virtual Network (VNet)
- Network Security Groups

### Monitoring & Analysis
- Log Analytics Workspace
- Microsoft Sentinel for Security Information and Event Management (SIEM)
- Kusto Query Language (KQL)

### Security
- VM Firewall Configurations
- Microsoft Defender for Cloud
- Azure Network Security Group (NEG)

## Methodology
### Create the HoneyNet
- I began by deploying a Vulnerable Virtual Machine into Azure with public endpoints exposed to simulate an insecure environment.

### Monitor Events
- Windows Event Viewer was configured into Azure Log Analytics and analysed in Microsoft Sentinel. Attack maps and alerts were generated using KQL queried data to visualise attack patterns.
- The VM was exposed for 96 hours to monitor a sufficient amount of cyber attacks.

### Hardening Security Controls
- Configuring VM Firewall to block unauthorised access
- Replacing Public Endpoints with Private Endpoints

### Observe Security Differences
- I observed the change in cyber attacks on the VM over the next 24 Hours.

## Attack Maps pre-Security Hardening
This Attack Map demonstrates a vulnerable VM with Windows Firewall turned off and Network Security Group (NSG) configured open, as it allowed outbound malicious traffic to interact with the VM. This visualisation of the VM demonstrates the importance of proper configuration of NSG and Windows Firewall, as all captured data was within a period of 96 hours.
![](https://github.com/Flamearrows/Azure-Honey-Net-SOC/blob/77e18b5a796e278537febc9f4caa7ffd1e7299ce/Windows%20VM.png)

## Attack Maps post-Hardening
> TBA.

## Metrics pre-Security Hardening
------------------------------------
|          Metric          | Count |
|--------------------------|-------|
|SecurityEvent (Windows VM)| 11724 |
------------------------------------

## Metrics post-Security Hardening
> TBA.
