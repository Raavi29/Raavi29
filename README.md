<p align="center">
  <img src="assets/banner.svg" alt="Parneet Kaur. Hardware security and digital forensics." width="100%">
</p>

<p align="center">
  <a href="https://raavi29.github.io"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-raavi29.github.io-8B5CFF?style=for-the-badge&labelColor=09061A"></a>
  <a href="https://linkedin.com/in/parneet-kaur-forensics"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-parneet--kaur--forensics-8B5CFF?style=for-the-badge&labelColor=09061A&logo=linkedin&logoColor=FFD23F"></a>
  <a href="mailto:raavi29706@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-raavi29706%40gmail.com-8B5CFF?style=for-the-badge&labelColor=09061A&logo=gmail&logoColor=FFD23F"></a>
  <a href="https://leetcode.com/u/Raavi29/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-Raavi29-8B5CFF?style=for-the-badge&labelColor=09061A&logo=leetcode&logoColor=FFD23F"></a>
</p>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

Second-year B.Tech CSE (Cybersecurity) student at DBS Global University, Dehradun. I work on hardware security and digital forensics. Where I want to end up is investigative forensics at an international level.

My portfolio is a forensics lab. A UV lamp follows your cursor and reveals hidden evidence, an evidence board joins my projects with red string, and there is a simulated power-analysis attack you can run with a slider for the number of traces. I am starting to write field notes there too. Go and look: **[raavi29.github.io](https://raavi29.github.io)**

<p align="center"><img src="assets/stats.svg" alt="62 confirmed findings on one secure element. 11 sequential PIN attempts checked for key destruction. 4 years of ransomware research reviewed. 3 hackathon finales reached." width="100%"></p>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Chain of custody

<p align="center"><img src="assets/bootlog.svg" alt="Timeline of milestones from 2023 to 2027" width="100%"></p>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Research

**TROPIC01 secure element analysis.** An independent analysis of Tropic Square's development kit at the de.ci.phe.red Lab, IIT Bhilai, under Dr. Dhiman Saha. I read the USB descriptors, tested the SPI protocol against its conformance spec, decompiled the STM32 firmware in Ghidra, and checked that Mac-and-Destroy key destruction holds across 11 sequential PIN attempts. It produced 62 confirmed findings and a conformance test suite. Power analysis with a ChipWhisperer Husky has started. The code is lab-restricted, so there is no public repository.

**Towards Intelligent Ransomware Defence.** A systematic review of machine learning and deep learning ransomware detection across four years of literature, with Prof. Merry KP. Accepted and presented at IJCACI 2026 in July, and validated in FlareVM and REMnux. It found a gap between detection accuracy and forensic recoverability.

**[RansomGuard](https://github.com/Raavi29/RansomGuard).** A solo project that closes that gap. It detects ransomware behaviour and collects forensic evidence at the moment it fires: affected files, process tree, network state and a timestamped evidence chain. Detection engine and evidence packaging are in the repo, with SHA-256 integrity manifests. Python, watchdog, psutil, scikit-learn, SQLite, Streamlit.

**TrusToken and Rowhammer.** Attack and analysis work on a cryptographic USB token built by C-DAC Noida and IIT Bhilai, and a Rowhammer attack in a simulated environment. Both stay private.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Featured repositories

| Repository | What it is |
|---|---|
| [RansomGuard](https://github.com/Raavi29/RansomGuard) | Behavioural ransomware detection on Linux that packages tamper-evident forensic evidence the moment it fires |
| [Network-Intrusion-Detection-System](https://github.com/Raavi29/Network-Intrusion-Detection-System) | Flow-based IDS: scapy capture or PCAP replay, Isolation Forest scoring, Streamlit dashboard, with honest results on CIC-IDS2017 |
| [SIH-2025](https://github.com/Raavi29/SIH-2025) | GreenLight: YOLOv5 vehicle detection on the IDD dataset driving adaptive traffic signals, Smart India Hackathon 2025 finalist |
| [saheli](https://github.com/Raavi29/saheli) | Full-stack labour marketplace for homebound women: React, Node.js, SQLite, Leaflet maps, voice input |
| [One-True-Friend](https://github.com/Raavi29/One-True-Friend) | Six-agent inclusive hiring pipeline with a bias audit, on SAP CAP and Fiori |
| [raavi29.github.io](https://github.com/Raavi29/Raavi29.github.io) | The forensics-lab portfolio site |

### HCLTech Cyber Security projects

Lab projects from my HCLTech specialisation, one repo each, each with a forensics angle.

- [ACL network segmentation](https://github.com/Raavi29/hcl-04-acl-network-segmentation) (Cisco Packet Tracer). An extended ACL blocks HTTPS from one host to a server while everything else keeps working, with hit counters as proof.
- [Local website vulnerability scan](https://github.com/Raavi29/dvwa-owasp-zap-vulnerability-scan) (OWASP ZAP, DVWA). A logged-in ZAP scan of a local DVWA lab, with 8 High alert types including SQL injection, XSS and command injection, plus triage and remediation notes.
- More in progress, starting with a Windows host-compromise investigation.

### Course practice

Worked projects from Tutedude courses that I am still studying. Each has its own repo and a plain-language README. This is coursework, not original research.

| Topic | Repositories |
|---|---|
| Security | [web-security-labs](https://github.com/Raavi29/web-security-labs) |
| Web | [workout-buddy](https://github.com/Raavi29/workout-buddy), [php-shop](https://github.com/Raavi29/php-shop), [django-blog-api](https://github.com/Raavi29/django-blog-api), [grocify](https://github.com/Raavi29/grocify) |
| Blockchain | [blockchain-voting-system](https://github.com/Raavi29/blockchain-voting-system), [recommendation-letter-dapp](https://github.com/Raavi29/recommendation-letter-dapp) |
| Machine learning | [neural-nets-from-scratch](https://github.com/Raavi29/neural-nets-from-scratch), [machine-learning-practice](https://github.com/Raavi29/machine-learning-practice), [nlp-toolkit](https://github.com/Raavi29/nlp-toolkit), [data-science-case-studies](https://github.com/Raavi29/data-science-case-studies), [offline-rag-summarizer](https://github.com/Raavi29/offline-rag-summarizer) |
| Data | [pyflow-etl](https://github.com/Raavi29/pyflow-etl), [ecommerce-sql-analytics](https://github.com/Raavi29/ecommerce-sql-analytics), [university-database-design](https://github.com/Raavi29/university-database-design) |
| Systems | [system-design-demos](https://github.com/Raavi29/system-design-demos), [notes-api-devops](https://github.com/Raavi29/notes-api-devops) |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Open source

- **OWASP Nettacker.** One merged pull request. I researched CVE-2025-32756, an existing critical remote code execution flaw in Fortinet FortiVoice, to improve the scanner's detection modules. I applied to GSoC 2026, was not selected, and kept contributing.
- **VLED Lab, IIT Ropar.** Open Source Intern under Prof. Sudarshan Iyengar, with commits on a live public repository. It runs to the end of December 2026.
- **GirlScript Summer of Code.** Contributor.

## Competitions

| Project | Result | My part |
|---|---|---|
| Saheli, a WhatsApp-first labour marketplace for homebound women | CII Yi Yuva National Grand Finale 2026 | Team lead |
| GreenLight, traffic optimisation tested in SUMO | Smart India Hackathon 2025 national finalist, IIIT Dharwad | Primary presenter |
| One True Friend, an inclusive workforce intelligence platform | SAP Hackfest North Region 2026, finale round | Team lead |

### Before university

- **Queen's Commonwealth Essay Competition 2023.** Silver Award, Royal Commonwealth Society.
- **Vidyarthi Vigyan Manthan 2023-24.** First in Moga district in a national science talent search, then the state-level camp exam.
- **District Children's Science Congress 2021.** First in the senior category, then the 29th state-level congress in Punjab.
- **Cybrary, 2021.** Short courses in Incident Response and Advanced Forensics, Kali Linux Fundamentals, and Introduction to IT & Cybersecurity.
- **HelpAge India.** Certificates for social service in 2022 and 2024.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Toolbench

![Python](https://img.shields.io/badge/Python-130F26?style=flat-square&logo=python&logoColor=C9B2FF)
![C](https://img.shields.io/badge/C-130F26?style=flat-square&logo=c&logoColor=C9B2FF)
![C++](https://img.shields.io/badge/C++-130F26?style=flat-square&logo=cplusplus&logoColor=C9B2FF)
![Java](https://img.shields.io/badge/Java-130F26?style=flat-square&logo=openjdk&logoColor=C9B2FF)
![JavaScript](https://img.shields.io/badge/JavaScript-130F26?style=flat-square&logo=javascript&logoColor=C9B2FF)
![Linux](https://img.shields.io/badge/Linux-130F26?style=flat-square&logo=linux&logoColor=C9B2FF)
![Git](https://img.shields.io/badge/Git-130F26?style=flat-square&logo=git&logoColor=C9B2FF)
![Wireshark](https://img.shields.io/badge/Wireshark-130F26?style=flat-square&logo=wireshark&logoColor=C9B2FF)

Hardware: ChipWhisperer Husky, PhyWhisperer USB, SPI analysis, USB forensics. Reverse engineering: Ghidra. Forensics and malware: FlareVM and REMnux in a host-only home lab, Nmap. Web: React and Node.js.

I am looking for a research placement in summer 2027 and for collaborations in hardware security and digital forensics.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>
