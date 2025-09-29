
# 🧠 MDE Log Generation & Advanced Hunting

Hands-on project demonstrating **PowerShell-based activity simulation** and **log visibility validation** in **Microsoft Defender for Endpoint (MDE)**.  

This exercise focuses on generating telemetry for **DeviceFileEvents**, **DeviceProcessEvents**, **DeviceNetworkEvents**, and **DeviceEvents** tables — simulating analyst workflows and verifying ingestion in the **Advanced Hunting** interface.

---

## 🧰 Tools & Platforms
- 🪟 **Windows 10 VM**
- 🧠 **Microsoft Defender for Endpoint (MDE)**
- 🧑‍💻 **PowerShell**
- 📊 **Advanced Hunting (Microsoft 365 Defender)**

---

## 🧪 Lab Steps

### 1️⃣ Execute PowerShell Commands
Simulate file creation, deletion, network activity, and process execution to trigger telemetry.

```powershell
New-Item hi.txt
Remove-Item hi.txt
Test-NetConnection -ComputerName 8.8.8.8 -Port 443
Test-NetConnection -ComputerName 8.8.8.8 -Port 69
Test-NetConnection 10.0.0.4
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' >> big-malware.exe
```

🧠 The EICAR string simulates malware creation for **testing AV detections**.  
Each command triggers entries across multiple tables.

🖼 **Screenshots:**
- ![PowerShell Activity](./Powershell.png)

---

### 2️⃣ Validate Logs in Advanced Hunting
Navigate to:  
🔗 [https://security.microsoft.com](https://security.microsoft.com) → **Advanced Hunting**

Run queries for each table:

```kql
DeviceFileEvents
DeviceProcessEvents
DeviceNetworkEvents
DeviceEvents
```

🧾 **Captured Evidence:**
- ![DeviceFileEvents](./DeviceFileEvents.png)
- ![DeviceNetworkEvents](./NetworkEvents.png)
- ![DeviceEvents](./DeviceEvents.png)

---

## 📈 Key Outcomes
- ✅ Confirmed MDE telemetry ingestion from simulated activities  
- ✅ Validated visibility across multiple log tables  
- ✅ Reinforced understanding of **Advanced Hunting** for threat analysis  

---

## 🧠 Skills Demonstrated
- PowerShell scripting for endpoint simulation  
- Event correlation in Microsoft Defender  
- KQL querying for telemetry validation  
- SOC analyst hunting workflows  

---

🔗 **GitHub Repository:** [MDE Log Generation & Advanced Hunting](https://github.com/CyberAllante/MDE_Log_Generation)
