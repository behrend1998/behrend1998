# Hallo, ich bin Jan Behrend 👋

**Angehender Fachinformatiker für Systemintegration (FISI)** aus Hamburg.

### 💡 Warum ich diese Projekte baue
Mir reicht es nicht, IT-Themen im Unterricht nur auf Folien zu lesen – ich will verstehen, **wie Systeme wirklich unter der Haube funktionieren**, und Dinge selbst zum Laufen bringen. Durch meine bisherige Berufserfahrung im Kundenservice, im Schichtbetrieb und bei handwerklichen Projekten bin ich es gewohnt, **strukturiert anzupacken, Verantwortung zu übernehmen und Probleme pragmatisch zu lösen**.

Genau das verbinde ich hier auf GitHub:
* **Aus der Support-Praxis gedacht:** Wenn ein Arbeitsplatz hakt, braucht man schnelle, klare Fakten – daraus entstanden `ps-client-diagnostics` und `ps-intune-entra-toolkit`.
* **Infrastruktur von Grund auf verstehen:** Vom PC-Eigenbau über mein eigenes Hyper-V-Testlabor (`ps-hyperv-ad-lab`) bis zur Cloud mit OpenTofu (`azure-opentofu-fileserver`).
* **Verlässlichkeit & Sicherheit ernst nehmen:** Im Kraftsport wie in der IT zählen Disziplin und saubere Grundlagen – deshalb beschäftige ich mich intensiv mit **BSI-Grundschutz, BCM 200-4, NIS-2**, getesteten Datensicherungen (`ps-backup-verify`) und **lokaler KI mit Ollama** (`ai-log-analyzer`, `m365-dot-companion`), bei der sensible Daten im eigenen Netz bleiben.

![PowerShell](https://img.shields.io/badge/PowerShell-5.1%20%7C%207%2B-5391FE?logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Microsoft Intune](https://img.shields.io/badge/Microsoft-Intune%20%26%20Entra%20ID-0078D4?logo=microsoft&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Virtualization-Hyper--V%20%26%20AD%20DS-0078D6?logo=windows&logoColor=white)
![BSI / NIS-2](https://img.shields.io/badge/Security-BSI%20%26%20NIS--2-0ea5e9)
![Ollama](https://img.shields.io/badge/Local%20AI-Ollama-10b981)

---

### 🔧 Meine Projekte im Überblick

Viele der Skripte bauen aufeinander auf und orientieren sich an den Grundwerten der Informationssicherheit (**Vertraulichkeit, Integrität, Verfügbarkeit**):

| Projekt | Bereich | Praxisnutzen (orientiert an BSI- & FISI-Standards) |
| :--- | :--- | :--- |
| **[ai-log-analyzer](https://github.com/behrend1998/ai-log-analyzer)** | Python · Lokale KI | Wertet JSON-Berichte aus Diagnose & Audit **100 % offline über Ollama** aus – mit Datenminimierung (Anonymisierung) & Prüfung durch den Administrator |
| **[azure-networking-labs](https://github.com/behrend1998/azure-networking-labs)** | Azure · Bicep & CLI | Praxis-Labs für Azure Load Balancer, NGINX-Webserver, VM-Snapshots & deklarative Bicep-Vorlagen (AZ-104) |
| **[azure-opentofu-fileserver](https://github.com/behrend1998/azure-opentofu-fileserver)** | Azure · OpenTofu (IaC) | Privater HTTPS-/WebDAV-Dateiserver auf Azure Container Apps, Azure Files & Key Vault inkl. PowerShell-Deployment |
| **[m365-dot-companion](https://github.com/behrend1998/m365-dot-companion)** | Python · M365 & Ollama | Lokale Desktop-Web-App mit Microsoft-Graph-Anbindung, expliziter Geräte-Zugriffskontrolle & lokalem KI-Assistenten |
| **[ps-backup-verify](https://github.com/behrend1998/ps-backup-verify)** | Datensicherung · BCM | Automatisierte Datensicherung mit **Integritätsprüfung (SHA-256)**, regelmäßigem **Wiederherstellungstest** & Aufbewahrungsfristen (BSI 200-4 / CON.3) |
| **[ps-client-diagnostics](https://github.com/behrend1998/ps-client-diagnostics)** | PowerShell · Support | Strukturierte Client-Diagnose (System, Netzwerk, Schutzstatus, Protokollierung) mit Offline-HTML-Bericht & Anonymisierung |
| **[ps-hyperv-ad-lab](https://github.com/behrend1998/ps-hyperv-ad-lab)** | Hyper-V · AD DS | Isoliertes Testlabor per PowerShell (interner vSwitch, NAT, Gen-2-VMs, AD DS, DNS, DHCP, AGDLP & GPO) |
| **[ps-intune-entra-toolkit](https://github.com/behrend1998/ps-intune-entra-toolkit)** | MS Graph · MD-102 | Intune-Geräteberichte, Benutzerverwaltung (`-WhatIf`) & automatisierte Wartungsskripte (Proactive Remediations) |
| **[ps-nis2-endpoint-audit](https://github.com/behrend1998/ps-nis2-endpoint-audit)** | Security · NIS-2 / BSI | Technischer Basischeck für Systemhärtung, Zugriffskontrolle, Patch-Stand & Protokollierung (NIS-2 Art. 21 Abs. 2) |

---

### 🎯 Aktueller Fokus
- Umschulung zum **Fachinformatiker für Systemintegration** beim CBW Hamburg (Pflichtpraktikum: **11/2027 – 07/2028**)
- Vertiefung in **Windows- & Endpoint-Administration (MD-102)**, **Active Directory / Hyper-V**, **IT-Sicherheit (BSI IT-Grundschutz, BCM 200-4 & NIS-2)** sowie **lokalen KI-Werkzeugen**
- Sicheres Scripting ohne Klartext-Passwörter, mit `-WhatIf`-Prüfung, Anonymisierung und automatisierten Tests (GitHub Actions)

📍 **Hamburg, Deutschland** · 📫 Kontakt über meinen Lebenslauf
