<div align="center">

# MALOY-PCAP-CTF

**30 network forensics challenges. Three difficulty levels. One mission: find the flag.**

![Challenges](https://img.shields.io/badge/Challenges-30-2563eb?style=flat-square)
![Easy](https://img.shields.io/badge/Easy-10-22c55e?style=flat-square)
![Medium](https://img.shields.io/badge/Medium-10-f59e0b?style=flat-square)
![Hardest](https://img.shields.io/badge/Hardest-10-dc2626?style=flat-square)
![Format](https://img.shields.io/badge/Format-PCAP-64748b?style=flat-square)

A network forensics challenge collection by **Maloy Roy Orko — Web Security Insights**.

[![GitHub](https://img.shields.io/badge/GitHub-Maloyroyorko-181717?style=flat-square&logo=github)](https://github.com/Maloyroyorko/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Maloy%20Roy%20Orko-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/maloyroyorko/)

</div>

## About

MALOY-PCAP-CTF is a collection of 30 synthetic packet captures designed for hands-on network forensics, cybersecurity education, and Capture the Flag (CTF) practice. The challenges progress from straightforward packet inspection to complex, multi-stage forensic investigations.

Use the collection to sharpen your manual analysis skills, explore unfamiliar protocols, or test your own PCAP analysis tools. Each capture contains an intended unique flag, with numbered filenames that do not disclose the solution technique.

## Challenge collection

| Difficulty | Challenges | Capture range | What to expect |
| :--- | :---: | :--- | :--- |
| Easy | 10 | [01–10](easy/) | Packet inspection and basic protocol analysis |
| Medium | 10 | [11–20](medium/) | Encoded data, file recovery and stream reconstruction |
| Hardest | 10 | [21–30](hardest/) | Multi-stage puzzles, cross-stream reconstruction and deeper forensic analysis |
| **Total** | **30** | | |

- **File format:** `.pcap`
- **Capture size:** approximately 1–2 MB per file
- **Flag format:** `MALOY{...}`
- **Traffic:** synthetic, with background traffic and decoys
- **Internet access:** not required for challenge analysis

## Getting started

Clone the repository or use **Code → Download ZIP** on GitHub.

```bash
git clone https://github.com/Maloyroyorko/MALOY-PCAP-CTF.git
cd MALOY-PCAP-CTF
```

Open a capture using Wireshark:

```bash
wireshark easy/capture_01.pcap
```

Alternatively, inspect it from the terminal using TShark:

```bash
tshark -r easy/capture_01.pcap
```

You can also use other offline packet analysis and digital forensics tools. No particular tool or solution approach is required.

## Repository structure

```text
MALOY-PCAP-CTF/
├── easy/          # 10 captures
├── medium/        # 10 captures
├── hardest/       # 10 captures
├── README.md
├── SHA256SUMS
└── .gitattributes
```

## Flag format

Every challenge uses the following format:

```text
MALOY{...}
```

The answer key is distributed separately to preserve the challenge experience. Difficulty labels reflect the intended recovery complexity rather than measured solve rates.

## File integrity

Verify the captures against the included SHA-256 checksums from the repository root:

```bash
sha256sum -c SHA256SUMS
```

## Responsible use

All packet captures are synthetic and provided for offline analysis, educational use and CTF practice. They are not recordings of real users' network activity. Treat recovered content as untrusted data; inspect it without executing unknown files.

## Author

**Maloy Roy Orko**  
Web Security Insights

- GitHub: [github.com/Maloyroyorko](https://github.com/Maloyroyorko/)
- LinkedIn: [linkedin.com/in/maloyroyorko](https://www.linkedin.com/in/maloyroyorko/)

Dataset and documentation prepared with AI assistance.

---

<div align="center">

**Inspect the packets. Follow the evidence. Find the flag.**

If you find this collection useful, consider giving the repository a star.

</div>
