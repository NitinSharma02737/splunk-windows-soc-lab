# splunk-windows-soc-lab
**Windows Log Monitoring with Splunk & Sysmon**
Project Overview

Built a basic SIEM home lab to collect and monitor Windows Event Logs and Sysmon logs from a Windows Virtual Machine using Splunk Enterprise.

**Lab Architecture**
Host Machine: Windows with Splunk Enterprise
Virtual Machine: Windows
Log Forwarding: Splunk Universal Forwarder
Endpoint Monitoring: Sysmon
SIEM: Splunk Enterprise

**Log Flow:**

Windows VM → Universal Forwarder → Splunk Enterprise (Host)

**Implementation**
Installed Splunk Enterprise on the Windows host machine.
Installed Splunk Universal Forwarder on the Windows VM.
Configured log forwarding to the host Splunk instance.
Installed Sysmon to collect endpoint activity.
Configured collection of Windows Security, System, and Sysmon Operational logs.
Verified incoming logs and performed searches in Splunk.
Sample SPL Queries

1. Failed Login Attempts (Event ID 4625)

spl
index=main EventCode=4625
| stats count by Account_Name, Computer
| sort -count


2. Sysmon Process Creation (Event ID 1)

spl
index=main EventCode=1
| table _time Computer User Image ParentImage CommandLine

Skills Demonstrated
SIEM Fundamentals
Splunk Configuration
Windows Event Log Monitoring
Sysmon
Log Forwarding
Basic SPL Queries
Screenshots

Add screenshots of your Splunk log ingestion and search results here.

**Tools Used**

Splunk Enterprise | Universal Forwarder | Sysmon | Windows VM
