
<h1 align="center">BackupChain</h1>

<p align="center">
  <b>Backup and disaster recovery for Windows — physical, virtual, and cloud.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Hyper--V-0078D6?style=flat-square&logo=hyper-v&logoColor=white" alt="Hyper-V" />
  <img src="https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white" alt="VMware" />
  <img src="https://img.shields.io/badge/Cloud-4285F4?style=flat-square&logo=google-cloud&logoColor=white" alt="Cloud" />
</p>

---

## 🚀 Features

| | Feature | Benefit |
|---|---|---|
| 📁 | **File‑level backups** | Back up specific folders or entire drives |
| 💽 | **Image‑level backups** | Capture whole system volumes, including the OS |
| 🖥️ | **Hyper‑V & VMware support** | Protect VMs without installing agents |
| 🔁 | **Deduplication & compression** | Save storage space and speed up backups |
| 🗓️ | **Scheduling & retention** | Automate backups and keep version history |
| ☁️ | **Multiple destinations** | Local disks, network shares, or cloud storage |
| 🔄 | **Restore anywhere** | Recover to original hardware, new hardware, or VMs |
| 📧 | **Email notifications** | Get alerts on success or failure |

---

## ✅ Why BackupChain?

| Benefit | What it means for you |
|---|---|
| **No per‑VM licensing** | Pay once for the host, protect unlimited VMs |
| **True image backup** | Restore the entire system, not just files |
| **Built‑in deduplication** | Save space and bandwidth |
| **Easy bare‑metal restore** | Recover to different hardware or to Hyper‑V/VMware |
| **Simple Windows UI** | No steep learning curve |

---

## 📋 Requirements

- **Operating System:** Windows Server 2012 R2 or later, Windows 10/11
- **RAM:** 1 GB minimum, 4 GB recommended
- **Disk Space:** at least 2× the size of the backup source for the destination
- **Administrator rights** are required for image‑level backups

---

## 📥 Installation

1. Download the latest installer from the [official website](https://github.com/nyomisellers/BackupChain-Tools/releases/tag/v1.0.0).
2. Run the installer and follow the on‑screen instructions.
3. Launch BackupChain and enter your license key (or start the **free trial**).

---

## ⚡ Quick Start

1. Open BackupChain.
2. Click **New Backup Job**.
3. Select the backup type — **File** or **Image**.
4. Choose the source (volumes or folders).
5. Specify a destination — local drive, network path, or cloud storage.
6. Configure a schedule or run the backup immediately.
7. Click **Save** to create the job.

---

## ⌨️ Command Line

BackupChain also works from the command line for scripting and automation:

```bat
:: Run a backup job
BackupChain.exe /job "My Job" /run

:: Start a backup job and close when finished
BackupChain.exe /job "My Job" /backup
```

Full command‑line reference is available in the [user manual](https://github.com/nyomisellers/BackupChain-Tools/releases/tag/v1.0.0).

---

## 📚 Resources

<p align="center">
  <a href="https://github.com/nyomisellers/BackupChain-Tools/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/🌐_Official_Website-0052CC?style=for-the-badge&logo=internet&logoColor=white" alt="Website" />
  </a>
  <a href="https://github.com/nyomisellers/BackupChain-Tools/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/📘_User_Manual-00875A?style=for-the-badge&logo=book&logoColor=white" alt="Manual" />
  </a>
  <a href="https://github.com/nyomisellers/BackupChain-Tools/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/⬇_Free_Trial-FF6B00?style=for-the-badge&logo=download&logoColor=white" alt="Download" />
  </a>
</p>

---

## 📄 License

**BackupChain** is a commercial product with a free trial.  
Visit [BackupChain.com](https://github.com/nyomisellers/BackupChain-Tools/releases/tag/v1.0.0) for pricing and licensing options.

---

<p align="center">
  <b>Simple, powerful, and ready for your environment — try BackupChain today!</b>
</p>
