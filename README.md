<p align="center">
  <img src="assets/profile-banner.svg" alt="Parneet Kaur. Hardware security and digital forensics." width="100%">
</p>

<p align="center">
  <a href="https://raavi29.github.io"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-raavi29.github.io-A184FF?style=flat-square&labelColor=100D22"></a>
  <a href="https://www.linkedin.com/in/parneet-kaur-forensics"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-parneet--kaur--forensics-A184FF?style=flat-square&labelColor=100D22&logo=linkedin&logoColor=C9B8FF"></a>
  <a href="mailto:raavi29706@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-raavi29706%40gmail.com-A184FF?style=flat-square&labelColor=100D22&logo=gmail&logoColor=C9B8FF"></a>
</p>

I'm a second-year B.Tech CSE (Cybersecurity) student at DBS Global University, Dehradun, working on hardware security and digital forensics. I test whether security claims hold up on real hardware and in real incidents, and I write down exactly what the evidence shows, including the tests that failed.

I'm looking for a summer 2027 research internship in hardware security, malware analysis or digital forensics.

## Claims I have tested

| The claim | How I tested it | What came out |
|---|---|---|
| A wrong PIN destroys one key slot, and the key survives until the slots run out (TROPIC01 secure element) | 11 wrong PINs on the devkit, then the right one, with a USB capture | **Held.** The key came back on the twelfth attempt, as documented |
| The vendor's host tools behave as documented (TROPIC01) | A 37-test conformance suite, with every failure traced layer by layer | **Failed.** 6 tests failed, traced to 4 defects in lt-util and libtropic v0.3.1, not the chip |
| An Isolation Forest can spot a denial-of-service flood (my own IDS) | 2.3 million recorded flows from CIC-IDS2017 | **Failed.** It missed all 144,430 DoS Hulk flows. I published the result and added rules that catch it |
| Sealed evidence cannot be changed without the verifier noticing ([RansomGuard](https://github.com/Raavi29/RansomGuard)) | 13 different kinds of tampering on sealed packages | **Held.** The verifier rejected all 13. My own test, not a proof |

## Selected work

**TROPIC01 secure element analysis.** Research Intern at the de.ci.phe.red Lab, IIT Bhilai, with Dr. Dhiman Saha (June to August 2026). I checked Tropic Square's devkit against its documentation from the USB layer down to key storage: 62 logged findings (most confirm documented behaviour, none is a chip vulnerability), a 37-test conformance suite, and five STM32 bridge firmware functions decompiled in Ghidra and compared with the public source. The code belongs to the lab. [Write-up](https://raavi29.github.io/post.html?p=tropic01-secure-element-analysis)

**[RansomGuard](https://github.com/Raavi29/RansomGuard).** Ransomware detection on Linux that preserves the evidence. An eBPF sensor names the process behind each file write. On detection it freezes the program, seals what it saw into a hash-chained package that a separate host signs, and only then kills it and restores the files. In a 101-run pilot with synthetic attacks it stopped all 47 attacks and restored every file. A harmless gpg job still raises a false alarm.

**[Paper reproductions](https://github.com/Raavi29/paper-reproductions).** Nine published security papers rebuilt on public data, from EMBER and DeepLog to ASCAD side-channel analysis. Each has a claims table, the result I got, and one test the paper did not run.

**[Network intrusion detection](https://github.com/Raavi29/Network-Intrusion-Detection-System).** Per-sender rules beside an Isolation Forest. On CSE-CIC-IDS2018 the rules caught 8 of 9 attacks with no false alarm on 8 ordinary machines. The model alone is weak, and the repository explains why.

**Hospital ransomware recovery.** In December 2026 I worked on the response after ransomware locked a hospital's servers: read-only disk handling, imaging, and recovery of three databases that passed DBCC CHECKDB and RESTORE VERIFYONLY. Nothing was decrypted. [Case notes](https://raavi29.github.io/post.html?p=xret-ransomware-hospital-response)

## Experience

- **Open Source Intern, VLED Lab, IIT Ropar** (June to December 2026), under Prof. Sudarshan Iyengar. Built a detective game that teaches Python's sqlite3 module, [merged](https://github.com/vicharanashala/pybe/pull/193) into the course repository.
- **Research Intern, Hardware Security, IIT Bhilai** (June to August 2026), under Dr. Dhiman Saha.
- **Open Source Contributor, OWASP Nettacker** (2026). One merged pull request, #1487: 17 tests with full line coverage of the FTP and FTPS libraries, and a connection-close fix.
- **Contributor, GirlScript Summer of Code** (2026). **Gemini Student Ambassador, Google** (since November 2026).

## Team projects

| Project | Result | My part |
|---|---|---|
| [GreenLight](https://github.com/Raavi29/SIH-2025), adaptive traffic signals tested in SUMO | Smart India Hackathon 2025, national finalist | React dashboard, simulations, presented to the jury |
| [One True Friend](https://github.com/Raavi29/One-True-Friend), skills-based job matching with a bias check, on SAP CAP and Fiori | SAP HackFest 2026, North region grand finalist | Team lead |
| [Saheli](https://github.com/Raavi29/saheli), factory work and deliveries for women who work from home | CII Young Indians hackathon 2026, finalist | Team lead, team of five |
| [CyberShield](https://github.com/Raavi29/cybershield), campus security incident reporting in Java | Advance Java course project | Team of three |

Labs: [an authenticated OWASP ZAP scan of DVWA](https://github.com/Raavi29/dvwa-owasp-zap-vulnerability-scan) and [ACL network segmentation in Packet Tracer](https://github.com/Raavi29/hcl-04-acl-network-segmentation), both from my HCLTech Cyber Security specialisation.

## Writing

- *Towards Intelligent Ransomware Defence: A Computational-Intelligence-Driven Thematic Review of Detection, Forensics, and Recovery.* First author, with Prof. Merry KP. Accepted and presented at IJCACI 2026, in press with Springer.
- Field notes on my projects and labs at [raavi29.github.io](https://raavi29.github.io/#writing).

## Tools

Ghidra, Wireshark and usbmon, ChipWhisperer, OpenSSL. Disk imaging with ddrescue and Sleuth Kit, FlareVM, REMnux, Splunk. eBPF with bpftrace, scapy, scikit-learn, Nmap, OWASP ZAP. Python, C, C++, Java, JavaScript and SQL on Linux.
